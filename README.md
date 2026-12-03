# Sem Comboio

**Stopping Rio's buses from bunching. A bus-line simulator calibrated on the City's real trip records, and real-time control (holding at stops and speed advice) solved as an optimisation every few seconds, so buses arrive evenly instead of in pairs followed by long gaps.**

Anyone who waits for a bus in Rio knows the pattern: a long wait, then two or three buses of the same line arrive together. Bunching is unstable by nature. A bus that falls a little behind finds more people waiting, so it falls further behind, while the bus behind it catches up. The fix is control: hold a bus a little at a stop, or ask it to slow down, so that headways stay even. Sem Comboio ("no convoy") builds that control and proves, in simulation, how much waiting it saves.

## The hard problem

1. **A line simulator calibrated on reality.** Buses move along a line between stops with stochastic segment times and passenger boarding that grows with the headway. Each line's trip-time distribution by hour is fitted to the real records, and the simulator must reproduce it.
2. **Control as optimisation.** At every decision point, a model-predictive controller solves a linear or quadratic program over the next buses and stops. It chooses holding times and speed advice that minimise expected waiting plus in-vehicle delay, subject to a maximum hold and to the timetable.
3. **Baselines.** No control, schedule-based holding, and simple headway-based rules (forward headway, two-way headway), all in the same simulator, for a fair comparison.
4. **Many lines at once.** Lines that share corridors interact. The simulator runs whole corridors with many lines, which tests the controller at scale and in real time.
5. **Robustness.** Results across demand levels, disruptions (a bus breaking down) and control limits, with confidence intervals over many seeds.
6. **A live view.** Watch a line with and without control: the bunches form, and the controller pulls them apart.

## How it is checked

- The simulator is accepted only if its trip-time distributions match the real ones (Kolmogorov-Smirnov distance) on held-out days.
- The controller's optimisation is checked against brute-force search on small instances.
- Every comparison uses common random numbers, many seeds and confidence intervals.

Exact targets are in [ROADMAP.md](ROADMAP.md).

## Data

Open data of the City of Rio de Janeiro (Data.Rio), from the public BigQuery project `datario`: `transporte_rodoviario_municipal.viagem_onibus` (completed trips with times per line, direction and hour). Stop positions and passenger counts are not in the data. Stops and passenger arrivals are generated, with their parameters stated and varied. The trip table is exported and uploaded in a session; tests start on generated lines.

## Rules this project follows

- No machine learning: simulation and optimisation-based control.
- The simulator is deterministic for a given seed.
- Results describe the calibrated model, not measurements of real passengers.

## Status

Starting point only. See [ROADMAP.md](ROADMAP.md) and [docs/research.md](docs/research.md).

## Built with

Python 3.12, NumPy, HiGHS (`highspy`) for the control programs, FastAPI and a TypeScript live view.

## Setup

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -e ".[dev]"
pytest
```

## License

MIT. See [LICENSE](LICENSE).
