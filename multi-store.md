---
layout: default
title: Multi-store
permalink: /multi-store/
lead: One Forma package works for every store of a multi-store installation. Each store can have its own look and its own home page.
---

Forma stores its settings per store. Choose a store in **Multi-store configuration for** (the store scope selector)
at the top of the Forma settings page (**Configuration → Local plugins → Forma theme core → Configure**) or of the
home sections page.

## The theme per store

nopCommerce sets the theme per store too. With a store selected in the store scope of **Configuration → Settings →
General settings**, tick the override box of **Default store theme** and select **Forma** for that store.

## Appearance per store

With a store selected, tick the override box next to a setting to give that store its own value. Settings you don't
override use the value for all stores. This works the same in every panel of the page, from Typography to Search.

- For color schemes, tick **Override color schemes for this store**.
- For the announcement bar's messages, tick **Messages for this store**.
- Applying a preset with a store selected gives that store its own value for every setting in Typography, Layout,
  Buttons and Color schemes. See [Presets]({{ '/look-and-feel/#presets' | relative_url }}).

## Home page sections per store

On the home sections page (**Edit home page sections**), with a store selected:

- any change you make gives that store its own section list;
- the page tells you whether the store has its own section list or uses the section list of all stores;
- **Use the section list of all stores** returns the store to the shared list;
- **Replace the nopCommerce home page blocks** has its own override box.
