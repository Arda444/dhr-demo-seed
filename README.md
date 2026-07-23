# dhr-demo-seed

Cursor Agent Skill: DHR demo ortamlarini Playwright + authenticated API (CSRF) ile doldurur.

## Install

Copy into your Cursor skills folder:

```text
~/.cursor/skills/dhr-demo-seed/
```

Or clone:

```bash
git clone https://github.com/Arda444/dhr-demo-seed.git ~/.cursor/skills/dhr-demo-seed
```

## Contents

| File | Purpose |
|------|---------|
| `SKILL.md` | Auth pattern, checklist, hard rules, triggers |
| `playbooks.md` | Module-by-module seed steps |
| `reference.md` | Endpoints, enums, known demo IDs |

## Use

In Cursor Agent chat, ask e.g.:

- performans yonetimi sekmelerini doldur
- yetkinlik matrisi puanla ve kaydet
- tum kullanicilardan 5er dokuman talep et / yolla
- demo seed / dhrdemo doldur

Credentials: pass via chat or `DHR_URL` / `DHR_EMAIL` / `DHR_PASSWORD` — never commit secrets.
