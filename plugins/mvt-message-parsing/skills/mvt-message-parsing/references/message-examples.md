# MVT Worked Examples

Worked scenarios covering the variants a production parser has to survive, plus the matching
decision each one needs. Some scenarios contain more than one message. Each is followed by a
field-by-field reading and the checks that apply.

> **All messages in these examples were constructed for illustration**, not taken from any published
> source or from live traffic. Airline designators, flight numbers, registrations and times are
> chosen to show formatting variants and to be internally consistent. Any resemblance to actual
> registrations, operators or flights is coincidental. Airport codes are real codes used purely as
> neutral placeholders, and flight times are plausible rather than taken from any timetable.

---

## Example 1 — Departure with airborne time, estimate, delay and passengers

```
MVT
ZZ412/24.QXAAA.IST
AD0905/0917 EA1210 FRA
DL81/0015
PX162
```

**Reading**

| Field | Value |
|-------|-------|
| Flight | ZZ412, flight date day 24 (UTC, at its first point of departure) |
| Registration | QXAAA |
| Station | IST — the departure airport |
| Off-block | 09:05 UTC |
| Airborne | 09:17 UTC |
| Estimated touchdown | 12:10 UTC at FRA |
| Delay | code 81, 15 minutes |
| Passengers | 162, a single figure |

**Checks**

- Off-block 09:05 ≤ airborne 09:17 ✓
- ZZ412 is scheduled to depart at 08:50: off-block minus schedule = 15 minutes = reported delay ✓
  (a mismatch here would be a reporting difference, not a parse error)
- FRA must be on the flight's routing ✓

**Matching.** Station IST is the origin of the leg. On a system at IST this updates the outbound
flight; on a system at FRA it updates the inbound flight's estimated arrival.

---

## Example 2 — Arrival after midnight, flight line still says the previous day

```
MVT
ZZ415/24.QXAAB.FRA
AA0012/0019
```

**Reading**

| Field | Value |
|-------|-------|
| Flight | ZZ415, flight date day 24; scheduled IST 21:00 UTC → FRA 23:55 UTC |
| Station | FRA — the arrival airport |
| Touchdown | 00:12 UTC |
| On-block | 00:19 UTC |

**The trap.** The times have no day. Attaching the flight-line day gives touchdown at 00:12 on the
24th — before the flight took off. Resolved against the scheduled arrival (23:55 on the 24th), the
nearest candidate is 00:12 on the **25th**.

**Checks**

- Airborne (from the departure message) < touchdown — only true once the date is resolved to the
  25th ✓
- Touchdown ≤ on-block ✓

**Matching.** Key on flight date 24, not 25. The flight-line day does not change in the arrival
message.

---

## Example 3 — Delay before off-block: next information, then a new estimate

First message, when no new departure time can be given yet:

```
MVT
ZZ7031/24.QXAAC.AYT
NI241045
DL93
SI AWAITING INBOUND AIRCRAFT
```

Later, once the new time is known:

```
MVT
ZZ7031/24.QXAAC.AYT
ED241130
DL93
```

**Reading**

| Message | Field | Value |
|---------|-------|-------|
| First | Next information | 10:45 UTC on the 24th |
| First | Delay | code 93, no duration yet |
| First | SI | free text, kept verbatim |
| Second | Estimated departure | 11:30 UTC on the 24th |
| Second | Delay | code 93, still no duration |

**Checks**

- A delay code without a duration is legitimate on `NI` and `ED` messages. The code-count against
  duration-count check applies only when durations are present ✓
- No actual times are present. If an `AD` for this leg is already stored, neither message may
  overwrite it.
- Both groups carry the day, as `NI` and `ED` normally do.

**Expect repeats.** If the inbound aircraft slips further, more `NI` or `ED` messages follow. The
latest issued one is current — order them by when they were sent, not by the time they give.

---

## Example 4 — Two delay reasons, mixed time lengths, three-letter designator

```
MVT
ZZX88/03.QXAAD.ESB
AD030742/0755 EA0920 ADB
DL87/41/0020/0012
PX171
```

**Reading**

| Field | Value |
|-------|-------|
| Flight | `ZZX` + `88` — a three-letter designator |
| Flight date | day 03 |
| Off-block | 07:42 UTC on the 3rd (6-digit group) |
| Airborne | 07:55 UTC (4-digit group, same day by proximity) |
| Estimated touchdown | 09:20 UTC at ADB |
| Delays | code 87 for 20 minutes, code 41 for 12 minutes |

**Checks**

- Two codes, two durations, paired in order: 87→0020, 41→0012 ✓
- Total delay 32 minutes. Compare with off-block minus schedule; a difference is a reporting
  matter, not a parsing one.

**The trap.** A loose pattern can read `ZZ` + `X88`, which is not a flight number. The order in which
the designator forms are tried matters less than validating the whole identifier: the flight
number must be digits, optionally followed by one suffix letter, and the whole flight line must
match.

---

## Example 5 — Correction with an erased time

```
COR
MVT
ZZ415/24.QXAAB.FRA
AA999999/250021
```

**Reading**

| Field | Value |
|-------|-------|
| Correction | yes — replaces the arrival message in Example 2 |
| Touchdown | all nines in a correction: **erase** the stored touchdown |
| On-block | 00:21 UTC on the 25th — replaces 00:19 |

**Checks**

- After applying: touchdown empty, on-block 00:21 on the 25th.
- A parser that range-checks `99:99` and drops the group leaves the old touchdown in place — the
  opposite of what the sender asked for.

**Variation.** Some senders put `COR` on the same line as `MVT` (`COR MVT`). Accept both.

---

## Example 6 — Return to ramp, then a new departure

```
MVT
ZZ218/24.QXAAE.SAW
AD1410 RR1428
SI TECHNICAL
```

followed later by

```
MVT
ZZ218/24.QXAAE.SAW
AD1536/1549 EA1930 LHR
DL41/0126
```

Schedule: ZZ218 departs SAW at 14:10 UTC.

**Reading**

| Message | Meaning |
|---------|---------|
| First | Left the stand at 14:10, returned to the ramp at 14:28 |
| Second | Left again at 15:36, airborne 15:49, estimated touchdown 19:30 at LHR |

**Checks**

- The second `AD` is the active departure and **replaces** the first off-block. It must not be
  rejected as a duplicate and must not create a second flight.
- Keep the first off-block and the return time in history if you report irregularities.
- Delay 0126 is one hour 26 minutes = 15:36 − 14:10 against the 14:10 schedule ✓
- A second departure is not guaranteed: had the flight been cancelled after the return, no further
  `AD` would come.

---

## Example 7 — Long delay, closer to the next day's departure than to its own

```
MVT
ZZ905/24.QXAAF.ADB
AD250835/0848 EA251220 AMS
DL41/1500
```

Schedule: ZZ905 operates daily ADB→AMS at 17:35 UTC.

**Reading**

| Field | Value |
|-------|-------|
| Flight | ZZ905, flight date day 24 |
| Off-block | 08:35 UTC on the 25th |
| Estimated touchdown | 12:20 UTC on the 25th at AMS |
| Delay | code 41, 15 hours |

**The trap.** The off-block time is fifteen hours after the 24th's 17:35 departure and nine hours
before the 25th's. Matching by nearest scheduled time picks the **25th** — wrong. The flight-line
day says 24, and it must take priority over time proximity whenever present.

**Checks**

- Off-block minus the matched schedule (24th, 17:35) = 15 hours = reported delay ✓ — which confirms
  the match.
- The 25th's operation is still to come; when it reports its own off-block, both flights end up
  with correct times.

---

## Example 8 — Multi-leg flight: passengers per destination, flight date on a later leg

Routing: ZZ631 IST → ESB → DXB. Scheduled IST 22:30 UTC on the 24th, ESB 01:40 UTC on the 25th.

```
MVT
ZZ631/24.QXAAG.IST
AD2238/2251 EA2345 ESB
PX42/103
```

later, from the intermediate stop:

```
MVT
ZZ631/24.QXAAG.ESB
AD250148/0201 EA0545 DXB
PX103
```

**Reading**

| Message | Field | Value |
|---------|-------|-------|
| First | Leg | IST → ESB, the first leg |
| First | Off-block / airborne | 22:38 / 22:51 UTC on the 24th |
| First | Passengers | 42 for ESB, 103 for DXB — one figure per destination, in route order |
| Second | Leg | ESB → DXB, identified by station ESB |
| Second | Flight date | still day 24, although this leg departs on the 25th |
| Second | Off-block / airborne | 01:48 / 02:01 UTC on the 25th |
| Second | Passengers | 103 for DXB — the same passengers continuing from IST |

**The traps.**

- Keeping only the first `PX` figure records 42 passengers on a flight carrying 145.
- Keying the second leg on its own departure day (25) finds nothing, or finds the next day's
  operation. The flight date stays 24 on every leg; the station picks the leg. If the sender adds a
  flight leg date group, it would give 25 for this leg.

**Checks**

- Two `PX` figures, two destinations after IST on the routing ✓
- Second-leg off-block within a bounded window of the leg's own schedule (01:40 on the 25th) ✓

---

## Summary of traps

| Trap | Shows up in | Consequence if missed |
|------|-------------|----------------------|
| Flight-line day is the flight date at its first origin | 2, 7, 8 | event attached to the wrong flight or leg |
| 4-digit time crosses midnight | 2 | event placed a day early; touchdown before take-off |
| Nearest-schedule matching on long delays | 7 | next day's flight gets this flight's times |
| Three-letter designator | 4 | flight number unparseable |
| All-nines erasure in a correction | 5 | stale time left in place |
| Return to ramp | 6 | second departure rejected or duplicated |
| `NI` and `ED` read as one message type | 3 | estimate lost or next-information time stored as a departure estimate |
| Estimate ordered by its value instead of issue time | 3 | stale estimate kept |
| `PX` with several figures | 8 | passengers lost |
