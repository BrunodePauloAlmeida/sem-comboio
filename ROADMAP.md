# Roadmap

## Where this is going

A tested bus-control engine and simulator that show, line by line and with honest uncertainty, how much waiting Rio could save by stopping bunching.

## Constraints

- The workspace desktop has no internet. The trip table is exported and uploaded in a session; tests start on generated lines.
- No stop positions or passenger counts in the data: both are generated, with stated parameters that are varied in every result.
- Control must run faster than real time: a decision every few seconds for a whole corridor.
- No machine learning.

## Phases

### 1. Simulator core
- [ ] Line model: stops, segments, stochastic times, boarding that depends on headway, capacity
- [ ] Deterministic event engine with seeds and common random numbers
- [ ] Analytic checks on simple cases (a single bus, constant headways)

### 2. Calibration on real trips
- [ ] Trip-time distributions per line, direction and hour from the records
- [ ] Fitting segment-time parameters until simulated trip times match
- [ ] Kolmogorov-Smirnov distance on held-out days

### 3. Baselines
- [ ] No control, schedule-based holding, forward-headway and two-way-headway rules
- [ ] Bunching metrics: headway coefficient of variation, excess waiting, share of bunched arrivals

### 4. Model-predictive control
- [ ] Prediction model of the next buses and stops
- [ ] Linear or quadratic program for holding and speed advice; limits on holding
- [ ] Brute-force check on small instances; solve time per decision

### 5. Corridors and robustness
- [ ] Many lines on shared corridors
- [ ] Demand levels, breakdowns, control limits; confidence intervals over seeds

### 6. Live view
- [ ] Line diagram with buses moving, with and without control

## Done means

- For at least 50 lines, simulated trip-time distributions match the real ones on held-out weekdays with a KS distance under 0.10 in at least 80% of line-hour groups.
- The control program equals brute-force search on 500 small instances.
- On those 50 lines at peak hours, model-predictive control cuts mean excess waiting by at least 30% against no control, and by at least 10% against the best simple rule. It must not raise mean trip time by more than 3%. All results are reported with 95% confidence intervals over at least 100 seeds.
- Each control decision for a full corridor takes under 1 second, and a simulated peak hour of a corridor runs in under 30 seconds.
- Same seed, same results, byte for byte.

## Open decisions

- Which lines first (long, busy, with known bunching).
- Holding limit per stop, and whether speed advice is allowed.
- Passenger arrival model (random, or partly timed to the schedule).
- How stops are generated along a line without real stop data.

## Later

- Coordinated control across lines that share stops.
- Effect of dedicated bus lanes (lower variability) on the same lines.
