# Hardware-Only Sequential LED Heart

A heart-shaped LED display designed and constructed using hardware timing and digital logic, without a programmable microcontroller in the finished circuit. This project was my first major electronics portfolio project, taking an idea from component research and breadboard experiments to a working, hand-soldered perfboard assembly.

**Project status:** Closed on December 25, 2026. Electrical assembly complete and operational; final enclosure intentionally left unfinished.

**Development period:** August 2026; documentation closeout December 2026.

![Completed LED heart circuit](media/final/Final%20Build%20Photo%2015%20%28Circuit%20Complete%2C%20Angle%201%29.jpeg)

[Watch the completed circuit demonstration (.mov)](media/final/Final%20Build%20Video%203%20%28Complete%20Circuit%2C%20Angle%201%29.mov)

## Project Overview

The objective was to create a repeating, comet-like LED sequence around a heart-shaped display using hardware alone. Rather than implementing the sequence in software, the circuit uses an NE555 timer to generate a clock signal and a CD4017 decade counter to advance the LED sequence. Capacitors, diodes and resistors in the LED output circuitry shape the fading effect.

The project emphasizes understanding the components, testing individual subsystems, iterating on the design, and translating a working prototype into a permanent circuit.

## System Architecture

```mermaid
flowchart LR
    A[Battery and power switch] --> B[NE555 oscillator]
    B --> C[CD4017 decade counter]
    C --> D[LED output and fade circuitry]
    D --> E[Heart-shaped LED display]
```

- **Power:** Battery supply and physical on/off switch.
- **Timing:** NE555 in astable operation generates the clock signal.
- **Sequencing:** CD4017 advances its decoded outputs in response to clock pulses.
- **LED output:** Resistors, diodes and capacitors support current limiting and the fading effect.
- **Construction:** Permanent soldered perfboard with 30 LEDs, as recorded in the final build log.

## Design and Development

### 1. Component research and experiments

The NE555 and CD4017 were studied independently before being integrated into the full circuit. Five timer experiments and one counter experiment are documented, alongside handwritten learning notes. A programmable test signal was used during counter experimentation; the finished display itself does not require a microcontroller.

- [Component learning notes](docs/Learning-Notes/)
- [Experiment reports and test code](testing/experiments/)

### 2. Breadboard prototype

The complete circuit was assembled on breadboards to evaluate timing, LED sequencing and the fading effect. Component values were adjusted experimentally. The final breadboard design simplified the initial two-counter concept to a single CD4017 driving multiple LEDs per output.

The breadboard prototype was reported to operate correctly during an approximately two-hour run.

![Complete breadboard prototype](media/breadboard/Breadboard%20Photo%204%20%28Final%20Angle%201%29.jpeg)

[Full breadboard media collection](media/breadboard/) · [Prototype session log](session-logs/session_010-2026_08_16..md)

### 3. Circuit and perfboard design

The circuit was modeled in KiCad, and the permanent assembly was planned using DIY Layout Creator. The layout separated component placement from wiring and traces to help guide soldering and assembly.

![Final schematic](design/schematics/LED_Hardware_Heart-Final%20Design-Image.png)

[KiCad schematics and revisions](design/schematics/)

![Complete planned perfboard layout](design/perfboard-layout/Perfboard%20Layout%20%28Final%29.png)

[Component layout](design/perfboard-layout/Perfboard%20Layout%20%28Components%29.png) · [Trace layout](design/perfboard-layout/Perfboard%20Layout%20%28Traces%29.png) · [Editable perfboard design files](design/perfboard-layout/)

### 4. Permanent construction

After practicing soldering and building the timer circuit on scrap perfboard, the final assembly was constructed in two major build sessions. These sessions totaled 17.5 hours and involved component placement, power rails, IC sockets, LED output wiring, and installation of the battery and switch.

During construction, the originally planned power and ground rails were inadvertently reversed. The wiring around the ICs was adapted to accommodate the installed rails rather than undoing the entire assembly. A lifted copper pad was also repaired with a wire bridge.

The photographs below document the physical implementation, including the as-built wiring. The planned layout and schematic are retained as design records and should not be assumed to reproduce every construction-time wiring change exactly.

![Soldered underside during construction](media/construction/Final%20Build%20Photo%2011%20%28Backside%20IC%2C%20Angle%201%29.jpeg)

[Construction photographs](media/construction/) · [Final build photographs](media/final/) · [Build session 013](session-logs/session_013-2026_08_18.md) · [Build session 014](session-logs/session_014-2026_08_19.md)

## Testing and Results

| Test or milestone | Documented result |
| --- | --- |
| NE555 oscillator | Working in component experiments and soldered practice circuit |
| CD4017 sequencing | Verified using a discrete LED sequence |
| Integrated breadboard circuit | Functional; approximately two hours of operation reported |
| Timing and fade component selection | Evaluated by swapping component values and observing behaviour |
| Permanent perfboard assembly | Reported electrically functional in session 014 |
| Battery and power switch | Installed in session 014 |
| Enclosure | Left unfinished at project closeout |
| Formal final validation | Not performed or documented as complete |

These are recorded functional observations, not a claim of formal reliability qualification. No final quantified endurance, thermal or current measurements are presented here.

## Engineering Challenges

- Understanding the internal operation of the NE555 and CD4017 before integrating them.
- Revising the sequence architecture to suit available components and the project deadline.
- Selecting timing and fade components through breadboard testing.
- Translating a two-dimensional layout into a densely wired, hand-soldered assembly.
- Troubleshooting polarity, poor connections, a lifted pad and unexpected rail assignments.
- Recognizing that a multimeter's reading of a rapidly switching signal does not directly describe its waveform.

The detailed troubleshooting history and design decisions remain in the original session logs.

## Repository Structure

| Directory | Contents |
| --- | --- |
| [`docs/`](docs/) | Project brief and component learning notes |
| [`design/schematics/`](design/schematics/) | KiCad schematics, revisions and schematic images |
| [`design/perfboard-layout/`](design/perfboard-layout/) | Breadboard layout and permanent construction planning files |
| [`testing/experiments/`](testing/experiments/) | Component experiments and supporting test code |
| [`media/breadboard/`](media/breadboard/) | Component experiments and integrated prototype photos and videos |
| [`media/construction/`](media/construction/) | Progressive permanent assembly photos and videos |
| [`media/final/`](media/final/) | Completed circuit, as-built photographs and demonstration videos |
| [`session-logs/`](session-logs/) | Development history, decisions, failures and troubleshooting |

See the [project brief](docs/project-brief.md) for the original requirements and closeout status, and [session 015](session-logs/session_015-2026_12_25.md) for the final closeout log.

## Final Notes and Reflections

This was my first time taking something I designed from a concept into something that exists. It was tough, but it made me really understand and love engineering. It took me so long to close this repo as I ended up back in school for my 3rd term. Overall this is a very special project to me and I'm proud that I managed to get through it. My next project is even more ambitious and I will be using lessons I learned from this one to hopefully make it much smoother.
-Jayden
