# RedM / VORP Resource Audit Checklist

Use actual source code and installed framework APIs. Do not assume a particular VORP release or inventory implementation.

## Resource discovery
- [ ] `fxmanifest.lua` / legacy manifest
- [ ] client and server Lua
- [ ] shared scripts/config
- [ ] NUI HTML/JS/CSS
- [ ] SQL schema/migrations
- [ ] locale files
- [ ] dependencies and exports
- [ ] commands and callbacks

## Event audit
- [ ] Every `RegisterNetEvent` inventoried
- [ ] Every `AddEventHandler` classified
- [ ] Every `TriggerServerEvent` mapped to server handler
- [ ] Every server-to-client event mapped to client handler
- [ ] Internal-only events not network registered
- [ ] No client-provided source/character identity trusted
- [ ] No client-side permission checks treated as security

## Economy and inventory
- [ ] Money amount derived/validated server-side
- [ ] Item name/count/metadata allowlisted
- [ ] Inventory capacity and ownership checked server-side
- [ ] Purchase price from server config/database
- [ ] Rewards and XP calculated server-side
- [ ] Duplicate payout/purchase/crafting completion prevented
- [ ] Database operations parameterized and transactional where needed

## World and interaction
- [ ] Proximity and target validation server-side where reliable
- [ ] Job/gang/rank/role checks repeated at action time
- [ ] Entity/network IDs validated before use
- [ ] State transitions validated
- [ ] Client coordinates not accepted as proof
- [ ] Public presentation coordinates distinguished from private validation coordinates

## Configuration and operations
- [ ] Webhooks and tokens server-only
- [ ] DB credentials not in resource/client config
- [ ] Admin command permissions checked server-side
- [ ] Debug mode cannot disclose secrets
- [ ] No secret returned through NUI or client events
- [ ] Logs do not leak sensitive payloads

## Detection
- [ ] Per-event rate limits
- [ ] Payload schema validation
- [ ] Replay/duplicate detection
- [ ] Structured audit records
- [ ] Honeypots have no legitimate caller
- [ ] Honeypot alert not treated as conclusive proof
- [ ] Discord logging is rate-limited and safely escaped
- [ ] Evidence retention is configurable

## Compatibility
- [ ] Existing event contracts preserved or migrated completely
- [ ] Exports/callbacks preserved
- [ ] Manifest load order correct
- [ ] Framework APIs verified against installed version
- [ ] Character switch/player drop cleanup
- [ ] NUI behavior preserved
- [ ] SQL migration documented, not applied to production without approval
