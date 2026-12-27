# MVT Worked Examples

Seven messages covering the variants a production parser has to survive, plus the matching
decision each one needs. Each is followed by a field-by-field reading and the checks that apply.

> **All identifiers in these examples are synthetic**, and the messages were constructed for this
> document rather than taken from any published source. Airline designators, flight numbers,
> registrations and times are chosen to illustrate formatting variants and to be internally
> consistent. They do not correspond to any real flight, operator or aircraft. Airport codes are
> real codes used purely as neutral placeholders.

---

## Example 1 — Departure with airborne time, estimate, delay and passengers

```
MVT
ZZ412/24.XYABC.IST
AD0905/0917 EA1210 FRA
DL81/0015
PX162
```

**Reading**

| Field | Value |
|-------|-------|
| Flight | ZZ412, scheduled departure day 24 (UTC, at origin) |
| Registration | XYABC |
| Station | IST — where the departure happened |
| Off-block | 09:05 UTC |
| Airborne | 09:17 UTC |
| Estimated arrival | 12:10 UTC at FRA |
| Delay | code 81, 15 minutes |
| Passengers | 162, as reported by the sender |

**Checks**

- Off-block 09:05 ≤ airborne 09:17 ✓
- If ZZ412 is scheduled at 08:50, off-block minus schedule = 15 minutes = reported delay ✓ (a
  mismatch here would be a reporting difference, not a parse error)
- FRA must be on the flight's routing ✓

**Matching.** Station IST is the origin of the leg. On a system at IST this updates the outbound
flight; on a system at FRA it updates the inbound flight's estimated arrival.

---

## Example 2 — Arrival after midnight, flight line still says the previous day

```
MVT
ZZ415/24.XYPQR.FRA
AA0012/0019
```

**Reading**

| Field | Value |
|-------|-------|
| Flight | ZZ415, scheduled departure day 24 (IST 21:00 UTC) |
| Station | FRA — where the arrival happened |
| Touchdown | 00:12 UTC |
| On-block | 00:19 UTC |

**The trap.** The times have no day. Attaching the flight-line day gives touchdown at 00:12 on the
24th — before the flight took off. The day must be resolved against the schedule: this leg was
scheduled to leave IST at 21:00 and arrive around 23:55 on the 24th, so the candidate nearest to it is 00:12 on the
**25th**.

**Checks**

- Airborne (from the departure message) < touchdown — only true once the date is resolved to the
  25th ✓
- Touchdown ≤ on-block ✓

**Matching.** Key on day 24, not 25. The flight-line day is the origin departure day, even in an
arrival message.

---

## Example 3 — Delay before off-block, with next information

```
MVT
ZZ7031/24.XYDEF.AYT
ED241130
DL93
NI241045
SI AWAITING INBOUND AIRCRAFT
```

**Reading**

| Field | Value |
|-------|-------|
| Flight | ZZ7031, day 24 |
| Station | AYT |
| New estimated departure | 11:30 UTC on the 24th |
| Delay | code 93, no duration yet |
| Next information | 10:45 UTC on the 24th |
| SI | free text, kept verbatim |

**Checks**

- A delay code without a duration is legitimate on an estimate ✓
- No actual times are present. If an `AD` for this leg is already stored, this message must not
  overwrite it.

**Expect repeats.** If the inbound aircraft slips further, another `ED` follows and supersedes this
one.

---

## Example 4 — Two delay reasons, mixed time lengths, three-letter designator

```
MVT
ZZX88/03.XYGHK.ESB
AD030742/0755 EA0920 ADB
DL87/41/0020/0012
PX171
```

**Reading**

| Field | Value |
|-------|-------|
| Flight | `ZZX` + `88` — three-letter designator matched first |
| Day | 03 |
| Off-block | 07:42 UTC on the 3rd (6-digit group) |
| Airborne | 07:55 UTC (4-digit group, same day by proximity) |
| Estimated arrival | 09:20 UTC at ADB |
| Delays | code 87 for 20 minutes, code 41 for 12 minutes |

**Checks**

- Two codes, two durations, paired in order: 87→0020, 41→0012 ✓
- Total delay 32 minutes. Compare with off-block minus schedule; a difference is a reporting
  matter, not a parsing one.

**The trap.** Matching the two-character designator first would read `ZZ` + `X88`, which is not a
flight number. Match three alphabetic characters first.

---

## Example 5 — Correction with an erased time

```
COR MVT
ZZ415/24.XYPQR.FRA
AA999999/250021
```

**Reading**

| Field | Value |
|-------|-------|
| Correction | yes — replaces the arrival message in Example 2 |
| Touchdown | all nines: **erase** the stored touchdown |
| On-block | 00:21 UTC on the 25th — replaces 00:19 |

**Checks**

- After applying: touchdown empty, on-block 00:21 on the 25th.
- A parser that range-checks `99:99` and drops the group leaves the old touchdown in place — the
  opposite of what the sender asked for.

**Variation.** Some senders put `COR` on its own line above `MVT`. Accept both.

---

## Example 6 — Return to ramp, then a new departure

```
MVT
ZZ218/24.XYJKL.SAW
AD1410 RR1428
SI TECHNICAL
```

followed later by

```
MVT
ZZ218/24.XYJKL.SAW
AD1536/1549 EA1805 LHR
DL41/0126
```

**Reading**

| Message | Meaning |
|---------|---------|
| First | Left the stand at 14:10, returned to the ramp at 14:28 |
| Second | Left again at 15:36, airborne 15:49, estimated arrival 18:05 at LHR |

**Checks**

- The second `AD` must **replace** the first off-block, not be rejected as a duplicate and not create
  a second flight.
- Keep the first off-block and the return time in history if you report irregularities.
- Delay 0126 is one hour 26 minutes.

---

## Example 7 — Long delay past the next day's operation

```
MVT
ZZ905/24.XYMNO.ADB
AD250835/0848 EA251040 AMS
DL41/1500
```

Schedule: ZZ905 operates daily ADB→AMS at 17:35 UTC.

**Reading**

| Field | Value |
|-------|-------|
| Flight | ZZ905, day 24 |
| Off-block | 08:35 UTC on the 25th |
| Delay | code 41, 15 hours |

**The trap.** The off-block time is nine hours from the 25th's 17:35 departure and fifteen hours
from the 24th's. Matching by nearest scheduled time picks the **25th** — wrong. The flight-line day
says 24, and it must take priority over time proximity whenever present.

**Checks**

- Off-block minus the matched schedule (24th, 17:35) = 15 hours = reported delay ✓ — which confirms
  the match.
- If the 25th's operation later reports its own off-block, both flights end up with correct times.

---

## Summary of traps

| Trap | Shows up in | Consequence if missed |
|------|-------------|----------------------|
| Flight-line day is origin departure day | 2, 7 | arrival or delayed departure attached to the wrong flight |
| 4-digit time crosses midnight | 2 | event placed a day early; touchdown before takeoff |
| Nearest-schedule matching on long delays | 7 | next day's flight gets this flight's times |
| Three-letter designator | 4 | flight number unparseable |
| All-nines erasure | 5 | stale time left in place |
| Return to ramp | 6 | second departure rejected or duplicated |
| Estimate after actual | 3 | actual off-block overwritten by an estimate |
