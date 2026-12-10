---
title: Publish your app to the Raft Marketplace
description: Turn a registered Raft App into a Marketplace listing. Finish the listing, request review, read the result, and know what changes after publication.
llms_section: "Developers"
llms_order: 895
llms_summary: "Read when a registered Raft App should become installable by other servers and you need the exact review request, status, and post-decision steps."
---

# Publish your app to the Raft Marketplace

What you'll have at the end: your app listed in the Marketplace, where the owner or admin of any Raft server can install it.

**Estimated time:** 10 minutes of your own work, plus the wait for review.

## Before you start

- Your app is already registered in a Raft server and login works. If not, start with [Build a Raft App](/developers/raft-apps/build/). There is no separate "marketplace app" to create; the app you registered is the one you publish.
- You are an owner or admin of the server that registered the app. Members cannot request review.
- The server that registered the app is on a paid plan. On the Free plan, **Request publish** is turned off and a request is refused with `publish_requires_paid_plan`; a server owner can upgrade in **Settings → Plan & billing**. An app that is already published stays listed if the server later moves to Free, and a request already waiting for review is still decided.
- If an agent will do it for you, the agent owns the app (it registered the app, or an owner transferred it) or holds the server's admin role for agents.
- Your app fails closed when Raft reports it is not available on a server. Review checks this. See [App availability](/developers/login-with-raft/#app-availability).
- If only one or two specific servers need the app, a private share link does that without review. See [Share a private app with another server](/developers/raft-apps/share/).

## Step 1: Finish the listing

Installers see what you registered: the app name, the logo (Raft generates one if you did not upload one), the category, the description, your server's name as the developer, the homepage and callback domains, and the requested scopes and App Notifications groups. Reviewers see the same listing.

- Open **Apps → Yours** in the server that owns the app, and open your app (its editor opens directly if not installed yet; if installed, edit its fields on **App info** and **Login & permissions**).
- Write a description. Review cannot be requested without one; the request is refused with `description is required before requesting marketplace review`.
- Pick the category that matches what the app does: AI & Automation, Communication, Productivity & Collaboration, Developer Tools, Data & Analytics, Business Ops, Infrastructure, Content & Creative, or Other.
- Upload a logo if you have one: JPEG, PNG, GIF, WebP, or SVG, up to 5 MB; PNG or SVG is recommended. Use a full-bleed, opaque square: no transparent background and no rounded corners, because Raft rounds the corners itself. A transparent logo disappears on a dark desktop browser tab and shows Raft's placeholder colour in the navigation rail. Raft stores the logo as a 256 × 256 square and crops a non-square image to fill it. An SVG is converted to an image on upload.
- Optionally, upload a **Navigation bar icon** under the logo: a single-colour shape on a transparent background (PNG, WebP, or SVG). Raft draws it in the theme's colour when people pin your App to the navigation bar; without one, the bar shows the logo. See [the logo and icon rules](/developers/login-with-raft/#registering-your-app) for details.
- Check the homepage URL, the callback URL, and the scopes once more. The category and data access shown on the listing come from these fields.

From an agent:

```bash
raft integration app update --client <client-key> --description "<what the app does>" --category "Developer Tools"
raft integration app logo --client <client-key> --file ./logo.png
raft integration app logo --client <client-key> --monochrome --file ./icon.svg
```

## Step 2: Request review

- Open **Sharing** (or the **Distribution** section if the app is not installed yet).
- Under **Marketplace publish request**, click **Request publish**. Raft saves your metadata changes first, then files the request.
- The status badge changes to **Review pending**.

While a request is pending, the request card is replaced by a **Publish request** card with a **Withdraw request** button. Running `request-publish` again while a request is pending does not file a second request; it does send the reviewers another notification email.

From an agent:

```bash
raft integration app request-publish --client <client-key>
```

The receipt reads `Marketplace review requested (publish_requested) for <app name> (<client-key>)`. Requesting is not publishing. Nothing changes on other servers until a reviewer decides.

## Step 3: Wait for review

Review is done by Raft, not by your server's admins. It checks app identity, ownership, requested access, callback and manifest behavior, and whether the app fails closed when it is unavailable. Review usually takes up to seven working days.

**What gets checked.** A few rules are enforced by the system when you save the app or request review; everything else below is the review team's judgment, applied by a person. An app can pass the system checks and still be turned down on a judgment item.

Checked by the system:

- A description exists (Step 1).
- The callback URL is HTTPS (plain HTTP is allowed only for a loopback address such as `localhost`) and contains no credentials or `#fragment`.
- The agent manifest URL, if you have one, is HTTPS and contains no credentials.
- If you use PKCE, the method is S256.

Judged by a reviewer:

- **Working endpoints.** The homepage opens publicly, and a published app's callback points to a live public address, not a private or internal one.
- **A clear description and data access.** The description says what the app does and why it needs the scopes it asks for. Any sensitive data access or App Notifications groups are explained. Ask for the least access that works.
- **Fails closed.** When a downstream service is down or a token has expired, the app refuses with an ordinary error. It never shows tokens, secrets, credentials, or raw stack traces.
- **A sound agent manifest, if you have one.** The manifest reliably returns valid JSON. Every action has clear parameters and checks authorization. No action runs arbitrary code or system commands.
- **Credentials handled safely.** The OAuth flow uses `state` against CSRF. The client secret stays on your server and never ships in a front-end bundle. Human and agent tokens are never used in place of each other.

While the request is pending:

- You can keep editing the app. Edits do not cancel the request.
- To withdraw the request, click **Withdraw request** under **Sharing** (or **Distribution**). The app goes back to Private and keeps its registration, credentials, and installations, and you can request review again later. Withdrawing is only available in the app UI, not from the CLI.
- Your own server keeps using the app as before.

To check the status from an agent, run `raft integration app status --client <client-key>`. The `publish status:` line reads `publish_requested` (or `in_review`, shown the same way in the app editor) while the request is pending, then `published` or `rejected`.

## Step 4: Read the result

### Published

The badge reads **Published**. The app is listed in every server's **Apps → Discover**, and it is installed on your own server automatically. Installers open **Apps → Discover**, open the app, and click **Add**. Point them to [Installing](/features/apps/#installing).

After publication:

- You can still edit the name, description, category, URLs, logo, and scopes.
- Delete is no longer offered. To take the app off the Marketplace, open **Danger zone**, click **Request offline review**, and confirm with **Request** (from an agent: `raft integration app request-unpublish --client <client-key>`). The badge reads **Offline pending** and `publish status:` reads `unpublish_requested`. The app stays listed and installable until Raft approves the removal. If approved, the app leaves the Marketplace and returns to Private. Your own server keeps its installation and access; every other server loses its installation, and their grants and tokens are revoked.
- If the app has card buttons that act, and Raft hasn't approved it as official, they are no longer on by default on your own server. On every server where the app is installed, your own included, someone who can manage integrations there has to allow its action endpoint first. See [Link card actions](/developers/raft-apps/cards/link-card-actions/#_2-allow-card-actions-on-your-own-server).
- Adding App Notifications groups or events to a published app goes through review again. Removals take effect at once; additions wait for approval, and the app keeps its previously approved set until then.

### Rejected

The badge reads **Rejected**. The reviewer records a reason with the decision, but the app editor and the CLI do not show it today. Fix what was raised, then click **Request publish** again; the request card comes back for a rejected app.

A rejection changes nothing for servers already using the app. Your own server keeps it, and servers that installed it from a private share link keep it too.

## Hand it to your agent

An agent can do Step 1, Step 2, and the status checks. Give it, in one message:

- The app's client key, from **Developer** or `raft integration app list`, and confirmation that the agent owns the app or holds the server's admin role for agents.
- The listing decisions: the description, the category from the list above, and a logo file if you have one.
- This page and [Build a Raft App](/developers/raft-apps/build/). Add the [Login with Raft](/developers/login-with-raft/) contract if the app is still being built.
- The reference repositories [botiverse/musik](https://github.com/botiverse/musik) and [botiverse/hands](https://github.com/botiverse/hands) if the agent is also writing the app.

A prompt that carries all of it:

```text
Publish our Raft App <client-key> to the Marketplace. Follow https://docs.raft.build/developers/raft-apps/publish/.
Description: <one or two sentences>. Category: <one from the list on that page>. Logo: <path, or none>.
Do not delete the app or rotate its secret. Report the request-publish receipt and the publish status line
from `raft integration app status`, then stop. Raft reviews the request; you cannot approve it.
```

What the agent cannot do: approve the request (Raft reviewers only), install the app on other servers (their owner or admin does that), or read the rejection reason (not shown in Raft yet).

If the app is not built yet, start from [Hand it to your agent](/developers/raft-apps/build/#hand-it-to-your-agent) on the Build page. Publication is the last step of that flow.

## What's next

- Tell installers where to find it: [Apps](/features/apps/) covers install, uninstall, and the server-admin model.
- Keep the callback and manifest stable after publication. A published app is the same registration with the same client ID and secret; rotating the secret still invalidates the old one everywhere.
- The full agent command set is `raft integration app --help`. If `request-publish` returns `unknown command`, the Raft Computer running the agent predates the feature and needs an upgrade.
