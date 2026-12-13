# Tribal Wars World Registry

A versioned JSON registry of Tribal Wars worlds, maintained by a Node.js discovery pipeline. It gives the map generator and website a shared list of worlds, including their market, category, and start time.

[Published registry](https://raw.githubusercontent.com/mitchellmos/tribalwars-config/main/worlds.json) · [JSON Schema](schema/worlds.schema.json) · [Live maps](https://superdogmaps.com/)

## How it works

1. The updater discovers worlds from each enabled market’s public world selector and reads start dates from the world settings pages. It includes regular, casual, and special worlds and skips speed servers.
2. Market-specific date formats and time zones convert local start times to UTC. Policy checks, a 72-hour grace period for missing worlds, and manual overrides help protect the registry from transient discovery failures.
3. A GitHub Actions workflow runs daily at 20:00 UTC. It validates the result, commits changes to the registry or removal state, and sends a Discord notification when the published registry changes.

The [map generator](https://github.com/mitchellmos/tribalwars-map) uses the registry to decide which worlds to render. The [website build](https://github.com/mitchellmos/maps-website) uses it to generate navigation and pages for English worlds.

## Try it locally

Requires Node.js 24 LTS.

```bash
git clone https://github.com/mitchellmos/tribalwars-config.git
cd tribalwars-config
npm ci
npm test
npm run validate
```

Run `npm run preview` to fetch the live game pages and print the proposed registry without writing files. Run `npm run update` to apply the update locally.

## Registry contract

`worlds.json` contains `schemaVersion`, `defaultDurationDays`, and a `worlds` array. Each world has an ID, name, URL, market, category, and ISO 8601 start time in UTC. The optional `durationDays` overrides the default lookback for conquest and loss maps. Consumers validate the schema before using the registry and retain their previously published output if the registry is unavailable or invalid.

| File | Purpose |
| --- | --- |
| [`markets.json`](markets.json) | Market URLs, localized labels, date formats, and IANA time zones. Set `enabled` to `false` to exclude a market. |
| [`policy.json`](policy.json) | Discovery thresholds, retries, map lookback default, and removal grace period. |
| [`overrides.json`](overrides.json) | Manual inclusions, exclusions, and per-world duration overrides. |
| [`schema/worlds.schema.json`](schema/worlds.schema.json) | Schema for the published registry. |

For a separate deployment, the [update workflow](.github/workflows/update-worlds.yml) needs permission to write repository contents and the `DISCORD_WEBHOOK_URL` Actions secret to send change notifications. The [Discord test workflow](.github/workflows/test-discord.yml) verifies the webhook independently.
