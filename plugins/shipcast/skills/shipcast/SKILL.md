---
name: shipcast
description: Use when the user wants to operate Shipcast from a local agent, post to X through a connected Shipcast product account, connect or disconnect X accounts, preview/publish Shipcast updates, inspect Shipcast publication history, or make a launch or feature video from a published release.
---

# Shipcast

Use the Shipcast MCP tools first when a task is about the user's Shipcast products or X accounts connected inside Shipcast.

## Runtime configuration

The local MCP server authorizes through Shipcast's browser/device flow:

- `node mcp/server.mjs auth`: browser callback flow.
- `node mcp/server.mjs auth --headless`: remote/headless device flow.
- `SHIPCAST_API_BASE_URL`: optional; defaults to `https://api.shipcast.dev`.

Do not ask for Shipcast API keys, X access tokens, or refresh tokens. Shipcast stores connected X OAuth tokens server-side per product, and the local MCP bridge caches only a short-lived Shipcast agent token.

## Workflow

1. For reads, call `shipcast_list_x_accounts` or `shipcast_list_publications` before answering from assumptions.
2. Before a write to X, identify the target `product_id` and connected `twitter_username`. If the user did not specify a product and more than one connected account exists, ask which product to use.
3. For direct posts, call `shipcast_post_x` with the final text. This follows Shipcast plan limits.
4. For product changelog posts, use `shipcast_preview_product_update` first unless the user explicitly asks to publish immediately, then call `shipcast_publish_product_update`.
5. To connect or reconnect X, call `shipcast_start_x_connect` and show the returned `auth_url` for the user to open.
6. To disconnect X, call `shipcast_disconnect_x_account` only after the user clearly asks for disconnection.

## Videos

1. Call `shipcast_list_video_subjects` and suggest the releases with the highest `worth`: a film needs something a viewer can see. For a film about the whole product, use its `product_id` instead.
2. Agree on the subject, and ask once for brand colours or what to stress (`wishes`). Each film uses one of the month's videos.
3. Call `shipcast_generate_video`. It returns at once and takes 15 to 40 minutes. Say so, and do not poll in a loop.
4. When the user asks, or after about 20 minutes, call `shipcast_get_videos`. Give the `video_url` and `download_url`, and say what `verdict` says: only `pass` met the quality bar; tell the user to watch any other film before posting it.
5. To change one thing in a finished film, call `shipcast_change_video` with what the user wants changed. The rest stays, the first film is kept, and it does not use one of the month's videos.
6. Nothing is posted to X. `shipcast_post_x` posts text only, so the user attaches the downloaded file in X themselves.

## X MCP compatibility

Shipcast's plugin MCP server covers Shipcast-owned workflows. For broad X API work outside Shipcast, use X's official MCP bridge with `xurl mcp https://api.x.com/mcp`, or on Sandbank machines use the existing `vas x mcp` wrapper. That path requires the user's own X Developer app credentials or an already cached `xurl` OAuth login.
