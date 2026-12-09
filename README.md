# CV Security — Claude Code Plugin

A reusable Claude Code plugin for auditing and hardening RedM / VORP / FiveM Lua resources.

## Main command

```text
/nexocheat <ResourceName>
```

Example:

```text
/nexocheat vorp_gang
```

Depending on Claude Code's plugin command discovery/version, the namespaced form is also available:

```text
/cv-security:nexocheat vorp_gang
```

Run this command from the workspace that contains the target resource.

## Commands

```text
/nexocheat ResourceName
/nexocheat ResourceName --audit
/nexocheat ResourceName --fix
/nexocheat ResourceName --verify
/nexocheat ResourceName --rollback
```

- Default: full audit, backup, hardening, tests, verification, and bilingual documentation.
- `--audit`: read-only audit.
- `--fix`: audit and implement safe fixes.
- `--verify`: read-only verification.
- `--rollback`: preview the restore scope and require confirmation before restoring.

## What it does

- Finds the named resource in the current workspace and confirms the exact target.
- Maps client/server/shared Lua, NUI, configuration, SQL, manifests, exports, and event flows.
- Audits every network event and sensitive operation.
- Moves business logic to server-side where technically possible.
- Keeps secrets, webhook URLs, private coordinates, privileged commands, and server-only settings out of client/shared files.
- Adds server-side authorization, payload validation, rate limits, replay/duplicate protection, state validation, and audit logging.
- Adds carefully controlled honeypot/canary events as a supplementary detection layer.
- Preserves existing gameplay behavior and checks compatibility.
- Runs available syntax/tests and reports anything that could not be verified.
- Generates a bilingual Sinhala + English `SECURITY.md` in the hardened resource root, documenting actual changes, protections, tests, setup, and remaining risks.
- Creates safe backups/checkpoints and supports confirmation-based rollback.
- Maps event relationships from client/NUI through server handlers to sensitive side effects.
- Runs safe local security/regression tests where possible and produces an evidence-based scorecard.
- Reviews dependencies, exports, and optional deployment integrity baselines.

## Important limitations

No plugin can guarantee a resource is impossible to cheat. RedM/FiveM clients are untrusted. Server-side code is not normally downloadable through the game client, but it can still leak through server access, source-control exposure, backups, misconfiguration, or compromised hosts.

A honeypot event firing is suspicious evidence, not conclusive proof of a cheat executor. Do not automatically ban solely because one decoy event was invoked. The framework must avoid false positives and retain evidence.

The plugin does not magically intercept every event in every resource. It must inspect and integrate the target resource's event registrations and call sites. Client-only presentation features still need client code; only authoritative decisions and sensitive operations belong on the server.

## Installation

Install this plugin using Claude Code's plugin manager or add it through a plugin marketplace. For local testing, use Claude Code's supported local plugin installation/development option for your installed version.

After installation, open Claude Code in the workspace containing your RedM resources and run `/nexocheat <ResourceName>`.

## Safety

The command creates a backup or Git checkpoint before edits when possible, avoids unrelated workspace changes, does not deploy/restart a live server, and asks before destructive operations or changes that cannot be safely inferred. Automated tests must use isolated fixtures/mocks and must not target production servers or databases. Rollback always requires explicit confirmation.
