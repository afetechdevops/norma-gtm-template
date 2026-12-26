# Norma Cookie Consent: Google Tag Manager template

Shows the [Norma](https://norma.technology) cookie banner and sends the visitor's choice to Google Consent Mode.

## Setup

1. In your container, add a tag using the **Norma Cookie Consent** template.
2. **Site key**: in Norma, open *Cookies and Sites > your site > Banner editor* and copy the part of the
   install code between `/c/` and `.js`. The banner must be published. Do not paste the signing key used by
   `Norma.identify`: that one is secret and stays on your server.
3. Trigger: **Consent Initialization - All Pages**.
4. Remove any banner script installed directly in your pages, then preview and publish.

## What it does

Every consent type except `security_storage` starts as `denied`. The visitor's choice then updates them:

| Banner category | Consent types |
|---|---|
| Marketing | `ad_storage`, `ad_user_data`, `ad_personalization` |
| Statistics | `analytics_storage` |
| Preferences | `functionality_storage`, `personalization_storage` |

The defaults apply to all regions. The banner is loaded from `https://api.norma.technology`.

Browsers or extensions that block Google Tag Manager also block a banner installed through it.
