# RIHAN GLORY V3

Render deployment configuration is included in `render.yaml`.

For Bengali instructions, read [`RENDER_DEPLOY_BN.md`](RENDER_DEPLOY_BN.md).

Dependencies are pinned to match the bundled generated Protocol Buffer modules (`protobuf==7.35.1`). The unused `blackboxprotobuf` dependency has been removed to avoid resolver conflicts.

Keep credentials and tokens out of Git. Render Free filesystem is ephemeral; JSON data may be lost on restart/redeploy.

## RIHAN owner login
- Portal username: `RIHAN`
- Portal password: `RIHANX`
- Admin panel password: `RIHANX` (Render `ADMIN_PASSWORD` environment variable)

Change the default password after first login. The owner account is initialized automatically and old `rai` owner records are migrated to `rihan`.

