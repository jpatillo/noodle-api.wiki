Welcome to the noodle-api wiki!


# Database Schema

## Telemetry

| Collection | Document  | Collection | Document   |
|------------|-----------|------------|------------|
| telemetry  | device id | YearMonth  | DayOfMonth |

example: telemetry > 01-0000000000 > 202001 > 01

### DayOfMonth

The DayOfMonth document has keys which correspond to the time the backend logs the telemetry. (TODO: have the device report its own time).

