---
layout: default
title: Getting started
permalink: /getting-started/
lead: Install Forma from the ZIP package and make it your store's theme.
---

## Requirements

- nopCommerce **5.00.x**, which runs on .NET 10.
- One package works for every store of a multi-store installation.

The package holds two folders and a list of them (`uploadedItems.json`): the theme, `Themes/Forma`, and the plugin,
`Plugins/Misc.FormaCore` (system name `Misc.FormaCore`). nopCommerce unpacks both in one upload.

## Install the package

1. In the admin area, go to **Configuration → Local plugins** and click **Upload plugin or theme**. Choose the package `Forma-nopCommerce-5.00-v….zip`. Don't unzip it first.
2. Click **Restart application** at the top of the page, or restart the site. The plugin appears in the list as **Forma theme core**.
3. Click **Install** next to *Forma theme core*, then restart the application again.

<div class="callout">
<p>Installing the plugin also adds <em>Forma theme core</em> to <strong>Configuration → Widgets</strong> and makes it active. Leave it active: it renders Forma's design settings and the home page sections.</p>
</div>

## Choose the theme

1. Go to **Configuration → Settings → General settings**.
2. In the *Common* panel, under **Default store theme**, select **Forma**.
3. Click **Save**.

Open your store: it now uses Forma, with the **Home** preset and a starting home page (hero slideshow, product grid,
category grid). In a multi-store installation, choose the theme for each store: see [Multi-store]({{ '/multi-store/' | relative_url }}).

### Demo content

The [live demos]({{ '/live-demos/' | relative_url }}) show Forma with their own products, pictures, menus and home page
sections. The package does not include that demo content: a new install starts with your own catalog and the three
starting sections above.

## Update to a new version

nopCommerce does not upload a theme over one that is already there ("A theme with 'Forma' system name is already defined"), so an update replaces the files instead. Your settings, presets and home page sections are kept: they live in the database.

1. Back up the site folder and the database.
2. Stop the site (in IIS, stop the site or its application pool; elsewhere, stop the service or container).
3. Delete the folders `Themes/Forma` and `Plugins/Misc.FormaCore`, then copy the same two folders from the new package in their place. If you keep a copy of the old plugin folder, keep it outside `Plugins`: a second copy inside it stops nopCommerce from starting ("A plugin with 'Misc.FormaCore' system name is already defined").
4. Start the site. On its first start the plugin adds the texts of the new version; your settings and home page sections stay as they were. The first page loads take a few seconds longer while nopCommerce makes the new picture sizes.

The [release notes]({{ '/release-notes/' | relative_url }}) list what each version adds, and which new features are on by default.

<div class="callout">
<p>Do not uninstall <em>Forma theme core</em> to update it: uninstalling deletes its settings and home sections.</p>
</div>

## Next steps

- Pick a preset and set your fonts and colors: [Look and feel]({{ '/look-and-feel/' | relative_url }}).
- Set up the main menu and the mega menu: [Header and menu]({{ '/header-and-menu/' | relative_url }}).
- Build your home page: [Home page sections]({{ '/home-page/' | relative_url }}).

The plugin stores its settings per store. If you run more than one store, see [Multi-store]({{ '/multi-store/' | relative_url }}).
