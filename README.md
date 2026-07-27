# nirvaas


# Nirvaas Surfaces — Cranberry login details

Share this with your team. **Change passwords and PINs before wider use.**

---

## App URL

**http://65.2.191.246/**

---

## How to log in

| Who | How |
|-----|-----|
| **Office** (Admin, PM, Accounts) | Username + **Password** (default login screen) |
| **Shop floor** (Cutting, EB, CNC, Pack) | Click **“Use floor PIN instead”** → Username + **PIN** |

---

## Nirvaas Surfaces (your company)

Empty org — create projects with **+ New project**.

| Name | Username | Password | Floor PIN | Role |
|------|----------|----------|-----------|------|
| Admin | `admin` | `Nirvaas@2026` | `1234` | Admin |

---

## GV Modular Interiors (demo — sample project for testing)

Demo project: **GV-2026-014** (Mr Achyut Villa, 39 panels)

### Office

| Name | Username | Password | Floor PIN | Role |
|------|----------|----------|-----------|------|
| Arjun Nair | `arjun` | `changeme` | `1234` | Admin |
| Kavya Reddy | `kavya` | `changeme` | `2345` | Project Manager |
| Priya Shah | `priya` | `changeme` | `7890` | Accounts |

### Shop floor (PIN login only — no password)

| Name | Username | Floor PIN | Role |
|------|----------|-----------|------|
| Suresh Patil | `suresh` | `3456` | Cutting Operator |
| Meena Iyer | `meena` | `4567` | EB Operator |
| Rahul Verma | `rahul` | `5678` | CNC Operator |
| Deepa Menon | `deepa` | `6789` | Packing & Dispatch |

---

## Quick copy for WhatsApp / email

```
Cranberry Pack & Track
http://65.2.191.246/

Nirvaas Surfaces (your company):
  admin / Nirvaas@2026

Demo (test with sample project GV-2026-014):
  Office:  arjun / changeme  |  kavya / changeme  |  priya / changeme
  Floor:   suresh PIN 3456  |  meena PIN 4567  |  rahul PIN 5678  |  deepa PIN 6789
```

---

## Notes

- Demo users (`arjun`, `kavya`, etc.) share **one company** and see the **same projects**.
- `admin` is under **Nirvaas Surfaces** only — does not see the demo project.
- Add real users under **Team** when logged in as `admin`.
- Server: AWS Lightsail Mumbai (~$7/month). Deploy docs: `deploy/LIGHTSAIL.md`.
