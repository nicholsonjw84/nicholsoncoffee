# Nicholson's Coffee: standalone version

This folder is the version of Nicholson's Coffee that runs outside Claude. It's a plain website, so there's no build step and nothing to install. It works offline and can sit on your phone's home screen like an app.

## What's in the folder

| File | What it does |
|---|---|
| `index.html` | The whole app: recipes, brew timer, course, guide, tips, beans and the roaster directory |
| `news.json` | The current News and Deals edition. This is the only file that changes week to week |
| `manifest.webmanifest` | Lets your phone install the app with its name, colours and logo |
| `sw.js` | Makes the app work offline |
| `icon-192.png`, `icon-512.png` | The logo at the sizes phones need |
| `vercel.json` | Tells Vercel to always fetch the newest news and offline files |
| `.gitignore` | Keeps system files out of GitHub (hidden on most computers) |

## Part 1: put the files on GitHub (about 5 minutes, no terminal needed)

1. Go to github.com and sign in (or create a free account).
2. Click **+** (top right), then **New repository**.
3. Name it `nicholsons-coffee`. Choose **Private**. Click **Create repository**.
4. On the next page, click **uploading an existing file**.
5. Drag in **every file from this folder** (not the folder itself). Make sure `vercel.json` is included. `.gitignore` is optional; on a Mac, press Cmd+Shift+. in Finder to see hidden files.
6. Click **Commit changes**.

## Part 2: publish it on Vercel (about 3 minutes)

1. Go to vercel.com and choose **Continue with GitHub**. Pick the free **Hobby** plan.
2. Click **Add New…**, then **Project**.
3. Find `nicholsons-coffee` and click **Import**. If it isn't listed, click **Adjust GitHub App Permissions** and allow access to that repository.
4. Leave **Framework Preset** as **Other**. Leave every other setting as it is.
5. Click **Deploy**. After about 30 seconds you'll get a web address like `nicholsons-coffee.vercel.app`.

From now on, every time a file changes on GitHub, Vercel republishes the app automatically.

## Part 3: put it on your phone

- **iPhone:** open the web address in **Safari**, tap the **Share** button, then **Add to Home Screen**.
- **Android:** open it in **Chrome**, tap the **⋮** menu, then **Install app** (or **Add to Home screen**).

Open it from the home screen icon once while you have signal, so it saves itself for offline use.

## Part 4: bring your data across

Your beans, brew log, favourites and course progress are stored separately in each version, so you move them with a backup file.

1. In either version, go to **Beans**, scroll to **Backup** and tap **Export backup**.
2. In the other version, tap **Import backup** and choose that file (or paste the text).

A backup made on 10 December 2026 was sent with this folder as a separate file, `nicholsons-coffee-backup-2026-12-10.json`. Keep it on your phone or computer, not in GitHub.

**Important:** the standalone version saves on your phone only. If you clear Safari or Chrome website data, or delete the app from your home screen, that data goes too. Export a backup now and then.

## Updating News and Deals (Option A: through Claude chat, free)

1. Ask Claude in chat for a new edition, as you do now.
2. Claude gives you a new `news.json` file.
3. On GitHub, open the repository, click **Add file**, then **Upload files**, drop in the new `news.json` and click **Commit changes**. It replaces the old one.
4. Vercel republishes within a minute or two. The app picks up the new edition the next time you open it online.

You can skip step 3 if you connect GitHub to Claude: Claude can then commit the new file for you.

## Differences from the Claude version

| | Claude version | Standalone version |
|---|---|---|
| Where data is saved | Your Claude account (follows you between devices) | This phone only |
| Works offline | No | Yes |
| Home-screen app | Opens claude.ai | Full-screen app with your logo |
| Scan a bag | Yes | No (add beans by hand) |
| News and Deals | Updates as soon as Claude writes it | Updates after `news.json` is uploaded to GitHub |
| Cost | Included with Claude | Free (GitHub and Vercel Hobby plan, non-commercial use) |
