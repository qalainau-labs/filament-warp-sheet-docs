# Changelog

All notable changes to `qalainau/filament-warp-sheet` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.15.5] - 2026-12-26

Run `php artisan filament:assets` after this update.

### Security

- Row actions no longer open a link that is not http, https, mailto, tel or an address of your app.
- Text that a spreadsheet would run as a formula is now copied from the sheet as text, with a `'` in front. Numbers, amounts and units are copied as before, and when you copy a single cell only text that starts with `=` or `@` is changed, and pasting back into Warp gives the original text.
- The change history (`auditLog()`) now shows a value exactly as it was written, and turns back into readable text only the values of columns whose attribute your model casts as `encrypted`. This also holds for a column that you cast as `encrypted` later.

## [1.15.4] - 2026-12-26

### Changed

- README: added direct links to the 100,000 products and stock count demos, product page and comparison guide, added a "When to choose Warp Sheet" section, and updated "Tested on" to reflect the current release test matrix and link to `warpui.com/how-we-test`.

## [1.15.3] - 2026-12-25

### Security

- The change history (`auditLog()`) no longer keeps in plain text what is typed into attributes cast to `hashed` or `encrypted`. A `hashed` column shows only that it changed (`••••••`), also for history written before; an `encrypted` column's history is stored encrypted. **History written by 1.15.2 and earlier still holds the plain text in the `warp_sheet_changes` table: remove it with the snippet in the README, "History".**
- An `orWhere()` or raw condition in the `query()` of a sheet no longer lets search, filters or a record key reach rows outside the query.

### Fixed

- With `autosave()`, a row in conflict with someone else's change is no longer saved over their value by the next automatic save. It is kept on screen until you press Save or undo it.

## [1.15.2] - 2026-12-22

### Fixed

- Cell notes are now removed only for rows the save really deleted, and `afterSave()` receives only those keys in `$deleted`. A row that had left the sheet's query keeps its record and its notes. The notes of a row someone else deleted first are removed only when no row with that key exists anywhere (soft deleted rows keep theirs) and the person may delete records.

## [1.15.1] - 2026-12-11

### Fixed

- Right-clicking a cell in a sheet with nothing to show in the menu (no row actions, record modal, adding, or deleting) left an empty white strip on the sheet that Escape and clicking elsewhere could not close. The menu now stays hidden when it has no items.
- Pages written right to left (`dir="rtl"`) no longer get a 10,000px horizontal scrollbar. The hidden element used to measure tabular digits sat off screen to the left, which counts as scrollable width in RTL.

## [1.15.0] - 2026-12-07

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Fixed

- German, French, Spanish, Italian and Brazilian Portuguese: messages with a number no longer read wrongly when the number is 1 (for example “1 Personen” instead of one person). The number now comes after the word, as in “Personen: 1”.
- The message after importing a file read “Read 1 rows” (and “1 Zeilen gelesen”, “1 lignes lues” in German and French) when the file had one row. It now says “Read 1 row”, and in Japanese and Chinese the sentences of the message are no longer separated by a space.
- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.14.1] - 2026-12-05

### Removed

- The `?` keyboard shortcuts list (`->warpShortcutHelp()`, added in 1.14.0) is gone. If you call `->warpShortcutHelp()` on a panel, delete that line.

## [1.14.0] - 2026-12-05

### Added

- Grouped writes expose a hidden `warp_change` Laravel Context with a source and shared operation UUID for other audit packages (owen-it, spatie), without adding a dependency or changing default output.
- Importing a CSV, TSV or Excel file with a title, export date or blank rows above the header now finds the header: of the first 20 rows with values, the row that matches the most sheet columns (by name, label or the import key) is the header, and the rows above it are skipped. The import message tells which row was read as the header. Before, the first row was always the header, so no column matched and every row became a new row.
- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

## [1.13.1] - 2026-12-04

### Fixed

- Columns that show a relationship with many records (`Text::make('products.sku')`) now list the values in the order of the related records' keys, unless the relationship defines its own `orderBy()`. On PostgreSQL the order could change after a related record was updated ("B, A" instead of "A, B").

### Changed

- The pressed "Reorder rows" button now uses the primary color (outline and light fill) instead of Filament's gray pressed fill, which looked the same as a disabled button.

- The Save button keeps its width: the number of unsaved changes is shown as a badge on the button instead of growing the label to "Save 3 changes" (screen readers still hear "Save 3 changes"). With many toolbar buttons, the longer label pushed Save onto a new line and moved the sheet down.

- The row order entry in the review panel reads "Row order: 3 rows change position" instead of "Row order (3 rows)": one move counts as one change, and the number is the rows whose position changes (the moved row and the rows it pushes aside).

## [1.13.0] - 2026-12-03

### Added

- `Sheet::reorderable()` adds drag and keyboard row ordering, undoable unsaved changes, transactional scoped saves and automatic order values for new rows.

- `Sheet::duplicatable(except: [...])` copies up to 100 selected rows into unsaved new rows using the toolbar or right-click menu, with server authorization and excluded columns.

- `Select::dependsOn()` filters choices by another column in the same row, with server validation, parent-aware label conversion and automatic child clearing.

- When Warp Audit is installed, saving the sheet or a bulk edit is recorded as one named operation (`warp-sheet.save`) instead of many separate changes.

## [1.12.1] - 2026-12-02

### Fixed

- Saving now writes through the query builder (`update()`) instead of raw SQL statements, on every database. Apps that watch writes by overriding the query builder that the database connection returns (for example an audit log of who changed what) now see the sheet's saves. Rows that change the same columns are still written in one `UPDATE` statement on MySQL, MariaDB and PostgreSQL.

## [1.12.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages (early Alpine components). Without a nonce the HTML is unchanged.

## [1.11.9] - 2026-11-30

### Fixed

- **`whenIdle()` now waits for autosave and for a search you just typed**: with `autosave()`, `whenIdle()` resolved during the pause before the save (1.5 seconds by default), so a browser test that checked the database after `whenIdle()` read the old value. The toolbar search, the find bar and the column filter's option search also resolved before they had run. `whenIdle()` now waits for a pending autosave (not while you are still typing in a cell or filling a new row, which autosave also waits for) and for the debounce of a field you just typed into.
- With Filament 5.12, clicking inside the filters dropdown showed the JavaScript error "rememberActionFocus is not defined" in the browser console (Filament renamed that function). It works with every supported Filament version again.

## [1.11.8] - 2026-11-30

### Fixed

- With Filament 5.12.1, when someone else deleted a row while you had its "Open record" window open, saving closed the window without telling you anything. It now says "This record no longer exists. Someone else may have deleted it." again, closes the window and reloads the rows.
- With Filament 5.12.1, "Open record" did nothing when the sheet sits on a page of a resource that has an edit or view page (Filament gave the window the edit or view page's URL and no longer opens a window for it). The record always opens in its window now.

## [1.11.7] - 2026-11-28

### Fixed

- When the server's reply to deleting a saved view went missing, the list of views was reloaded without a word, although the view may already have been deleted. The sheet now says "We could not confirm that the view was deleted. The list of views has been reloaded, so check it before trying again." (new text key `views.delete_unknown`, 10 languages).

## [1.11.6] - 2026-11-28

### Fixed

- On a busy server, the sheet could stop working when an answer from the server went missing: searching or filtering the rows, finding in the sheet (Ctrl+F), choosing a value from a cell's list, searching a column filter's options, or opening the saved views. The row count stayed on "Loading…" and the finder or the option list kept spinning. The sheet now asks once more for anything it only reads and, if there is still no answer, keeps what it showed before.
- When saving got no answer, the sheet said "Saving failed… try again", although the changes may already have been saved. It now says it could not confirm the save and asks you to reload the page to check before saving again. Changes are never sent twice on their own.

## [1.11.5] - 2026-11-27

### Fixed

- Saving a row's form ("Open record") after someone else had deleted that row did nothing and left the dialog open. The dialog now closes with "This record no longer exists. Someone else may have deleted it." and the rows are loaded again.

## [1.11.4] - 2026-11-27

### Fixed

- A sheet on a page of one record (a sheet page with `{record}` and `InteractsWithRecord`) could save the row form into the page's own record when the row had just been deleted, was not in the sheet, or no row was given. Opening such a row is now refused.

## [1.11.3] - 2026-11-26

### Fixed

- **Server-searched `Select` options with the same name keep a fixed order**: options are now ordered by name, then ID, before the 50-result limit, so on PostgreSQL options with the same name no longer swap places between searches or drop in and out at the limit.

## [1.11.2] - 2026-11-24

### Fixed

- Pasting or typing into a boolean column now also reads yes / no in the 10 supported languages (`Ja` / `Nein`, `oui` / `non`, `sí` / `no`, `sim` / `não`, `はい` / `いいえ`, `예` / `아니요`, `是` / `否`) and the TRUE / FALSE that German, French, Spanish, Italian and Portuguese Excel copy (`WAHR` / `FALSCH`, `VRAI` / `FAUX` …). Values that were read before are read the same way.

## [1.11.1] - 2026-11-20

### Fixed

- After you pick a view, sort, search, filter or group, the sheet now dims and the row count reads "Loading…" while the rows are reloaded, instead of leaving the old rows on screen (shown only if the reload takes longer than 250 ms).
- The toolbar menus (Views, Columns, Export, bulk actions) now always open downward and scroll inside when they do not fit, instead of flipping upward over the page heading.

## [1.11.0] - 2026-11-20

### Added

- The "Views" button shows the view you are on ("View: Not shipped"), the views menu marks it with a check, and a dot and a "Modified" badge appear once you change its columns, sort, search, column filters or grouping (they go away when you change them back). The view the sheet opened with and a view you just saved count too.

### Fixed

- The "To" date of a date or date-time column filter no longer runs past the right edge of the filter panel; the two dates are now stacked.

## [1.10.0] - 2026-11-20

### Added

- Code-defined `presetViews()` with labels, column filters, sorting, hidden columns, search, grouping and an optional default. Presets work without saved views or authentication and can be saved as personal views.
- Empty-cell filters for text, textarea, link, number, date, datetime and time columns, alongside existing select, multi-select and boolean filters. Computed columns keep range filters only.

### Changed

- Empty-cell filters on relationship select and boolean attributes now also include rows without a related record, matching the empty cells shown in the sheet.
- Korean: the "Views" button reads "보기" (it read "saved views", which no longer fits now that preset views are listed too).

## [1.9.2] - 2026-11-20

### Fixed

- **Console error `Cannot read properties of undefined (reading 'warpSheetRanges')` when moving between pages very quickly**: 1.9.1 stopped a removed sheet from loading rows, but a request for the sheet's row order (sorting, search) or data-bar ranges that was already on its way could still continue after you left the page and fill the browser console with the same kind of error. A removed sheet now sends nothing at all. No visible change.

## [1.9.1] - 2026-11-20

### Fixed

- **Console error `warpSheet is not defined`**: on pages where Livewire re-renders the component inside another Alpine component, the browser console could show `warpSheet is not defined` before the component's script had arrived. Empty components are now registered up front, and the real ones replace them as soon as they load. No visible change.
- **Copying cells**: a cell whose text contains a lone carriage return (`\r`, e.g. text that came from an old Mac file) is now quoted when copied, so pasting it into Excel or Google Sheets no longer splits it into extra rows.
- **Console error `Cannot read properties of undefined (reading 'warpSheetRows')` when moving between pages quickly**: when you left a sheet page through `wire:navigate` (SPA mode) while it was still drawing or loading rows, the destroyed sheet kept trying to load rows and the browser console filled with this error. A sheet that is removed from the page now stops drawing and loading at once. No visible change.

## [1.9.0] - 2026-11-15

### Added

- Read-only sheet pages: override `canWrite()` in your sheet page to let a role open the page without changing anything. The whole sheet becomes read only (no cell edits, adding or deleting rows, bulk edit, import or cell notes), and saving is refused even if called directly. See "Restricting pages per role" in the README.

## [1.8.0] - 2026-11-15

### Added

- Grouped headers: put columns in `ColumnGroup::make('Q1', [...])` to show a second header row above them. See "Grouped headers" in the README.
- Wrapped text and row height: `Textarea` columns and columns with `->wrap()` wrap over as many lines as the row height allows. Users choose 1, 2 or 3 lines under "Row height" in the "Columns" menu, kept with their layout and saved views; `rowHeight()` sets the starting height.
- Data bars and heatmaps on number columns: `->dataBars()` and `->heatmap()`, measured against every record matching the search and filters. Users can add or change them from the column's header menu under "Format".
- Cell notes: `notes()` lets users leave a note on a cell without changing its value (right-click, "Add note…"), saved with the other changes; `notes(showAuthors: true)` also shows who wrote it and when. Notes are kept in a new table, `warp_sheet_notes`: run `php artisan migrate` after updating.
- Autosave: `autosave()` saves a moment after the user stops changing cells, the same way as pressing Save.
- Tablets: tap a cell twice to edit it and press and hold for the right-click menu; the on-screen keyboard opens only when editing.

### Fixed

- A cell confirmed while a save was on its way was dropped without a word. It is now kept and saved with the next save.

## [1.7.0] - 2026-11-14

### Added

- Row actions and bulk actions: `recordActions()` puts your Filament actions in the right-click menu of a row, and `bulkActions()` puts them under an "Actions" button for the selected rows. Modals, forms, confirmations, URLs and downloads work as on a Filament table; the record is loaded again from the sheet's query, and `visible()` and `authorize()` are checked for it. `maxBulkActionRecords()` limits the rows of a bulk action (default 1,000). See "Row and bulk actions" in the README.

## [1.6.0] - 2026-11-14

### Added

- `visible()` and `hidden()` on columns, with a closure to decide per user: a hidden column's values are not sent to the browser, and saves, imports, bulk edits, exports, totals, history, search, sort, filters, grouping and saved views cannot use it. A computed column whose formula uses a hidden column is hidden too. See "Columns only some users may see" in the README.

### Fixed

- On PostgreSQL, searching a sheet whose `searchable()` names a number or date column no longer fails with a server error (`operator does not exist: integer ~~* text`).
- The bulk edit form no longer closes when you pick a column right after editing a cell or scrolling. While the sheet was still loading cell colors or rows in the background, a reply that arrived after the form had opened put the page back to its earlier state, so the next click closed the form. The same could close the record history and the "Save view" form.

## [1.5.4] - 2026-11-13

### Fixed

- A sheet in a relation manager (`SheetRelationManager`) can save large changes again. A save over about 600 KB, such as pasting thousands of rows, is sent in parts, and that failed with a server error (`canSaveWarpSheet does not exist`). Matching the rows of an imported file failed the same way.

## [1.5.3] - 2026-11-12

### Changed

- Now requires Filament 5.9 or later (was 5.0). Parts of the plugin did not work on older 5.x versions, which were never tested. The tests now also run on the lowest supported versions before each release.

## [1.5.2] - 2026-11-10

### Fixed

- Totals are no longer cut off (`Sum 23,024,…`). A column you have not resized grows to fit its totals. If you drag it narrower, pointing at the total shows it in full, and double-clicking the header edge fits the totals too.
- A sheet that fills the rest of the window (no `height()`) no longer shrinks to about six rows on a page with a long description or a tall toolbar. It stays at least 28rem tall, or 60% of a short window, and the page scrolls instead.

## [1.5.1] - 2026-11-07

### Documentation

- "Testing with tenancy" now calls `Filament::bootCurrentPanel()` in the example. A Livewire test does not go through the panel's middleware, so without it Filament adds no tenant scope to the resource's model and puts no team on new records; the example as it was listed every team's rows. The AI guidelines and the skill say the same.
- A new "Feature tests (PHP)" section lists the methods a feature test calls — `warpSheetKeys()`, `warpSheetRows()`, `warpSheetSave()` and `warpSheetOptions()` (the matching options of a select column, prefix matches first, at most 50) — with examples.
- The AI guidelines' first example notes that `Rule::unique()` needs the team on a panel with tenancy.

## [1.5.0] - 2026-11-06

### Added

- A JavaScript API for browser tests: `cellPoint()` finds a cell on the canvas (scrolling it into view), `cellValue()` reads what a cell holds including unsaved edits and its error, and `whenIdle()` waits until loading and saving are done. See "Browser tests (JavaScript)" in the README.

## [1.4.2] - 2026-11-06

### Fixed

- The docblock of `Column::color()` said colors come only from saved values and are not given to cells being
  edited. Since 1.3.0 a closure runs again on the unsaved values of a changed row, as the README says; the docblock now
  says so too.

## [1.4.1] - 2026-11-06

### Fixed

- Rules that name another column of the record (`gte:cost`, `after:starts_on`) refused good values, because only the
  changed cells were given to the validator, and changing only the other column (`cost`) never checked them. They now
  see the record's saved values together with the changed ones, and a rule that names a changed column is checked
  again (its message is shown on its own cell).

## [1.4.0] - 2026-11-06

### Added

- Instructions for AI coding assistants (Claude Code, Cursor, Codex) through [Laravel Boost](https://laravel.com/docs/boost):
  a guideline that Boost adds to `CLAUDE.md` and `AGENTS.md`, and the `warp-sheet-development` skill for building
  sheets and testing them. Select `qalainau/filament-warp-sheet` in `php artisan boost:install`, or add it to
  `"packages"` in `boost.json`. See [AI coding assistants (Laravel Boost)](README.md#ai-coding-assistants-laravel-boost).
- `php artisan warp:assign-tenant "App\Models\Team" 1`: for apps that add Filament's tenancy after saving views. Saved
  views without a tenant are hidden from every tenant; the command gives them (`warp_sheet_views`) to one tenant, together with
  the rows without a tenant of every other installed Warp plugin, in one transaction. `--dry-run` only counts them.
  See "Adding tenancy to an app that already has saved views" in the README.
- README: "Testing with tenancy". Another tenant's records and saved views are treated like ones that do not exist
  (no exception or 403), with a table of what each call returns and an example test of what a tenant sees.

## [1.3.1] - 2026-11-02

### Fixed

- A few translations read more naturally: Japanese, Korean, French and Brazilian Portuguese wording in the import, bulk
  edit, grouping and history messages.
- Numbers typed, pasted or imported into a `Number` column are read with the page language's separators: in German,
  French, Spanish, Italian and Brazilian Portuguese `12,50` is 12.5, `1.234,5` is 1234.5 and `1.250` is 1250 (before,
  every comma was dropped, so `12,50` became 1250 and `1.234,5` became 1.2345). When the other separator appears once
  and is not followed by exactly three digits it is a decimal point, so `12.5` in German and `12,50` in English are
  12.5. Number cells of Excel files keep their value in every language.

## [1.3.0] - 2026-10-31

### Added

- Columns from related records: name a column after a relationship and an attribute with a dot
  (`Columns\Text::make('product.sku')`, also nested like `product.category.name`). The column is read-only and never
  saved, its relationships are eager-loaded with the rows, and it is empty for rows without a related record. It can be
  sorted, searched, filtered, totalled, exported and used as the import key (`importable(key: 'product.sku')`).
- Cell colors decided by a `color()` closure now follow unsaved edits: the sheet asks the server for the colors of the
  edited rows on screen (nothing is saved), so a computed column is colored as soon as a value it uses is typed.

### Changed

- A total without any value shows `0` for `sum` and `count` and `—` for `avg`, `min` and `max`, instead of the bare
  label ("Sum").
- A fixed color (`->color('info')`) also stays on cells the user has changed.

## [1.2.0] - 2026-10-31

### Added

- German, French, Spanish, Italian, Brazilian Portuguese, Korean and Chinese (simplified and traditional) translations.
- Importing Excel's "Unicode Text" (UTF-16, tab-separated) files.

### Fixed

- When an imported file could not be read (too large, not a CSV or xlsx file, an old .xls file, and so on), the reason
  was always shown in English. It now follows the app's language.
- Images, PDFs and other files that are not tables were read as rows of garbage; they are now refused. An old Excel
  97–2003 file (.xls) gets a message to save it as .xlsx or CSV.
- Rows with only spaces (left over in a spreadsheet) are skipped like empty rows.

## [1.1.1] - 2026-10-25

### Fixed

- After publishing the migrations (`php artisan vendor:publish --tag=filament-warp-sheet-migrations`, as the README
  says for editing them), `php artisan migrate` stopped with "table already exists": Warp Sheet ran its own copy as
  well. A published migration now replaces the bundled one; migrations you have not published still run as before.

## [1.1.0] - 2026-10-25

### Upgrading

- Run `php artisan migrate` after updating. The new `update_warp_sheet_keys_to_strings` migration turns
  `warp_sheet_views.owner_id`, `warp_sheet_views.tenant_id` and `warp_sheet_changes.user_id` into text columns and keeps
  the saved views and the history.

### Added

- A "Multi-tenancy" section in the README: the panel setup, what is kept per team, the columns it needs, how to turn the
  scoping off or use another relationship name, and what to watch.

### Fixed

- On a panel with tenancy, the column of the tenant's ownership relationship (`team_id`, a `morphTo`'s type and id, or a
  `MultiSelect` of a `belongsToMany` ownership) is read-only. Users could change it and move a record to another team.
- On a panel with tenancy, a sheet that shows the tenant key column can add rows again. New rows were refused because the
  column was required, although Filament fills it in when the record is created.
- Saved views and the history work for teams and users with UUID or ULID keys. `warp_sheet_views.owner_id`,
  `warp_sheet_views.tenant_id` and `warp_sheet_changes.user_id` were integer columns, so saving a view, or a save of a
  sheet with `auditLog()`, failed on MySQL, MariaDB and PostgreSQL. Run `php artisan migrate` after updating: the new
  migration `update_warp_sheet_keys_to_strings` turns them into text columns and keeps the saved views and the history.

## [1.0.6] - 2026-10-20

### Fixed

- A model event that cancels a save (`saving`, `updating`, `creating` or `deleting` returning `false`) no longer shows as
  saved. Nothing is saved and the record is marked with an error. A cancelled new row used to come back without a key.
- Saved rows show the values the database has, including columns an observer, a trigger or a generated column wrote.
- Bulk edit sets date times and times as typed. With a Filament timezone other than the app's, they were shifted by the
  difference between the two timezones.
- Grouping by a date column whose database column also stores times adds up the subtotals of the whole day. They
  used to show only one of its times.
- Grouping on a case-insensitive collation (MySQL's default) puts "Apple" and "apple" in one group. They used to
  alternate in many small groups, most of them without subtotals.
- A date time column's filter uses the days of the column's timezone (`->timezone()`), not the app's.
- The totals are worked out again after a save also when their columns are hidden, so showing the column again no
  longer shows the totals from before the save. A late answer no longer replaces the totals of a newer search.
- Grouping by another column opens every group. Groups with the same value in the new column used to stay collapsed.
- Fill down, fill right, the fill handle and copying write to and copy the rows that were selected, even when the sheet
  is sorted or filtered while their rows are still loading.
- "Review" fills in the rows and old values that were still loading when it was opened.
- Unsaved changes keep the version they were edited on when the sheet reloads its rows after a bulk edit or the record
  form, so someone else's change in between is still a conflict instead of being overwritten.
- A record changed in the same second as the sheet listed the records counts as a conflict for rows written without
  being loaded. `updated_at` is kept in whole seconds, so such a change used to be missed.
- A changed record that someone else deleted is taken out of the sheet with its changes, with a message. It used to
  stay as a conflict that every save reported again.
- Find (Ctrl/Cmd+F) looks for its matches again after sorting, filtering or saving, and no longer shows "…" after its
  text is cleared quickly.
- A sheet widget that reads the dashboard's page filters (`InteractsWithPageFilters`) lists its records again when they
  change.
- After a save, bulk edit or the record form, the other sheets on the page that show the same model reload their rows.

## [1.0.5] - 2026-10-20

### Changed

- Support moves to https://warpui.com/support?plugin=sheet: questions before and after buying, bug reports (also
  private ones) and an email when the fix is released. The README, the license agreement and the `support` links in
  `composer.json` point there, and `composer.json` links the public docs instead of the private repository.

## [1.0.4] - 2026-10-20

### Changed

- The license agreement no longer lists a Lifetime tier. The tiers are Single Project and Unlimited Projects, each
  with one year of updates.
- The license agreement adds a refund policy (section 5): a full refund within seven days of purchase for a defect
  that cannot be fixed or worked around.

## [1.0.3] - 2026-10-20

### Changed

- Sorting, filtering, searching, grouping and applying a view keep the cursor and the scroll position where they are,
  like a spreadsheet. The cursor used to follow its record to the new position, so a sort could jump the view to row
  46,000 of 100,000. After saving while grouped, the cursor still follows the edited record into its new group.

## [1.0.2] - 2026-10-19

### Security

- A relation manager's parent key column (and morph type) is always read-only, so rows cannot be moved to or created under another owner.
- Multi-select relationships accept only whole-number keys for integer keys (MySQL rounded "1.9" to another record), and select values must be integers or strings.
- Dates with times reject minutes and seconds over 59; PostgreSQL saves no longer cut long text silently; validation results are kept apart for new and saved rows.
- Malformed changes (keys that are arrays, values that are not lists) are ignored instead of failing with a server error; filters and imports skip non-numeric values for integer columns.
- Notification bodies built from validation and `SaveAborted` messages are escaped.
- Exported CSV neutralizes formulas behind spaces, line breaks, invisible characters and full-width signs; exported xlsx files stay valid with any text (U+FFFE/U+FFFF, broken UTF-8, cells over 32,767 characters, sheet names with brackets); export file names drop invisible formatting characters.
- Staged changes keep only deletes, updates and creates; guests stage per session; read-only relation managers and sheets that cannot save refuse staging and import matching.
- Saved views are limited in size and to 100 per user and sheet, and keep only the table's own filters. Exports are limited to 10 a minute per user.
- Search in the sheet and sorting by a select column use the relationship's narrowed query; opening a record that is not in the sheet no longer fails with a server error.
- Imports cap the number of cells, multi-select text is split in linear time, and long text skips the series and email checks in the browser.

## [1.0.1] - 2026-10-19

### Changed

- The commercial license agreement is now one text for every Warp plugin (the plugin you purchase is the "Software"); the terms are unchanged.

### Fixed

- The right-click menu items (add, delete, collapse, ungroup) could not be clicked.
- Pasting one value into a range that crosses group headings wrote to rows below the range, and pasting onto collapsed headings added rows.
- Pasting below the last row is one undo step, including the rows it adds; new rows are shown even when the group of new rows was collapsed; undone and redone new rows go back to the end.
- Clearing a boolean cell turns it off, and boolean cells no longer open a text editor (F2, Ctrl+Enter or an input method).
- Columns the database does not let be empty are checked before saving, and database errors are reported without a server error.
- Pressing Enter right after typing in a select searched on the server waits for the results instead of keeping the typed text.
- Redoing an edit back to the saved value no longer marks the cell as changed; reverting a row's changes clears its conflict mark.
- A cell's error is shown in the status bar before a short message from another cell; a save that stops on a conflict moves to the conflicting cell; Review says when a change is in a row the search or filters hide.
- The filter panel takes the keyboard every time it opens (typing went into the sheet when the previous panel was for a column of the same type), and stays open however long the funnel is held.
- Imported changes to records outside the current search or filters are listed in a group of their own while grouping; Review's row numbers follow collapsing and expanding; Ctrl+H in the find box opens replace instead of deleting a character.
- With several sheets on one page, one of them could stay empty: each sheet now keeps its own requests and listeners.
- Rows opened in a widget's `recordForm()` could not be saved.
- Filament's filters dropdown was cut off by the sheet's container.
- Leaving the page through the panel's SPA navigation asks first when the sheet has unsaved changes.
- The status bar sums only number columns (select values such as foreign keys are counted, not added), and the cell editor follows its row when the rows are reloaded.
- Scrolling quickly no longer leaves the rows on screen empty while the rows scrolled past load first: the rows on screen are loaded first, chunks scrolled past are dropped, and up to three chunks load at once.

## [1.0.0] - 2026-10-16

### Added

- `SheetPage` to edit the records of a Filament resource as a canvas-rendered spreadsheet.
- Scrolling through the whole query result without pagination: the sheet lists the sorted and filtered primary keys first and loads the rows on screen in chunks, so the scrollbar is exact and the cursor stays on the same record after sorting.
- Sorting on the server (select columns by their labels), search that treats `%` and `_` as plain characters, and Filament table filters.
- Spreadsheet editing: a cell cursor, typing to replace, F2 to edit, range selection, copy and paste with Excel and Google Sheets, fill down, undo and redo, frozen columns, and the count, sum and average of the selection.
- A fill handle to extend the selection with series of numbers, dates and numbered texts, Ctrl/Cmd+R to fill right, and Ctrl+; / Ctrl+Shift+; for today's date and the current time.
- Column resizing by dragging the header edge (double-click to fit), and a "Columns" menu to hide and reorder columns, remembered in the browser.
- Saved views of the column arrangement, sort, search and filters, private or shared, with a default per user (`savedViews()`, `shareableViews()`, `viewKey()`), stored in the `warp_sheet_views` table.
- Grouping rows by a column from its header menu, with counts and subtotals per group worked out in the database, collapsible groups, and the grouping saved in views (`groupable()`).
- A row of totals for every record matching the search and filters (`summarize('sum')`, `avg`, `min`, `max`, `count`), worked out in the database.
- Computed columns (`Columns\Computed::make()->formula('price * stock')`) recalculated in the browser as other cells change, sortable in the database and exported.
- Image columns (thumbnails from a URL, a disk path or a closure) and link columns opened with Ctrl/Cmd+click or the right-click menu, never for `javascript:` URLs.
- Columns: `Text`, `Textarea`, `MultiSelect` (a `belongsToMany` relationship synced on save, or an array attribute), `Number` (with currencies, prefixes and suffixes), `Select` (static options, a backed enum, or a `belongsTo` relationship searched on the server when it has many options), `Date`, `DateTime` (with a display timezone), `Time` and `Boolean`, with labels, widths, rules and read-only columns.
- Read-only cells decided record by record (`readOnly(fn (?Model $record) => ...)`) and cell colors from the panel's palette (`color()`).
- An audit log of every save from the sheet, with old and new values, user and time per record, shown from the right-click menu (`auditLog()`), stored in the `warp_sheet_changes` table.
- Find and replace in the sheet (Ctrl/Cmd+F, Ctrl+H) across every matching record, with highlights, match case, and Replace all as one undo step.
- Column filters from a button in every header — contains, ranges, periods and lists of values — run in the database and applied to totals, exports, bulk edit and views.
- Opening a record in the resource's form in a modal (double-click a row number, or the right-click menu), read-only when the user may not edit it (`recordModal()`).
- `SheetWidget` and `SheetRelationManager` to put a sheet on a dashboard or in a relation manager (`hasMany`, `morphMany`), with `recordForm()` and `recordTitleAttribute()` for opening rows; several sheets can share a page.
- A right-click menu (also Shift+F10 and the menu key) to open, add and delete rows.
- "Review": a panel listing the unsaved changes with their old and new values, to jump to them or revert a cell or a record.
- Simple column rules (`required`, `numeric`, `min`, `max`, `email`, date formats…) checked in the browser as soon as a cell changes, with Laravel's messages.
- Saving every change in one go, all or nothing: policies, validation, conflicts with changes made by others (merged when they touched other columns), and errors and conflicts marked on the cells. Adding and deleting rows are part of the same save.
- `beforeSave()` and `afterSave()` hooks that run inside the save's transaction, with the keys of the created, updated and deleted records. Throwing `SaveAborted` cancels the save with a message.
- Bulk edit on the server of the selected rows or every row matching the search and filters (`bulkEditable()`): set, clear, find and replace, add, change by a percentage, all or nothing.
- Excel and CSV export of the saved records with the current search, filters and sort (`exportable()`).
- CSV, TSV and Excel import matched by a key column (`importable(key: ...)`), read in the browser, that turns only the differing cells into changes to review and save.
- Fast large saves: changes are sent in parts, checked and written in chunks of 500 rows with prepared `UPDATE` statements (on MySQL, MariaDB and PostgreSQL, 100 rows per statement), with progress in the toolbar. `maxChangesPerSave()` limits a save (100,000 records by default) and `modelEvents()` saves through Eloquent when the model has listeners.
- The sheet fills the rest of the window by default, so the status bar stays on screen whatever is above or below it. `height()` sets a fixed height.
- Dark mode, the panel's colors and English and Japanese translations.
- Typing with an input method (Japanese, Chinese, Korean) from the first character of a cell, and full-width digits read as numbers and dates.
- A sheet page reads and writes the records of its resource's `getEloquentQuery()` unless it is given another query.
- Select columns check values with the relationship's query (constraints, global scopes, tenancy) instead of `exists`, and `relationship()` takes a closure to narrow it.
- Saves can only be staged on sheets that can save, in parts of at most 5,000 rows and a few saves per user at a time.
- Infinite numbers are refused, and formulas that overflow are left empty.
- Imported xlsx files are read in linear time, with limits on the file size, the inflated size and the number of columns.
- Links and images only open `http`, `https`, `mailto` and `tel` URLs.
- A multi-select cell takes at most 500 values; search and "contains" filters are cut at 255 characters; impossible dates in filters are ignored.
- Records cannot be opened from the browser when the sheet does not open them, and every view method checks access to the sheet.
