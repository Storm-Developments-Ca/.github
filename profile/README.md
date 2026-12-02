# Storm Developments

Canadian cloud infrastructure. Hosted and Operated in Canada.
https://stormdevelopments.ca

## What is here

These repositories are mirrors. The source of record is
https://git.stormdevelopments.ca/official-public, and every push there lands here.

### [spellbook-engine](https://github.com/Storm-Developments-Ca/spellbook-engine)

The SpellBlock syntax engine: splits a document into markdown and block
segments, and refuses what the syntax forbids.

### [dj-spellbook](https://github.com/Storm-Developments-Ca/dj-spellbook)

The complete SpellBlock renderer for Django: renders markdown with SpellBlocks
to HTML, and lets you build your own blocks as Django templates.

Documentation for both: https://spellbook.stormsites.ca

### [storm-pulse](https://github.com/Storm-Developments-Ca/storm-pulse)

The rootless fleet agent. It connects outbound to your control plane over a
mutual-TLS WebSocket, streams metrics, logs and events, and runs whitelisted
commands. It opens no listening ports and never runs as root: every
`stormpulse` command refuses UID 0 before it parses an argument.

Five independent security layers:

- **Network**: no inbound ports. The agent initiates every connection.
- **Transport**: mutual TLS, with a per-agent certificate from a private CA
  that can be revoked on its own. The agent renews it from 30 days before expiry.
- **Application**: HMAC-SHA256, a nonce and an expiry on every command, so a
  forged or replayed command is refused.
- **Execution**: whitelisted commands only, absolute paths, `shell=False`,
  typed and validated parameters.
- **OS**: a sudo-less operator user against rootless Docker, no docker group,
  `NoNewPrivileges` on the systemd user unit.

It is a kernel with Integrations plugged in. The kernel connects, proves
identity, dispatches commands and ships telemetry, and names no Integration.
Garage, Caddy, rclone and OpenZFS are each one package written against the
same contract yours would use.

The [Security Architecture](https://git.stormdevelopments.ca/official-public/storm-pulse/wiki/Security-Architecture)
page has the threat model, including what the design does not defend against.

### [dj-mercury](https://github.com/Storm-Developments-Ca/dj-mercury)

Counts what a Django test costs in trips to the database, and fails the test
when that cost is a bug. On a laptop the database is next door, so forty
queries look free. In production each one is a round trip over a network. A
stopwatch cannot see that. A count can.

Wrap a block in `performance_monitor(queries=4)` and it fails over the limit,
naming the line that sent the queries. Two things fail with no limit written:
the same query repeated from one line three or more times, and an exact
duplicate. Django is the only dependency.

## Issues and pull requests

Open them here, on the repository they concern. A pull request is reviewed
here and applied on the source repository, so it reaches this mirror with the
next push and is closed here, not merged.
