# Alerts

Configure automatic notifications when metrics exceed thresholds.

---

## Overview

The alert system evaluates up to 10 configurable rules every 1.5 seconds against live metrics. When a rule triggers, it sends notifications via Gmail and/or Telegram.

---

## Configuring Rules

Go to **Dashboard → Alerts → Rules tab**.

| Field | Description |
|---|---|
| Name | Descriptive name for the alert |
| Metric | What to monitor (see list below) |
| Condition | `>`, `<`, `>=`, `<=`, `==` |
| Threshold | Numeric value to compare against |
| Duration | Seconds the condition must be true before alerting |
| Cooldown | Seconds between repeated alerts for the same rule |

### Available Metrics

| Metric | Unit | Example threshold |
|---|---|---|
| `cpu_percent` | % | > 90 |
| `gpu_percent` | % | > 85 |
| `memory_percent` | % | > 85 |
| `disk_percent` | % | > 80 |
| `temperature_max` | °C | > 80 |
| `battery_voltage` | V | < 11.5 |
| `network_rx_bytes_sec` | B/s | > 10000000 |

---

## Email Notifications (Gmail)

1. Enable 2-Step Verification on your Google account
2. Go to [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)
3. Create an App Password for "Mail"
4. In the dashboard: **Alerts → Notifications tab**
   - SMTP Host: `smtp.gmail.com`
   - SMTP Port: `587`
   - Username: your Gmail address
   - Password: the App Password (not your Google password)
   - From: your Gmail address
   - To: recipient email address
5. Click **Test** to verify

> **Note:** Regular Gmail passwords will not work — you must use an App Password.

---

## Telegram Notifications

1. Open Telegram and message [@BotFather](https://t.me/botfather)
2. Send `/newbot` and follow instructions — copy the **bot token**
3. Start a chat with your new bot
4. Get your chat ID:
```
https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates
```
Look for `"chat":{"id":XXXXXXX}` in the response.

5. In the dashboard: **Alerts → Notifications tab**
   - Bot Token: paste your token
   - Chat ID: paste your chat ID
6. Click **Test** to verify

---

## Alert States

| State | Description |
|---|---|
| `ok` | Metric is within normal range |
| `alerting` | Threshold exceeded, notification sent |
| `resolved` | Metric returned to normal range |

Active alerts show a badge counter in the sidebar and top bar.

---

## Suggested Alert Rules

| Name | Metric | Condition | Threshold | Duration |
|---|---|---|---|---|
| High CPU | cpu_percent | > | 90 | 30s |
| High GPU | gpu_percent | > | 85 | 30s |
| High Memory | memory_percent | > | 85 | 60s |
| High Temperature | temperature_max | > | 80 | 10s |
| Low Battery | battery_voltage | < | 11.5 | 5s |
| Critical Battery | battery_voltage | < | 10.5 | 5s |
| Disk Almost Full | disk_percent | > | 85 | 60s |
