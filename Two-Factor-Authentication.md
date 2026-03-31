# Two-Factor Authentication

TOTP-based 2FA adds a second layer of security to your dashboard login.

---

## Overview

Jetson Dashboard uses TOTP (Time-based One-Time Password), compatible with:
- Google Authenticator
- Authy
- Any standard TOTP app

When 2FA is enabled, login requires two steps: password + 6-digit code from your authenticator app.

---

## Requirements

`AUTH_ENABLED=true` must be set in `.env` before enabling 2FA.

```bash
grep AUTH_ENABLED /opt/jetson-dashboard/.env
# Should show: AUTH_ENABLED=true
```

If it shows `false`, edit the file and restart:
```bash
nano /opt/jetson-dashboard/.env
# Change to: AUTH_ENABLED=true
cd /opt/jetson-dashboard && docker compose restart backend
```

---

## Enabling 2FA

1. Log in to the dashboard
2. Go to **Settings → Two-Factor Authentication**
3. Click **Enable 2FA**
4. A QR code is displayed
5. Open your authenticator app and scan the QR code
6. Enter the 6-digit code shown in your app to confirm
7. 2FA is now active

The TOTP secret is stored in `data/settings.json` and is included in Backup/Restore.

---

## Logging In with 2FA

1. Go to `https://<JETSON_IP>:8443`
2. Enter your username and password → click Login
3. Open your authenticator app
4. Enter the current 6-digit code
5. Access granted — token valid for 24 hours

---

## Disabling 2FA

1. Log in (you will need your authenticator app)
2. Go to **Settings → Two-Factor Authentication**
3. Click **Disable 2FA**
4. Enter a valid 6-digit code to confirm
5. 2FA is disabled

---

## Locked Out (Lost Authenticator App)

If you lose access to your authenticator app, disable 2FA directly from the Jetson:

```bash
python3 -c "
import json
path = '/opt/jetson-dashboard/data/settings.json'
with open(path) as f:
    s = json.load(f)
s['totp_enabled'] = False
s['totp_secret'] = None
with open(path, 'w') as f:
    json.dump(s, f, indent=2)
print('2FA disabled successfully')
"
cd /opt/jetson-dashboard && docker compose restart backend
```

After running this, log in with username + password only — no 2FA code required.

---

## Backup Your 2FA Secret

The TOTP secret is included in the dashboard backup ZIP. Always create a backup after enabling 2FA:

**Dashboard → Backup → Download Backup ZIP**

Store the backup file securely. If you restore from backup, your 2FA configuration is restored along with everything else.

---

## Changing the Authenticator App

To move to a new app (e.g. switching phone):

1. Disable 2FA (requires current working code)
2. Re-enable 2FA — a new QR code is generated
3. Scan with the new app

Or restore from a backup that includes the TOTP secret.

---

## Technical Details

- Algorithm: TOTP (RFC 6238)
- Hash: SHA-1
- Digits: 6
- Period: 30 seconds
- Secret: base32 encoded, stored in `data/settings.json`
- Compatible with any RFC 6238 compliant TOTP app
