# Shopify App and Script Audit Guide

How to find slow apps, extra scripts and leftover code on a Shopify store. Written in plain English for store owners and developers.

Apps are useful, but many add JavaScript, CSS and tracking code to every page. Over time this slows the store down. This guide shows how to find what is adding weight, and what is safe to remove.

## Why apps slow a store down

- They load extra scripts on every page, even where they are not used
- They add code to the theme that stays after the app is uninstalled
- Several apps do the same job, such as popups or reviews
- Tracking pixels and chat widgets load before the page is ready

## Step 1: List every app and script

Make a simple table. Fill in one row for each item.

```
Name | What it does | Still needed? | Where it loads
```

Look in these places:
- Shopify admin: **Apps** list
- Theme editor: **App embeds** (open the theme editor and look for the app embeds panel)
- `theme.liquid`: scripts and links near the top and bottom
- Marketing and tracking tools: Meta pixel, Google tags, chat widgets, popups

## Step 2: Find what loads on the page

1. Open your store in Chrome on a computer.
2. Right-click, tap **Inspect**, then open the **Network** tab.
3. Reload the page.
4. Sort by **Size** or **Time** to see the heaviest files.
5. Look at the file names and domains. They often show which app they belong to.

PageSpeed Insights also lists third-party code that slows the page. Use it as a second check.

## Step 3: Check for leftover code

When an app is uninstalled, some code can stay in the theme. Search your theme copy for:
- The app name
- Old script links in `theme.liquid`
- Old files in `snippets` and `assets`
- Old lines in section and template files

Do not delete code you do not understand. Ask the app's support, or check the app's removal guide first.

## Step 4: Decide what to do

For each row in your table, choose one:

| Choice | When to use it |
|---|---|
| Keep | The app brings clear value and loads fast |
| Replace | A lighter option or a built-in Shopify feature does the same job |
| Delay | The script is needed, but not before the page is ready |
| Remove | The app is not used, or it is a duplicate |

## Step 5: Test after each change

1. Change one thing.
2. Preview the page on the theme copy.
3. Check that the feature still works, such as cart, checkout and forms.
4. Run PageSpeed Insights again and compare.

## Safe workflow

Never edit your live theme first.

1. Duplicate the live theme.
2. Make changes on the copy.
3. Test before and after.
4. Publish only after the store owner approves.

Theme code and app behavior differ from store to store. Shopify and apps also change over time, so check current steps in the Shopify Help Center and the app's own guide.

## Audit template

Copy this and fill it in for each store.

```
Store:
Date:

Apps and scripts found
1.
2.
3.

Leftover code found
1.
2.

Actions
Keep:
Replace:
Delay:
Remove:

Before
LCP:
INP:
CLS:

After
LCP:
INP:
CLS:
```

## Want an app and script audit?

I fix slow Shopify stores on a theme copy, so your live store stays safe.

Message me on Upwork with your store link:
https://www.upwork.com/freelancers/~0146d6116bf5ce755f
