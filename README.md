package com.example.payanim;

import net.fabricmc.api.ClientModInitializer;
import net.fabricmc.fabric.api.client.message.v1.ClientReceiveMessageEvents;
import net.fabricmc.fabric.api.client.rendering.v1.HudRenderCallback;
import net.minecraft.client.MinecraftClient;
import net.minecraft.client.gui.DrawContext;
import net.minecraft.client.render.RenderTickCounter;
import net.minecraft.item.ItemStack;
import net.minecraft.item.Items;
import net.minecraft.particle.ParticleTypes;
import net.minecraft.sound.SoundEvents;
import net.minecraft.text.Text;

import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;
import java.util.Random;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class PayAnimationClient implements ClientModInitializer {

    // Matches DonutSMP format: "PlayerName paid you $1.5M" (ignores player chat with colons/arrows)
    private static final Pattern PAY_PATTERN = Pattern.compile(
            "^([A-Za-z0-9_.]{3,16}) paid you \\$([0-9.,]+)([KMBTkmbt]?)$"
    );

    private static final List<FallingCoin> COINS = new ArrayList<>();
    private static final Random RANDOM = new Random();

    private static String bannerTitle = "";
    private static String bannerSubtitle = "";
    private static int bannerColor = 0xFFFFFF;
    private static int animationTicks = 0;
    private static int maxAnimationTicks = 80;
    private static int currentTier = 0;

    @Override
    public void onInitializeClient() {
        // 1. Listen for DonutSMP payment messages in chat
        ClientReceiveMessageEvents.GAME.register((message, overlay) -> {
            String raw = message.getString().trim();
            Matcher matcher = PAY_PATTERN.matcher(raw);
            if (matcher.matches()) {
                String sender = matcher.group(1);
                double baseNum = Double.parseDouble(matcher.group(2).replace(",", ""));
                String suffix = matcher.group(3).toUpperCase();

                double totalAmount = switch (suffix) {
                    case "K" -> baseNum * 1_000;
                    case "M" -> baseNum * 1_000_000;
                    case "B" -> baseNum * 1_000_000_000;
                    case "T" -> baseNum * 1_000_000_000_000L;
                    default -> baseNum;
                };

                triggerPaymentShow(sender, "$" + matcher.group(2) + suffix, totalAmount);
            }
        });

        // 2. Render the custom HUD animation every frame
        HudRenderCallback.EVENT.register(this::renderAnimation);
    }

    private void triggerPaymentShow(String sender, String formattedAmount, double amount) {
        MinecraftClient client = MinecraftClient.getInstance();
        if (client.player == null || client.world == null) return;

        // Scale tier based on money received
        if (amount >= 1_000_000_000) {        // $1B+ (Cosmic / Godlike)
            currentTier = 4;
            bannerTitle = "§d§l✦ BILLIONAIRE PAYOUT ✦";
            bannerColor = 0xFF55FF;
            maxAnimationTicks = 120;
            client.gameRenderer.showFloatingItem(new ItemStack(Items.NETHER_STAR));
            client.player.playSound(SoundEvents.UI_TOAST_CHALLENGE_COMPLETE, 1.0f, 1.0f);
        } else if (amount >= 10_000_000) {    // $10M+ (Mega)
            currentTier = 3;
            bannerTitle = "§6§l★ MASSIVE PAYMENT ★";
            bannerColor = 0xFFAA00;
            maxAnimationTicks = 100;
            client.gameRenderer.showFloatingItem(new ItemStack(Items.TOTEM_OF_UNDYING));
            client.player.playSound(SoundEvents.ENTITY_PLAYER_LEVELUP, 1.0f, 0.8f);
        } else if (amount >= 100_000) {       // $100K+ (Big)
            currentTier = 2;
            bannerTitle = "§a§lBIG PAYOUT!";
            bannerColor = 0x55FF55;
            maxAnimationTicks = 80;
            client.player.playSound(SoundEvents.ENTITY_EXPERIENCE_ORB_PICKUP, 1.0f, 1.2f);
        } else {                              // Under $100K (Tip)
            currentTier = 1;
            bannerTitle = "§ePayment Received";
            bannerColor = 0xFFFF55;
            maxAnimationTicks = 60;
            client.player.playSound(SoundEvents.ENTITY_EXPERIENCE_ORB_PICKUP, 0.8f, 1.5f);
        }

        bannerSubtitle = "§f" + sender + " §7paid you §a+" + formattedAmount;
        animationTicks = maxAnimationTicks;

        // Spawn 3D world particles around your player based on tier
        int particleCount = currentTier * 20;
        for (int i = 0; i < particleCount; i++) {
            double ox = (RANDOM.nextDouble() - 0.5) * 2.5;
            double oy = RANDOM.nextDouble() * 2.2;
            double oz = (RANDOM.nextDouble() - 0.5) * 2.5;
            client.world.addParticle(
                    currentTier >= 3 ? ParticleTypes.TOTEM_OF_UNDYING : ParticleTypes.HAPPY_VILLAGER,
                    client.player.getX() + ox,
                    client.player.getY() + oy,
                    client.player.getZ() + oz,
                    0, 0.15, 0
            );
        }

        // Spawn falling on-screen coins/emeralds (more money = more falling items)
        int screenWidth = client.getWindow().getScaledWidth();
        int coinCount = currentTier * 15;
        for (int i = 0; i < coinCount; i++) {
            ItemStack icon = switch (currentTier) {
                case 4 -> new ItemStack(Items.NETHER_STAR);
                case 3 -> new ItemStack(Items.DIAMOND);
                case 2 -> new ItemStack(Items.EMERALD);
                default -> new ItemStack(Items.GOLD_NUGGET);
            };
            COINS.add(new FallingCoin(
                    RANDOM.nextInt(Math.max(1, screenWidth)),
                    -RANDOM.nextInt(120),
                    1.5f + RANDOM.nextFloat() * (1.5f + currentTier),
                    icon
            ));
        }
    }

    private void renderAnimation(DrawContext context, RenderTickCounter tickCounter) {
        if (animationTicks <= 0 && COINS.isEmpty()) return;

        MinecraftClient client = MinecraftClient.getInstance();
        int width = client.getWindow().getScaledWidth();
        int height = client.getWindow().getScaledHeight();

        // Update and draw falling coins/gems across the screen
        Iterator<FallingCoin> iterator = COINS.iterator();
        while (iterator.hasNext()) {
            FallingCoin coin = iterator.next();
            coin.y += coin.speed;
            context.drawItem(coin.stack, (int) coin.x, (int) coin.y);
            if (coin.y > height + 20) {
                iterator.remove();
            }
        }

        // Draw animated center banner with pop-in scale & screen shake for high tiers
        if (animationTicks > 0) {
            animationTicks--;
            float progress = 1.0f - ((float) animationTicks / maxAnimationTicks);
            float scale = (progress < 0.15f)
                    ? (0.5f + (progress / 0.15f) * (1.0f + currentTier * 0.25f))
                    : (1.0f + currentTier * 0.2f);

            int shakeX = (currentTier >= 3 && animationTicks > maxAnimationTicks - 20)
                    ? RANDOM.nextInt(7) - 3 : 0;
            int shakeY = (currentTier >= 3 && animationTicks > maxAnimationTicks - 20)
                    ? RANDOM.nextInt(7) - 3 : 0;

            context.getMatrices().push();
            context.getMatrices().translate((width / 2.0f) + shakeX, (height * 0.25f) + shakeY, 0);
            context.getMatrices().scale(scale, scale, 1.0f);

            int titleW = client.textRenderer.getWidth(bannerTitle);
            context.drawTextWithShadow(client.textRenderer, Text.literal(bannerTitle), -titleW / 2, 0, bannerColor);
            context.getMatrices().pop();

            int subW = client.textRenderer.getWidth(bannerSubtitle);
            context.drawTextWithShadow(client.textRenderer, Text.literal(bannerSubtitle), (width / 2) - (subW / 2), (int) (height * 0.25f) + 22, 0xFFFFFF);
        }
    }

    private static class FallingCoin {
        float x, y, speed;
        ItemStack stack;

        FallingCoin(float x, float y, float speed, ItemStack stack) {
            this.x = x;
            this.y = y;
            this.speed = speed;
            this.stack = stack;
        }
    }
}
