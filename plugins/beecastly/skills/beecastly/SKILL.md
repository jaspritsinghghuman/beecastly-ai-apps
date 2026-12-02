---
name: beecastly
description: Use when the user asks about their Beecastly business — WhatsApp chats, leads and contacts, bookings, shop orders and products, campaigns, funnels, social posts, or wants a design or video made in Beecastly.
---

# Working with Beecastly

The `beecastly` MCP server acts on the signed-in user's own workspace. Everything is scoped to that workspace.

- **Start broad questions with `get_business_snapshot`**, then drill in (`get_leads`, `list_orders`, `list_bookings`, `get_campaign_metrics`, `get_revenue_summary`).
- **Confirm before any write.** Show the exact recipient and text before `send_whatsapp_message` or `send_design_on_whatsapp`, and the time and number before `schedule_ai_call`. These reach real customers.
- **Sends go to one phone number at a time.** For a bulk send use `create_campaign_draft`: it saves a draft the owner reviews and sends from Beecastly.
- **Credits:** `generate_image` and the video tools (`create_video`, `create_avatar_video`, `render_video`) spend Beecastly credits. Say so before starting one.
- **Long jobs run in the background.** Poll `get_video` / `render_status` / `video_export_status` instead of waiting.
- **Designs:** `create_design` then `export_design` to get a PNG.
- **Bring a website in:** `get_theme_authoring_prompt` then `save_theme`; use `import_website_html` for plain HTML or `import_website_from_url` for a live link.
- Most results include an `openUrl`; give it to the user so they can continue in Beecastly.

If a write tool is missing, the user signed in with a read-only role (a Viewer or Member). An Owner, Admin or Manager can reconnect to get write access.
