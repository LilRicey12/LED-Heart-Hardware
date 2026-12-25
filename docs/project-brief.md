# LED Heart Project Brief

## Project Name

Hardware-Only Sequential LED Heart

## Project Purpose

Design and construct a heart-shaped sequential LED display as my first engineering portfolio project.

The project uses hardware timing and digital logic rather than a programmable microcontroller in the finished device. It demonstrates circuit design, prototyping, testing, troubleshooting, soldering, permanent construction, and technical documentation.

## Intended Outcome

The finished device displays a repeating sequence of orange LEDs arranged in a heart shape.

The original intent was to conceal the electronics within a clean enclosure or backing structure while keeping the LEDs visible from the front. During development, the design changed to an exposed perfboard front rather than a wooden faceplate.

## Core Architecture

The implemented electrical system consists of:

1. Battery-powered supply and physical power switch
2. NE555 timer configured as an oscillator
3. CD4017 decade counter
4. LED output, current-limiting and fade circuitry
5. Heart-shaped LED arrangement
6. Permanent soldered perfboard construction

An enclosure or mounting structure was planned but intentionally left unfinished at project closeout.

## Primary Requirements

* The sequencing system must operate without a microcontroller.
* The LEDs must illuminate in a predictable repeating sequence.
* LED current must remain within safe operating limits.
* The circuit must operate reliably from the selected power source.
* The final assembly must conceal most wiring and electronics, subject to the revised exposed-front design.
* The battery and power switch must remain accessible.
* The project must be documented throughout development.

## Design Goals

* Originally use approximately 20 orange LEDs; the final build log records 30 LEDs.
* Produce a single moving or comet-like lighting sequence.
* Maintain reasonably consistent LED brightness.
* Keep the circuit understandable and serviceable.
* Build and test individual circuit sections before combining them.
* Create a final result suitable for an engineering portfolio and job fair.

## Constraints

* This is my first permanent hardware-only electronics project.
* The circuit was initially developed using a breadboard, with final construction on perfboard.
* Component choices were limited by available parts and the project deadline.
* The enclosure must be achievable with my fabrication skills.
* The circuit should avoid unnecessary complexity.

## Success Criteria

The original success criteria are retained below to distinguish intended outcomes from documented results.

| Criterion | Closeout status |
| --- | --- |
| Complete LED sequence operates correctly | Functional operation reported in session 014 |
| Circuit starts reliably when powered | Powered functional tests reported; repeated startup testing not documented |
| No components overheat during extended operation | Breadboard operation reported for approximately two hours; no formal thermal validation documented |
| Soldered assembly passes continuity and functional testing | Electrical operation reported; comprehensive continuity test record not established here |
| Enclosure protects and conceals the electronics | Not met; enclosure left unfinished at closeout |
| Final appearance suitable for portfolio presentation | Completed circuit photographs and videos available; enclosure omitted from the final project scope |
| Design process, failures, revisions, and results documented | Research, experiments, schematics, media, 15 session logs and final author reflections documented |

## Development Stages

| Stage | Status |
| --- | --- |
| 1. Define requirements and desired LED behaviour | Completed |
| 2. Learn and test the 555 timer circuit | Completed |
| 3. Learn and test the CD4017 counter | Completed |
| 4. Test individual LED output stages | Completed through component and breadboard experiments |
| 5. Combine timing and counter circuits | Completed |
| 6. Develop complete breadboard prototype | Completed |
| 7. Create final schematic | Completed as design documentation |
| 8. Plan perfboard layout | Completed as design documentation |
| 9. Assemble and solder permanent circuit | Completed |
| 10. Test and troubleshoot permanent assembly | Functional operation reported |
| 11. Build and install enclosure | Not completed; omitted at closeout |
| 12. Perform final validation and portfolio documentation | Portfolio documentation complete; formal final validation not completed |

## Design Evolution

The project initially considered a two-counter sequence with a handoff mechanism. Component availability, time constraints and implementation complexity led to a simpler architecture. The integrated breadboard design ultimately used one CD4017 with multiple LEDs per output.

The final construction also required adjustments to wiring around the ICs following an unintended reversal of the planned power and ground rails. These changes were documented in session 013. The physical wiring is represented by the as-built photographs; the retained schematics and perfboard layouts document the planned design and its evolution.

## Current Status

**Project closed on December 25, 2026; electrical build and documentation complete.**

The permanent LED heart circuit was reported working on August 19, 2026, including the installed battery supply and switch. The project includes component research, six documented experiments, initial and final schematics, perfboard planning files, construction photographs and videos, final circuit media, 15 session logs and final personal reflections.

The project was closed at the author's chosen completion standard, with the functional electrical assembly complete and the enclosure left unfinished. Formal final validation is not claimed. The [final session log](../session-logs/session_015-2026_12_25.md) and [personal reflections](../README.md#final-notes-and-reflections) record the closeout decision.

## Supporting Documentation

* [Project overview and final reflections](../README.md)
* [Learning notes](Learning-Notes/)
* [Circuit schematics](../design/schematics/)
* [Perfboard layout](../design/perfboard-layout/)
* [Experiments](../testing/experiments/)
* [Session logs](../session-logs/)
* [Final build media and as-built photographs](../media/final/)
