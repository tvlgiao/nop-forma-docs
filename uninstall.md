---
layout: default
title: Uninstall
permalink: /uninstall/
lead: How to remove Forma from your store.
---

1. Go to **Configuration → Settings → General settings** and select another theme under **Default store theme** (in the *Common* panel). Save. In a multi-store installation, do this for every store that uses Forma.
2. Go to **Configuration → Local plugins**, click **Uninstall** next to *Forma theme core*, restart the application, then click **Delete**.
3. Delete the `Themes/Forma` folder if you no longer need the theme.

<div class="callout callout--warn">
<p>Uninstalling the plugin removes Forma's settings and texts, including your home page sections, every store's own values and your wording of <code>Forma.Footer.DesignedBy</code>. Installing it again starts from the default preset (Home) and the three starting sections. To update Forma, do not uninstall it: see <a href="{{ '/getting-started/#update-to-a-new-version' | relative_url }}">Update to a new version</a>.</p>
</div>
