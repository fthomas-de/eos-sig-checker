# Handover

Where the work on `eos-sig-checker` stands, for the next session. Describes a
moment; where it contradicts the code, the code is right. At most 300 lines:
`/push` rewrites it and never appends.

Elsewhere: lasting rules and traps in `CLAUDE.md`, the history in
`CHANGELOG.md`, the user's lasting decisions in `docs/DECISIONS.md` - read
that one only when a task touches it (`grep -n <topic> docs/DECISIONS.md` or
one section), not at session start.

## State

- Version: `0.1.3`, 2026-11-27 (403 Forbidden instead of the login redirect
  for a logged-in user without the permission, in every view).
- Not deployed yet: 0.1.2 (README and docs only) and 0.1.3 - no migration, no
  `collectstatic`; restart the web workers so the new views load. Production
  runs 0.1.1 (the user, 2026-11-26).
- What the app does today: members paste the cosmic signatures from their
  probe scanner, in any client language, and see each one's group and name
  from a shared list that the paste updates (one row per signature ID and
  solar system; the system only with ESI location tracking). Beside it a WH card
  (recent wormholes with Gone votes) and a Systems card; the settings page
  holds the ages, the Errors tab and the update of the EVE client texts.

## Open

- Nothing open.

## Dev instance

- Installed editable (`--no-deps`), `'eos_sig_checker',` in
  `INSTALLED_APPS`, cleanup task in `CELERYBEAT_SCHEDULE` (11:15 daily); the
  `update_client_texts` entry is **not** in its `local.py`. Migrations
  0001-0011 applied. A Celery worker runs (`-P solo`).
- Tests: 181 without the `translations` tag, all pass.
- Client texts in `aa_dev`: build 3720952, every language; about 110,000
  to 122,000 pairs each, `it` only 3,169. A full fetch takes about 2.5 min
  and peaks at about 700 MB.
- The dev server (`runserver`, autoreload) may already run on
  `http://127.0.0.1:8000`, started outside the session: the preview config
  `aa-dev` in `C:\Users\flt\Claude\.claude\launch.json` then exits with
  "port already in use". Attach with `preview_start`
  `{url: "http://127.0.0.1:8000/eos_sig_checker/"}` (underscores in the
  URL). The user signs in in the browser pane themselves.
- Browser checks log in as account `E_o` (superuser). The page language
  follows the `django_language` cookie; set it in the browser for a check
  and back to `en` - Alliance Auth writes the profile only through
  `/i18n/setlang/`.
- Browser test rows of this app, still in `aa_dev` on 2026-11-26 (the
  cleanup has not removed them yet): `ZZT-901` to `ZZT-943`, `ZZV-101` (one Gone vote of
  `E_o`) and `ZZV-102`, `REB-508`, `LKF-627`, `HTJ-764`, `VGX-244`; two
  Errors entries (`ZZT-933`, `ZZT-941`). They expire on their own.
