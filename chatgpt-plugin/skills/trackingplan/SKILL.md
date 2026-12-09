---
name: trackingplan
description: Use Trackingplan, the digital analytics agent, to answer questions about a website's or app's tracking data (traffic, events, properties, destinations, warnings, consent, campaigns), draw charts, read reports, and change a tracking plan with the user's approval.
---

# Trackingplan

Trackingplan sees what a site or app sent before any destination touched it: the hits, the dataLayer, the consent and the tag manager's history. Its agent investigates before it answers, and every answer shows the queries behind it.

## When to use it

- The user asks about their tracking or analytics data: which events arrive, which stopped, which properties are missing, what a destination such as GA4 or PostHog receives, consent, campaigns.
- The user wants a chart of that data, or wants to read a Trackingplan report.
- The user wants to change their tracking plan: an event's spec, a custom event or metric, a warning mute.

## How to use it

1. Questions about the data go to `ask_trackingplan`. It changes nothing. When it answers `running`, fetch the answer with `get_trackingplan_answer`.
2. To show a chart of a query the agent ran, use `display_chart` (or `display_map` for places).
3. Reports: `list_reports`, then `get_report` to open one.
4. Changes to the plan go to `change_trackingplan`. Every plan change waits for the user's explicit approval: relay the question to the user and send back their answer. Never answer it for them.
5. Deleting a report is permanent. Confirm with the user first and suggest `archive_report`, which can be undone.

## What it does not do

- It does not publish Google Tag Manager containers or change Google Analytics account settings. It can prepare a change in a connected GTM container, which the user approves and publishes in GTM.
- It does not move money, send messages or act outside Trackingplan.
