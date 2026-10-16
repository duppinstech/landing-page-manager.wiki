# Using Landing Page Manager

Landing Page Manager lets you create client-branded landing pages from the WordPress dashboard. Each page uses the site's active template and is associated with a client and a keyword.

## Contents

- [Before you begin](#before-you-begin)
- [Choose a template](#choose-a-template)
- [Add a client](#add-a-client)
- [Add a keyword](#add-a-keyword)
- [Create and publish a landing page](#create-and-publish-a-landing-page)
- [Configure optional integrations](#configure-optional-integrations)
- [Update the plugin](#update-the-plugin)
- [Troubleshooting](#troubleshooting)

## Before you begin

- Install and activate Landing Page Manager on a WordPress 5.9+ site running PHP 7.4+.
- Make sure your hosting and DNS provider route the client subdomains to this WordPress site, and that HTTPS certificates cover them. The plugin does not configure DNS or certificates.
- If you install from a source checkout, run `composer install` in the plugin directory before activating it.

## Choose a template

1. In WordPress admin, open **Landing Pages → Settings → Templates**.
2. Select a template and save the settings.

The selected template applies to all landing pages on the site. Its fields appear on each landing page's edit screen. Per-client template selection is not available in the core plugin.

## Add a client

1. Open **Landing Pages → Clients** and choose **Add New Client**.
2. Enter the client name. The client slug is used as the subdomain label, so a slug of `acme` on `example.com` produces URLs like `https://acme.example.com/page-name/`.
3. In **Branding & Identity**, add the logo and set or review the primary and secondary colors.
4. In **Contact Info**, enter the client's address, default contact phone, and domain. Enter the domain without `https://`.
5. Save the client.

The address can populate location details when the Google server key is configured. Brand colors can be fetched from Brandfetch when its key is configured; otherwise, colors may be derived from the uploaded logo or set manually.

## Add a keyword

Open **Landing Pages → Keywords**, add a term for the campaign, service, or search keyword, and save it. A keyword must be assigned to each landing page before it can be published.

## Create and publish a landing page

1. Open **Landing Pages → Add New** and enter a title. The title is not the page body; the selected template controls the page layout and content fields.
2. In **Landing Page Details**, select the client and keyword.
3. Optionally enter a **Page phone** to override the client's **Contact Phone** on this page, for example when using a call-tracking number. Leave it blank to use the client's number.
4. Complete the fields shown for the active template, then save or publish the page.
5. Review the page URL shown in the landing pages list and test the page on desktop and mobile.

If required fields are missing when you try to publish, the page stays a draft and WordPress displays a list of fields to complete. Fill them in and publish again. The required template fields vary by template.

Published pages use the client slug as their subdomain and the page title's slug as their path, for example `https://acme.example.com/spring-tune-up/`. The hosting and DNS setup must make that hostname reach the WordPress site.

## Configure optional integrations

Open **Landing Pages → Settings → API Keys** to configure integrations. You do not need API keys to create and publish pages.

- **Google Maps browser key:** used for visitor-facing maps. Restrict it to the Maps JavaScript API and your site plus client subdomains.
- **Google Maps server key:** used for server-side address lookups and review fetching. Restrict it to your server IP and the original **Places API**.
- **Brandfetch API key:** used to retrieve client brand colors.

Google and Brandfetch usage is billed to the account associated with each key. Set provider quotas and budget alerts, and do not put secret keys in page content or tracking scripts.

Analytics and conversion tracking are provided by the separate Pro add-on. Core does not collect landing-page analytics on its own.

## Update the plugin

Updates are delivered through the plugin's GitHub Releases. In WordPress admin, open **Plugins** and choose **Check for updates** under Landing Page Manager.

Templates uploaded through Settings are stored in the plugin directory and are removed when the plugin is updated. Keep a copy of each uploaded template ZIP so you can upload it again after an update.

## Troubleshooting

- **The page remains a draft:** read the missing-fields notice, complete the listed core and template fields, and publish again.
- **The page URL does not load:** confirm the page is published, a client is assigned, the client slug is correct, and DNS, hosting, and HTTPS are configured for that subdomain.
- **A page shows the wrong design:** confirm the intended site-wide template is active under **Landing Pages → Settings → Templates**.
- **Maps or address details do not work:** confirm the relevant Google key is saved, its API restrictions are correct, and the Google Cloud project has billing and quota configured.
- **A client phone number is not displayed:** check the page's optional **Page phone** and the client's default **Contact Phone**.