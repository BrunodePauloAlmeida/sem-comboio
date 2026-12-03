# Research notes

Facts measured on 2 December 2026 by querying the public BigQuery project `datario` (Data.Rio, City of Rio de Janeiro).

## Trips (`transporte_rodoviario_municipal.viagem_onibus`, weekdays of October 2026)

- 400 lines have at least one line-direction-hour group with 30 or more trips. There are 9,890 such groups.
- Trip time (`tempo_viagem`): quartiles of about 45, 66 and 87 minutes.
- Coefficient of variation of trip time within each line, direction and hour: quartiles 0.10, 0.12 and 0.15. A tail reaches above 1.0, which also points at data defects to clean.
- Columns available: date, trip id, departure and arrival, consortium, day type, line, direction, route, trip and shape ids, vehicle, planned distance, trip time. No stop times, no passenger counts, no route shapes.

## Methods (standard references)

- Bus bunching is an unstable process: a delayed bus meets more waiting passengers and falls further behind. Holding control (schedule-based or headway-based) and model-predictive control are standard remedies in the transit operations literature.
- Common random numbers and confidence intervals over seeds for comparing simulated policies.
