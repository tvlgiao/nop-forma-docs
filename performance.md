---
layout: default
title: Performance tips
permalink: /performance/
lead: A few settings that keep a Forma store fast.
---

## Turn on bundling on a live store

In `App_Data/appsettings.json`, under `WebOptimizer`, set `EnableJavaScriptBundling` and `EnableCssBundling` to `true`, then restart the application. The same switches are in the admin area under **Configuration → Settings → App settings → Bundling & minimization** (**JavaScript bundling and minification**, **CSS bundling and minification**). Forma's scripts load deferred with bundling on or off.

## Upload large hero pictures

Upload hero slide pictures at least 2000 pixels wide (Shop the look pictures at least 1800). Forma serves smaller sizes to phones, and later hero slides load only after the page.

After an update that brings new picture sizes, the first visits take a few seconds longer while nopCommerce makes them; later visits use the saved copies.

## Turn off the Share button if you don't need it

The product page *Share* button (ShareThis) sets third-party cookies. If you don't need it, untick **Show a share button** in the *Share* panel of **Configuration → Settings → Catalog settings**.

## Fonts

Forma loads its fonts from Google Fonts. If the store must not contact Google, untick **Load fonts from Google Fonts** on the Forma settings page; pages then use the fonts' system fallbacks. See [Typography]({{ '/look-and-feel/#typography' | relative_url }}).
