# Decisions

The user's decisions on `eos-sig-checker` that hold for good and cannot be
seen in the code, sorted by topic. No session dates: an entry says what holds
and why. When a decision changes, its entry is replaced; superseded entries
are deleted. Not read at session start - look things up with `grep` or by
section.

## What is read

- Only Cosmic Signatures. Cosmic Anomalies are out entirely (no switch, no
  Kind column); a line with a valid ID but no Cosmic Signature is skipped:
  not stored, not listed, only counted under the result.
- Any client language is read and put into English; the backend and the
  list stay English, the page shows the reader's Alliance Auth language.

## Client texts

- The EVE client's texts come from the
  [EVE localisation archive](https://github.com/Kelly-Hsueh/EVE-localisation-json-archive),
  not shipped in the package (about 340 MB for four languages, ru over
  GitHub's 100 MB file limit): fetched by the server, daily task plus an
  **Update now** button, the settings page checks the archive on open. The
  user cleared the licence.
- Every language the archive has; nothing guessed or translated by hand.
- Ambiguity is resolved per direction at lookup time, never at import: the
  scanner's columns decide (singular/plural in ja, ko, zh); a name with two
  meanings stays blank and goes on the Errors tab. Untranslated texts are
  kept as English = English (a Russian client shows "Unsecured Frontier
  Server Bank" in English); the page prefers a real translation.

## Merging into the list

- The solar system is known only with tracking: the key is (signature ID,
  system), `NO_SYSTEM` = 0 for untracked pastes (MySQL lets NULLs past a
  unique constraint). A tracked paste adopts the ID's row without system.
- An untracked paste resolves like a weak scan: from the newest live row of
  the same ID and type in any system, and leaves that row's system alone;
  another site under that ID gets a row without system. With tracking only
  the same system counts.
- A newer paste with another group, type or name for the same ID wins and
  restarts `first_seen`. Blank columns of a weaker scan never overwrite.
  The scan strength stored and shown is the best seen.
- Distance is the last pasted, stored and in Copy, never shown; only its
  check is loose.
- Rows count for the days set on the settings page (1-30).
- A pasted line without scan data (no tracking) keeps refreshing the row
  and makes the paster the last checker, although that lets any member look
  up an ID without being there - accepted, no code change.

## Limits and abuse

- No cap on how many rows a member may add per day: the statistics line is
  the indicator instead, visible to everybody who can open a page, below the
  content.
- The Signatures tab stays unlimited (no server-side paging).
- Paste limit 200 lines, a setting.
- The paste checks on its own (`autocheck.js`); at most one check per user
  and second - the browser waits, the server refuses with 429.

## Tracking

- Off by default, per browser tab (`?character=` in the URL; sessionStorage
  restores it when the menu link drops the parameter, a new tab starts off).
  The last tracked character is remembered per browser. The app has no SSO
  button of its own.
- Without a paste the page shows the system's live rows; after a paste the
  pasted lines plus the system's other live rows ("not in this paste"), Copy
  includes both. Poll every 10 s, Refresh at most every 5 s; a new system
  reloads the page as a GET.
- Tracking problems are shown, never swallowed: a message box below the bar
  that clears on the next good read, while the last position stays.
- Failed location reads wait longer each time, in 5 steps up to a limit that
  is a setting (default 60 s).

## Paste page

- Column heads follow the in-game window (Group, Name, Signal); signal
  colours like the game.
- The box empties after every processed check, invalid lines included (they
  stay in the result). Copy takes only what is shown, in the reader's
  language.
- WH card on the paste page only, not on the Signatures tab. A wormhole
  counts while its `last_checked` (not `first_seen`) is within **Show
  wormholes (hours)**: a setting on the settings page, not per member, whole
  hours 1 to 48 (a wormhole lives at most 48 hours), default 3. The title
  names the span (`WH (3 h)`), each row shows the `H:i` of its last check.
  Columns System, ID, time, Gone; rows without a system stay with a blank
  system. "WH" stays untranslated; icon `fa-hurricane` (Font Awesome has no
  wormhole).
- Gone votes: the column and word **Gone**, English like all texts. The
  count shows only votes since the wormhole's last check (a new scan proves
  it was still there); old rows are kept and the same user may vote again
  after a new check. Votes go only with their signature: no retention
  setting of their own, no threshold that hides a wormhole - the count is
  only shown. No way to take a vote back.
- Systems card below the WH card (2:1): names only, the hours of its own
  setting in the title.

## Other pages

- Navbar tabs Sig Checker | Signatures | Settings, each only with its
  permission.
- Signature list: one filter field per column, expired rows greyed out
  rather than hidden, no Distance column.
- Errors tab: refused signature lines and untranslatable words of another
  client, reason in English, kept by a setting (default 7 days), plus
  Delete all.
- The settings live only on the settings page: no fallback to `local.py`.

## Permissions

- Two permissions, `basic_access` and `manage_settings`; no separate view
  permission for the list.
- `basic_access` goes to member states only, not to blues or guests. The
  main of the last checker stays visible to everybody with `basic_access`.
- A logged-in user without the permission gets 403, not the login redirect -
  in every eos app alike.

## Accepted as they are

Asked and settled; not to be raised as open points again:

- `sync.statistics` scans the whole table on every page view, uncached: the
  list expires on its own, and 100,000 rows would take about 14,000 new
  signatures a day at 7 days. The `shortcut:` comment in the code stays as
  the reminder.

## Versions and repo

- The jump to 0.1.0 (instead of +0.0.1) was the user's wish; patch levels
  count from there.
- No audit report in the repo: `docs/AUDIT.md` was removed (0.1.1); its
  findings are in the CHANGELOG under 0.0.5.
