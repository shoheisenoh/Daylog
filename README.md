# DAYLOG v182 — Final Stable Release

## Release scope
This is the final stabilized package of the current DAYLOG feature set. It retains the v181 large-record maintenance editor and the existing daily routines, cycle tasks, analysis, custom date/time controls, automatic stop, and session correction features.

## Maintenance editor for many records
- Hidden entry: browser Find-in-Page search index, plus the PWA long-press code-entry route.
- Exact match reveals the maintenance entry button; it is not a security/authentication feature.
- Completed-session list supports keyword, label, period, and custom date-range filters.
- Sorting: newest, oldest, longest, shortest.
- Page sizes: 25 / 50 / 100 / 200; only the selected page is rendered into the list DOM.
- Search text, local timestamps, and elapsed duration are indexed once per in-memory data snapshot; sorted lists are cached per sort mode.
- Editor supports boundary date/time and label/sub-label changes, validation against future times and overlaps, and undo.
- Browsing/filtering/pagination do not modify stored session data.

## Final verification
- 5,000-session Chromium test: 23/23 passed.
- 20,000-session Chromium stress test: 23/23 passed.
- 100,000-session synthetic memory-backed test: loaded at the schema cap; maintenance screen opened, 50 rows rendered, 2,000 pages reported, and record-ID lookup passed with no page errors. Test harness load time was about 20.6 seconds and editor open time about 1.9 seconds.
- Maintenance-editor desktop regression: 28/28 passed.
- Maintenance-editor mobile regression: 28/28 passed.
- JavaScript, CSS, HTML ID/ARIA, PWA shell references, ZIP CRC, and standalone/PWA index parity checks passed.

## Important storage limitation
- The normalized session-count cap is 100,000; it is a data validation ceiling, not a guarantee that a browser can persist that many records.
- The 100,000-session stress test used the test harness's in-memory storage fallback. It does not certify persistent localStorage quota at that size.
- Actual persistent capacity depends on browser, device, origin, and available storage. Large JSON serialization is synchronous and may take longer or fail when storage quota is exhausted. Save operations must succeed before edits are committed; on failure the previous stored snapshot is retained.
- For exceptionally large long-term datasets, an IndexedDB-backed storage migration would be the next architectural step. It is intentionally not introduced in this final UI stabilization release to avoid changing the existing storage key and migration behavior.

## Upgrade / backup
1. Before updating, export a DAYLOG JSON backup and keep it outside the app folder.
2. Standalone: use `DAYLOG-v182.html`.
3. PWA: upload the complete `DAYLOG` folder from this package to the same HTTPS origin and public path currently used. Include `index.html`, manifest, icons, and `service-worker.js`.
4. Keep the existing origin and storage location. The storage key is unchanged, so the new release reads the existing data in place.
5. Reopen the PWA online once so the v182 Service Worker can install and activate. Its activation removes the known v181 DAYLOG cache and keeps the app shell current.

## Compatibility
- Application version: 182.
- Data schema: v6 (unchanged).
- localStorage key: `daylog.data.v3` (unchanged).
- JSON backup format: unchanged.
- PWA cache: `daylog-final-stable-maintenance-editor-v182`.

## Not physically verified
- iPhone/iPad Safari and an installed PWA on a physical device.
- Persistent browser quota at 100,000 sessions.
- Screen-reader user testing.
