# edge-telemetry-pipeline

raspberry pi sends fake sensor data to a mini pc running k3s. data flows through redpanda, gets processed, lands in postgres, then dbt and a dashboard.

## hardware
- hp prodesk 600 g3 mini (i5-6500t, 16gb, 256gb nvme)
- raspberry pi 3 (edge device)

## stack (planned)
k3s, redpanda, postgres, dbt, airflow, prometheus + grafana, github actions + argo cd

## status
day 1: box setup
