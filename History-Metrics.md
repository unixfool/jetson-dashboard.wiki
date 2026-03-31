# History & Metrics

View historical performance data with charts ranging from 1 hour to 30 days.

---

## Overview

The History page displays time-series charts from a SQLite database that stores metrics at three aggregation levels automatically.

---

## Database Structure

| Table | Interval | Retention |
|---|---|---|
| `metrics_1s` | Every 1 second | Last 1 hour |
| `metrics_1m` | Every 1 minute | Last 7 days |
| `metrics_1h` | Every 1 hour | Last 30 days |

Aggregation and cleanup run automatically in the background. No manual maintenance needed.

Database location: `data/metrics.db`

---

## Available Charts

| Chart | Metric | Unit |
|---|---|---|
| CPU Usage | Overall CPU utilization | % |
| GPU Usage | GPU utilization | % |
| Memory Usage | RAM used | % |
| Memory Used | Absolute RAM consumption | MB/GB |
| Network RX | Incoming network traffic | KB/s |
| Network TX | Outgoing network traffic | KB/s |
| Temperature | Maximum sensor temperature | °C |

---

## Time Ranges

| Range | Data source | Resolution |
|---|---|---|
| 1H | `metrics_1s` | 1 second |
| 6H | `metrics_1m` | 1 minute |
| 24H | `metrics_1m` | 1 minute |
| 7D | `metrics_1h` | 1 hour |
| 30D | `metrics_1h` | 1 hour |

---

## Using the History Page

1. Go to **Dashboard → History**
2. Select a time range (1H, 6H, 24H, 7D, 30D)
3. Select a metric from the chart tabs
4. Hover over any point to see the exact value and timestamp
5. Charts update automatically when new data arrives

---

## Database Management

### Check database size

```bash
ls -lh /opt/jetson-dashboard/data/metrics.db
```

### Manual cleanup (if database grows too large)

The automatic cleanup retains:
- 1 hour of 1-second data
- 7 days of 1-minute data
- 30 days of 1-hour data

If the database grows unexpectedly large, restart the backend to trigger a cleanup cycle:

```bash
docker compose restart backend
```

### Export data

```bash
# Export all metrics to CSV
docker exec jetson-dashboard-backend python3 -c "
import sqlite3, csv, sys
conn = sqlite3.connect('/app/data/metrics.db')
for table in ['metrics_1s', 'metrics_1m', 'metrics_1h']:
    try:
        cur = conn.execute(f'SELECT * FROM {table} LIMIT 1000')
        cols = [d[0] for d in cur.description]
        rows = cur.fetchall()
        with open(f'/app/data/{table}.csv', 'w', newline='') as f:
            csv.writer(f).writerows([cols] + rows)
        print(f'{table}: {len(rows)} rows exported')
    except Exception as e:
        print(f'{table}: {e}')
conn.close()
"
```

---

## Metrics Not Appearing?

If charts show no data:

```bash
# Check metrics are being collected
docker logs jetson-dashboard-backend 2>&1 | grep -i "metric\|broadcast" | tail -10

# Check database has data
docker exec jetson-dashboard-backend python3 -c "
import sqlite3
conn = sqlite3.connect('/app/data/metrics.db')
for t in ['metrics_1s','metrics_1m','metrics_1h']:
    try:
        count = conn.execute(f'SELECT COUNT(*) FROM {t}').fetchone()[0]
        print(f'{t}: {count} rows')
    except Exception as e:
        print(f'{t}: {e}')
conn.close()
"
```

The dashboard needs to be running for at least 1 minute before the 1-minute aggregation table has data.
