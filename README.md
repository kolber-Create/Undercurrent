# Underflow

A family health log for iPhone. It's a web app installed to the Home Screen. It works offline, keeps data on the phone, and uses no AI while it runs.

## Files

- `index.html` is the whole app: layout, styles and code.
- `manifest.webmanifest` and the `icons/` folder supply the app name and the Home Screen icon.
- `sw.js` makes the app work offline. Raise its `CACHE` name on every release, matching `APP_VERSION`.
- `CHANGELOG.md` records what changed in each version.

## Where data lives

- **Entries** are saved in the phone's browser storage (IndexedDB database `underflow`, store `kv`, key `underflow-v1`). A text-only copy is also kept in localStorage.
- **Photos** are in IndexedDB store `ph`. Entries refer to photos by id.
- **Earlier copies** are in IndexedDB store `snap`. One is saved automatically before each update, and the last 5 are kept.
- Updating `index.html` never touches any of these. Data only changes when the new code runs a migration.

## Rules for every update

1. Bump `APP_VERSION` in `index.html` (for example 1.0.0 → 1.1.0) and add an entry to `CHANGELOG.md`.
2. Never rename or remove a saved field, and never reuse a list id. Add new fields with safe defaults in `defaults()` and `merge()`.
3. If the shape of saved data changes, bump `DATA_VERSION` and add a step to `MIGRATIONS`. For example, `2: o => {...}` upgrades version 2 data to 3.
4. Test before release:
   - with the sample data
   - with a backup file from a real phone
   - with a backup from the previous version
5. Release by replacing `index.html` on the site. Phones pick up the new version the next time Underflow opens.

## Safety nets

- An automatic copy of the data is saved before every update (Settings → Earlier copies → Restore).
- Data saved by a newer version opens read-only in an older version, so a rollback can't overwrite it.
- Backup files include photos (Settings → Backup → Save backup file).
