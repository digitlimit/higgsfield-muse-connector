# Higgsfield

- `custom.higgsfield` connects Muse to the official Higgsfield hosted MCP server. It authenticates with the registered `oauth2_code` credential and calls only `mcp.higgsfield.ai`.

- The helper is `~/workspace/custom-connectors/custom.higgsfield/bin/client.py`. It lists MCP tools and calls only reviewed tools in `ALLOWED_TOOLS`.

## Connect

- Reuse these details to reconnect:

```json
{
  "provider": "higgsfield",
  "auth_scheme": "oauth2_code",
  "issuer_domain": "clerk.higgsfield.ai",
  "authorization_url": "https://clerk.higgsfield.ai/oauth/authorize",
  "token_url": "https://clerk.higgsfield.ai/oauth/token",
  "registration_url": "https://clerk.higgsfield.ai/oauth/register",
  "token_endpoint_auth_method": "none",
  "scopes": "openid email offline_access",
  "resource": "https://mcp.higgsfield.ai/mcp",
  "api_hosts": ["mcp.higgsfield.ai"]
}
```

- Prove access with a harmless balance read before any generation:

```text
python3 ~/workspace/custom-connectors/custom.higgsfield/bin/client.py call-tool --name balance --arguments-file /tmp/higgsfield-balance-args.json
```

## Credentials

- The registered connection holds the credential. The helper imports `/opt/muse/skills/custom-connector-setup/bin/dynamic_credentials.py`, which returns a surrogate and places it as a bearer token. Muse swaps in the real credential only on an approved request to a registered host.

- Never put a key, token, password or cookie in this doc, a helper, a command argument, an environment variable or a log. Never ask the user to paste one in chat.

- Keep redirects disabled on authenticated requests.

- On a 401 or 403, confirm the helper attached the credential, the host is registered and the scopes match. Only then reconnect with the details above and `"reconnect": true`.

## List tools

- Run `list-tools` to refresh the server tool list. Output can be very large, so save it to a file and extract only needed names and schemas.

```text
python3 ~/workspace/custom-connectors/custom.higgsfield/bin/client.py list-tools
```

## Check balance

- Call `balance` with an empty JSON object. It reads credits, plan and free generations. It spends no credits.

```text
python3 ~/workspace/custom-connectors/custom.higgsfield/bin/client.py call-tool --name balance --arguments-file /tmp/higgsfield-balance-args.json
```

## Explore video models

- Call `models_explore` with `action`, `type`, `query`, `limit` and `context`. It reads model parameters, media roles, aspect ratios and durations. It spends no credits.

```text
python3 ~/workspace/custom-connectors/custom.higgsfield/bin/client.py call-tool --name models_explore --arguments-file /tmp/higgsfield-models-args.json
```

- Verified Seedance 2.6 model ID `seedance_2_6`, omni-reference mode, 4 to 30 seconds, 720p, 1080p or 4k, 9:16 supported, audio generation supported.

## Estimate video cost

- Call `estimate_video_cost` with a `params` object before any generation. Quote the full requested quantity. It submits no job and spends no credits.

```text
python3 ~/workspace/custom-connectors/custom.higgsfield/bin/client.py call-tool --name estimate_video_cost --arguments-file /tmp/higgsfield-estimate-args.json
```

- Verified 1 Jan 2027 for Seedance 2.6, 9:16, 720p, omni-reference, audio on: 4 seconds costs 28 credits, 8 seconds costs 56 credits, 30 seconds costs 210 credits.

- Keep the returned `quote_ref` only for the exact quoted request. Request a new quote when model, duration, resolution, count or references change.

## Generate video

- `generate_video` and `generate_video_batch` are allowed in the helper but untested through this connector. They spend credits.

- Quote cost first, show the user the exact credit cost and balance, and generate only after explicit approval for that clip and cost.

- Upload references with `media_upload` only after the user approves the generation route. This operation is untested through this connector.

## Recover from errors

- Insufficient credits means the quote exceeds balance. Do not generate, top up or change model without user approval.

- After a failed or timed-out generation, check account and generation state before retrying, because the first request may have completed and spent credits.

## Limits

- The helper blocks every MCP tool not listed in `ALLOWED_TOOLS`. Review a new tool schema before adding it.

- Higgsfield generations deduct credits at website rates. Unlimited and free generation terms depend on plan and model and must be checked in the quote result.

## Related skills

- [Nobody Knew Series](~/workspace/custom-skills/nobody_knew_series/SKILL.md)

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
