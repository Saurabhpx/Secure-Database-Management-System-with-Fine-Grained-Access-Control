# Secure DB Demo (Column-Level Encryption + RBAC)

A minimal working prototype for your capstone demo.

## What this shows
- AES-GCM **column-level encryption** for Aadhaar & Salary
- **RBAC**: Admin (full), HR (salary only), Employee (masked)
- SQLite by default (switchable to MySQL/Postgres via `DB_URL`)

## Quick start
```bash
# 1) Setup
python -m venv .venv && . .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env

# 2) Edit .env
# - Set FLASK_SECRET to random hex (length >= 32)
# - Set ENC_KEY_HEX to a 64-hex AES key (32 bytes)

# Generate a key:
python -c "import os,binascii;print(binascii.hexlify(os.urandom(32)).decode())"

# 3) Initialize DB and seed sample data (creates users + employees)
python scripts/seed.py

# 4) Run app
FLASK_APP=app/app.py flask run -p 5000 --debug
# then open http://127.0.0.1:5000

# Logins
# - admin / admin123   (role: ADMIN)
# - hr    / hr123      (role: HR)
# - emp   / emp123     (role: EMP)
```

## Demo flow (show this in viva)
1. Login as **Admin** → see Aadhaar + Salary decrypted for all.
2. Login as **HR** → Salary decrypted; Aadhaar masked.
3. Login as **EMP** → Only their own record, all sensitive fields masked.
4. Open `securedb.sqlite3` with a DB viewer → observe ciphertext in `salary_enc` and `aadhaar_enc`.

## Switch to MySQL/Postgres (optional)
Set `DB_URL` in `.env`, e.g.
- MySQL: `mysql+pymysql://user:pass@localhost:3306/securedb`
- Postgres: `postgresql+psycopg2://user:pass@localhost:5432/securedb`
(You'll need the appropriate DB driver installed.)

## Notes
- Keys are in `.env` for *demo only*. In production, use a KMS/HSM.
- AES-GCM with nonce|ciphertext|tag is stored as base64 in TEXT columns.