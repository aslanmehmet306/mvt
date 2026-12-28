# MVT — Type B movement message parsing

Implementation notes for the **Aircraft Movement Message (MVT)**, the IATA Type B message that
reports when an aircraft actually moved, packaged as a skill you can hand to an AI model.

---

## Why this exists

The MVT format is specified. Using it is not the hard part. The hard part is deciding which flight
a message belongs to.

The message names a carrier, a flight number, a day of month and a station, and nothing else. The
day is the flight's departure day at its first point of departure, in UTC — unchanged when the
message reports an arrival after midnight, and unchanged on every later leg.
Times may or may not carry a day. A flight delayed past the next day's departure looks, by time
alone, like the next day's flight. Codeshares arrive under the operating carrier's number. A
corrected time can arrive as all nines, meaning "erase". None of this is a defect — it is what live
traffic looks like, and an ingestion pipeline either knows about it or quietly attaches real
events to the wrong flight.

This repository writes that knowledge down.

## What's here

| Path | |
|------|---|
| `plugins/mvt-message-parsing/` | The knowledge, as a Claude plugin containing the `mvt-message-parsing` skill |

## The skill

`SKILL.md` plus one reference file of worked examples, in
`plugins/mvt-message-parsing/skills/mvt-message-parsing/`. Install it as a plugin (below), drop the
folder into wherever your tooling looks for skills, or paste the contents into a system prompt. It
covers the flight line, the movement variants, time groups and date resolution, delay codes,
corrections, flight matching, ordering and duplicates, and the cross-checks that catch a silently
wrong match.

The single most useful thing in it: **the day in the flight line is the flight date at its first
point of departure, and it outranks time proximity.** Matching a delayed flight by "nearest scheduled time" hands its
off-block to the next day's operation.

### Install

**Claude Code** — install the plugin from this repository:

```
/plugin install mvt-message-parsing --marketplace aslanmehmet306/mvt
```

**Claude apps** — zip the `mvt-message-parsing` folder and upload it as a skill.

**Other agents** — copy the `mvt-message-parsing` folder into the agent's skills directory.

The plugin is Markdown only: no hooks, no scripts, no network access.

## Scope

These are implementation notes, not a specification, and they are **not affiliated with or endorsed
by IATA**. They contain no element tables, format notation, or examples from any published standard;
every example message here was constructed for this repository and is synthetic. For authoritative
definitions, consult the officially licensed IATA publications — the MVT is defined in the Airport
Handling Manual. See [NOTICE.md](NOTICE.md).

The intent is to be complementary: a specification tells you what carriers are supposed to send,
these notes record what they actually send.

## Related

[LDM — Type B load message parsing](https://github.com/aslanmehmet306/ldm): the companion notes and
plugin for the Load Distribution Message.

## Contributing

Coverage is deliberate rather than exhaustive. If you have a message this mishandles, that is the
interesting case — open an issue with the message **redacted of any real flight, registration or
operator identity**. A synthetic message that reproduces the shape is more useful than a real one.

## Licence

Documentation and skill files: CC BY 4.0. See `LICENSE`.
