# MVT Message Parsing

Field-observed knowledge for parsing the **Aircraft Movement Message (MVT)**, the IATA Type B
message that tells the stations on a route when an aircraft actually left the stand, took off,
landed and reached the stand, and why it was late.

The MVT format is specified. What carriers actually send, and what it takes to attach each message
to the right flight, is not. This plugin gives Claude that knowledge.

## What Claude learns

- The flight line: designators of two or three characters, operational suffixes, and a day of
  month that is the **flight date at its first point of departure, in UTC** — unchanged in the
  arrival message and on later legs — plus the separate flight leg date
- The movement variants: actual departure and arrival pairs, next information versus estimated
  departure, estimated take-off, touchdown and on-block, return to ramp and return from airborne
- Time groups with and without a day, midnight and month-end rollover, and why a 4-digit time
  must be dated against the schedule rather than the flight line
- Delay codes and durations, single and paired, sub-code refinements, and why their sum may differ
  from the actual delay
- Passenger figures given per destination on multi-leg flights
- Corrections, and erasure of a time sent as all nines
- **Matching a message to a flight**: the date, the leg, same-day repeats, long delays past the next
  day's operation, codeshares, and what to do with messages that match nothing
- Ordering actuals by event and estimates by issue time, duplicates, and precedence between MVT and
  aircraft-generated MVA
- Cross-checks that catch a plausible time attached to the wrong flight

## Install

In Claude Code:

```
/plugin install mvt-message-parsing --marketplace aslanmehmet306/mvt
```

## When it activates

Ask Claude to parse, generate or validate an MVT, paste raw Type B text that begins with `MVT` or
`MVA`, debug a "flight not found" or wrong-flight match, or design an MVT ingestion pipeline for an
AODB or A-CDM system. The skill is `mvt-message-parsing`.

## What this plugin runs

Nothing. It contains one skill (`SKILL.md`) and one reference file of worked examples, both plain
Markdown. It has no hooks, no MCP servers, no scripts, makes no network requests and sends no
data anywhere.

## Scope

These are independent implementation notes, not a specification, and they are **not affiliated
with or endorsed by IATA**. They contain no element tables, format notation or examples from any
published standard. Every example message was constructed for illustration; any resemblance to
actual registrations, operators or flights is coincidental. For authoritative definitions, consult the officially licensed
IATA publications; the MVT is defined in the Airport Handling Manual. IATA, AHM and related marks
are the property of the International Air Transport Association.

## Related

LDM Message Parsing, the companion plugin for the Load Distribution Message:
https://github.com/aslanmehmet306/ldm

## Licence

Skill and documentation files: Creative Commons Attribution 4.0 International (CC BY 4.0).
See `LICENSE`.
