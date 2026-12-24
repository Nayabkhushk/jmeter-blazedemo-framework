# BlazeDemo JMeter Framework

Small performance test for https://blazedemo.com (demo website).

## Structure
- test-plans/blazedemo-test.jmx
- test-data/users.csv (fake data)
- reports/

## Test setup
10 users, 10 s ramp-up, 1 loop, 1 s think time.
Flow: Home, Find Flights, Choose Flight, Purchase.
Assertions: response code 200, duration under 3000 ms.

## Requirements
Java 17 or later, Apache JMeter 5.6.3

## Run (from the project folder; add JMeter's bin folder to PATH or use the full path)
    jmeter -n -t test-plans/blazedemo-test.jmx -l reports/results.jtl -e -o reports/html-report

Before a second run, delete reports/results.jtl and reports/html-report.
Then open reports/html-report/index.html.

## Results (single run, 24 Dec 2026)

Total: 40 requests, 0 errors (0.00%), 2.87 requests/s, APDEX 0.762.

| Request | Avg (ms) | 90th pct (ms) | Max (ms) | Errors | APDEX |
|---|---|---|---|---|---|
| 01 Home Page | 982.8 | 1949.5 | 2025 | 0% | 0.450 |
| 02 Find Flights | 519.2 | 835.8 | 869 | 0% | 0.800 |
| 03 Choose Flight | 473.8 | 501.2 | 502 | 0% | 0.950 |
| 04 Purchase Flight | 499.0 | 667.7 | 682 | 0% | 0.850 |
| Total | 618.7 | 875.3 | 2025 | 0% | 0.762 |

APDEX thresholds: 500 ms (satisfied), 1500 ms (tolerating).

### Observations
- All requests passed both assertions (HTTP 200, under 3000 ms).
- Home Page was the slowest. A likely reason is that each user's first request also sets up the connection; this was not verified.
- This is a small run (10 samples per request), so treat the numbers as indicative only.
