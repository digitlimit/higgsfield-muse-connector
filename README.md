# Higgsfield custom connector for Muse

This package contains connector files only. It contains no Higgsfield login, token, client secret or credits.

## Files

1. `custom.higgsfield/connector.yaml`
2. `custom.higgsfield/CONNECTOR.md`
3. `custom.higgsfield/bin/client.py`

## How another Muse user installs it

1. Give this zip to your Muse.
2. Ask Muse to install it under `~/workspace/custom-connectors/custom.higgsfield/`.
3. Ask Muse to connect Higgsfield using the OAuth details in `CONNECTOR.md`, including `registration_url` so no manual Client ID is needed.
4. Sign in with your own Higgsfield subscription account and approve access.
5. Ask Muse to check balance only before any generation.

## Safety

1. Each person connects their own Higgsfield account.
2. Generations spend that person's Higgsfield credits.
3. Always quote credit cost and get approval before generating.
