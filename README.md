# Hyvä Child Theme: Sonal/hyva

A Magento 2 child theme built on the **Hyvä default theme** (Tailwind CSS v4 + Alpine.js).

![Store home page with the custom brand colour](docs/after.png)

## What this project shows

- Creating a Hyvä child theme (`theme.xml`, `registration.php`) with `Hyva/default` as the parent
- Setting up the Tailwind v4 build in the child theme, including the parent theme as a Tailwind source
- Changing the store's brand colour through Hyvä **design tokens** in `web/tailwind/hyva.config.json`, so every button, link and heading that uses `primary` updates from one value

## Tech

Magento Open Source 2.4.9 · Hyvä Theme 1.5 · Tailwind CSS v4 · Docker (markshust/docker-magento) on WSL2

## Install in your own project

1. Copy this folder to `app/design/frontend/Sonal/hyva`
2. Build the CSS:
   ```bash
   cd app/design/frontend/Sonal/hyva/web/tailwind
   npm ci
   npm run build
   ```
3. Run `bin/magento setup:upgrade`, then choose **Sonal Hyva** under Content → Design → Configuration

## Roadmap

Part of my 30-day Hyvä learning challenge. Next: overriding templates, Alpine.js components and a custom header.
