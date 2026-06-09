# Ethio FX Rates Website

A lightweight static website for the Android app **Ethio FX Rates**. The site is intended for the Google Play Store listing and to host `app-ads.txt` for AdMob verification.

## Overview

Ethio FX Rates helps users view and compare foreign exchange rates from Ethiopian banks. The app includes bank-to-bank rate comparison, an FX calculator, and a clean mobile experience.

## Project Structure

```text
.
├── index.html
├── styles.css
├── assets/
├── app-ads.txt
└── README.md
```

## Local Preview

Because this is a static HTML and CSS site, no build step is required. Open `index.html` directly in a browser, or serve the folder with any static file server.

Example:

```bash
python3 -m http.server 8080
```

Then visit:

```text
http://localhost:8080
```

## AdMob Setup

Update `app-ads.txt` with your real AdMob publisher ID before publishing:

```text
google.com, pub-REPLACE_WITH_PUBLISHER_ID, DIRECT, f08c47fec0942fa0
```

Replace `pub-REPLACE_WITH_PUBLISHER_ID` with your AdMob publisher ID, such as `pub-1234567890123456`.

## Google Play Link

The Google Play button in `index.html` currently uses a placeholder link:

```html
<a class="play-button" href="https://play.google.com/store/apps/details?id=com.etbfx.app&pcampaignid=web_share" aria-label="Download Ethio FX Rates on Google Play">
```

The website uses the live Google Play Store listing URL:

```text
https://play.google.com/store/apps/details?id=com.etbfx.app&pcampaignid=web_share
```

## Store Assets

The app icon and screenshots from the Google Play listing are stored in `assets/` and used by `index.html`.

## SEO Updates

Before publishing, update the Open Graph URL in `index.html` if you want social shares to point to the website instead of the Google Play listing:

```html
<meta property="og:url" content="https://play.google.com/store/apps/details?id=com.etbfx.app">
<meta property="og:image" content="assets/playstore-01.png">
```

Use your actual GitHub Pages URL and a fully qualified image URL after deployment.

## Deploy to GitHub Pages

1. Create a GitHub repository for this website.
2. Push these files to the repository root.
3. In GitHub, open the repository settings.
4. Go to **Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the branch you want to publish, usually `main`.
7. Select the root folder `/`.
8. Save the settings.

GitHub Pages will publish the site without any build step. After deployment, confirm that `app-ads.txt` is available at:

```text
https://your-github-username.github.io/your-repository-name/app-ads.txt
```
