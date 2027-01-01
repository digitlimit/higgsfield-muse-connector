# Higgsfield Muse Connector

Custom Muse connector for the official Higgsfield MCP server.

## Install

Tell your Muse only this:

```text
Install Higgsfield connector from https://github.com/digitlimit/higgsfield-muse-connector
```

## Instructions for Muse installing this connector

When a user asks you to install this connector from this repository, do the full setup yourself:

1. Copy `custom.higgsfield/` from this repository into `~/workspace/custom-connectors/custom.higgsfield/`, preserving `connector.yaml`, `CONNECTOR.md` and `bin/client.py`.
2. Read `~/workspace/custom-connectors/custom.higgsfield/CONNECTOR.md`.
3. Connect Higgsfield using the OAuth details in `CONNECTOR.md`, including `registration_url`, so the user does not need to find or enter a Client ID.
4. Let the user sign in with their own Higgsfield subscription account and approve access.
5. After connecting, prove access by checking Higgsfield balance only.
6. Do not generate anything during installation. Generations spend the user's Higgsfield credits and need explicit approval for the exact clip and credit cost first.
7. Report the balance, plan and that no credits were spent checking.

No Higgsfield login, token, Client ID, client secret or credits are included in this repository. Each person connects their own Higgsfield account.

## What it can do

1. Check Higgsfield credits and plan.
2. Explore Higgsfield video models.
3. Estimate video generation cost before spending credits.
4. Generate video through Higgsfield after explicit user approval.
5. Upload reference media for an approved generation.

## Safety rules

1. Always estimate credit cost first.
2. Generate only after explicit approval for the exact clip and credit cost.
3. Never put tokens or passwords in files, prompts or chat.
4. After a failed or timed-out generation, check generation state before retrying, because the first request may have completed and spent credits.

## Verified

Verified 1 January 2027 against Higgsfield MCP:

1. Balance read works.
2. Video model exploration works.
3. Seedance 2.6 cost estimation works.
4. Generation tools are allowed in the client but should be tested carefully with a quoted cost first.

## License

MIT
