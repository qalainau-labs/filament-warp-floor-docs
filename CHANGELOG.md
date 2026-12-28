# Changelog

All notable changes to `qalainau/filament-warp-floor` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.16.4] - 2026-12-28

### Fixed

- In time zones where the clocks go forward at midnight, such as America/Santiago, Africa/Cairo and Asia/Beirut, a booking just after midnight no longer counts for the day before: in the daily limit, in the day shown in the panel and when an assigned place is taken back. An assigned place released for two days in a row is free for a booking over both, and the usage page counts the last day of the period and the right business hours.
- In time zones where midnight comes twice when summer time ends, such as America/Havana and Atlantic/Azores, that day is now whole: it can be booked as many days ahead as you allow, its first hour is shown in the panel and counts for the daily limit, and a walk-in the evening before ends at the first midnight.

## [1.16.3] - 2026-12-28

### Fixed

- The usage page took more than 10 seconds, and could slow down the app for everyone, when one booking ran until a date far in the future, such as the year 9999. Only the days of the chosen period are now counted.
- On a storage disk with `'throw' => false` (Laravel's default), a floor plan background that could not be saved still replaced the old one, so the plan showed no image and the old file was deleted. It now ends in an error and the old background stays.

## [1.16.2] - 2026-12-28

Run `php artisan filament:assets` after this update.

### Fixed

- A floor chosen right after a day now shows “Who's in” for that day. Before, the list stayed on the day before. When that floor cannot be read, the day goes back to the one on the plan, so the buttons and the plan agree.

## [1.16.1] - 2026-12-27

Run `php artisan filament:assets` after this update.

### Fixed

- Text typed in the editor’s side panel while a plan was being saved, such as a name, was lost when the answer arrived, or when the save failed and another element was selected. It is now kept and shown as an unsaved change.

## [1.16.0] - 2026-12-26

### Security

- A line break in a name or title can no longer add lines of its own to the calendar files (.ics).
- An SVG background whose styles load a file from another address is refused. References inside the drawing and embedded images and fonts still work.
- An SVG that is embedded in an SVG background is now checked in the same way as the background itself. Other embedded XML and HTML is refused.
- An SVG background with so many elements or attributes that opening it would use too much memory is refused. A drawing with 100,000 paths of four attributes each still fits.

### Changed

- An SVG background with `@import` or a link to another address in its styles, such as a web font, can no longer be uploaded. Embed the font or convert the text to paths in your drawing tool.

## [1.15.5] - 2026-12-25

### Fixed

- `warp-floor:release-notices`: when the email to one person cannot be sent, the command no longer stops. The error is reported, the others are told, and that email is tried again on the next run while the release is still in the window the command looks at.

## [1.15.4] - 2026-12-22

### Fixed

- Floor plan backgrounds are checked more strictly. An SVG has to be a well-formed SVG document without active content, and the stored file is named after its contents instead of the uploaded name. PNG, JPG, GIF, WebP and SVG drawings exported by common tools are accepted as before.

## [1.15.3] - 2026-12-21

### Fixed

- Choosing a PDF floor plan as the background works again in browsers that are a little older (for example Chrome before 140 or Safari 18). Before, the page picker said “The PDF could not be opened.” because the bundled pdf.js used JavaScript features only the newest browsers have; the plugin now ships the pdf.js build that adds them.
- On PHP 8.5, floor plans with walls, doors or other drawn shapes (elements without a type) no longer raise the deprecation “Using null as an array offset is deprecated” several times on every page load and save.

## [1.15.2] - 2026-12-12

### Fixed

- The usage report's CSV download no longer raises a PHP deprecation for every row on PHP 8.4 and later (`fputcsv()` was called without `$escape`). Large reports download faster and no longer fill the log, and a name with a backslash before a quote now reads back correctly.

## [1.15.1] - 2026-12-11

### Fixed

- When the plugin's stylesheet does not reach the page (for example `php artisan filament:assets` was not run after an update), the floor plan no longer grows taller and taller while the page is open. The canvas now places itself, so the plan keeps its size and the browser no longer reports “ResizeObserver loop” errors hundreds of times.
- Pages written right to left (`dir="rtl"`) no longer get a 10,000px horizontal scrollbar. The hidden element used to measure tabular digits sat off screen to the left, which counts as scrollable width in RTL.

## [1.15.0] - 2026-12-07

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Fixed

- German, French, Spanish, Italian and Brazilian Portuguese: messages with a number no longer read wrongly when the number is 1 (for example “1 Personen” instead of one person). The number now comes after the word, as in “Personen: 1”.
- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.14.1] - 2026-12-05

### Removed

- The `?` keyboard shortcuts list (`->warpShortcutHelp()`, added in 1.14.0) is gone. If you call `->warpShortcutHelp()` on a panel, delete that line.

## [1.14.0] - 2026-12-05

### Added

- Grouped writes expose a hidden `warp_change` Laravel Context with a source and shared operation UUID for other audit packages (owen-it, spatie), without adding a dependency or changing default output.
- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Smooth scrolling stops when the device asks for reduced motion, and focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

## [1.13.0] - 2026-12-03

### Added

- When Warp Audit is installed, saving the floor plan is recorded as one named operation (`warp-floor.save`) instead of many separate changes.

## [1.12.0] - 2026-12-03

### Added

Five booking policies for offices, parking and shared rooms. Every one is off until you call it: floors that do not use them look and behave exactly as before (same HTML, same payload, same states). One new table, `warp_floor_releases`, is added for assigned places — run `php artisan migrate` after updating.

- **Booking rules** — `bookingRules(maxPerDay:, maxPerWeek:, maxDaysAhead:, cancelUntilHoursBefore:, exemptWhen:)` on the floor or on an element type limits how many bookings one person may hold per day and per week, how far ahead they may book and until when they may cancel. The booking form, booking several places, the basket, repeat bookings and the place picker all refuse with the reason ("You can have 1 booking per day, and you already have one for tomorrow.").
- **Time between bookings** — `ElementType::buffer(15)` keeps 15 minutes free before and after every booking of that type. The schedule bar shows it as a lighter band, and free slots start after it.
- **Who can book a place** — `ElementType::bookableBy(fn ($user, $record) => …)` decides per place who may book it (`true`, `false` or a reason). Others see it as unavailable with the reason; with `hidden: true` they do not see it at all.
- **Assigned places** — `ElementType::assignedTo('user_id')` gives a place to one person. Others see it as **Assigned**; the owner can let others book it on a day they are away ("Let others book it for today") and take it back while nobody has booked it.
- **Bookings that need approval** — `BookingSource::requiresApproval(condition:, column:, reasonColumn:, approvers:, expireAfterHours:)` turns new bookings into requests that hold the place until someone approves or declines them in the side panel. Dispatches `BookingRequested`, `BookingApproved` and `BookingDeclined`; the confirmation email is sent on approval. Needs an `approval_status` column on your booking table (see the README).

## [1.11.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages (early Alpine components). Without a nonce the HTML is unchanged.

## [1.10.5] - 2026-11-30

### Fixed

- With Filament 5.12.1, when someone else deleted a place (or the record behind it) while you had one of its record action windows open, pressing the button closed the window without telling you anything. It now says "This item no longer exists. Someone else may have deleted it." again, closes the window and reloads the plan.
- With Filament 5.12.1, when the floor sits on a resource page whose model is the booking model and the resource has a create page, pressing Book did nothing (Filament gave the action the create page's URL and no longer opens a window for it). Booking always opens its window now.
- Booking a place whose booking source has no fields (`->schema([])`) failed with a server error when you pressed Book in its window. It now books the place for the chosen time.

## [1.10.4] - 2026-11-28

### Fixed

- When the server's reply to removing a party from the waitlist went missing, the waitlist was reloaded without a word, although the party may already have been removed. It now says "We could not confirm that this went through. Check the current state before trying again." (the existing `notice.reply_unknown` text) and shows the waitlist the server has.

## [1.10.3] - 2026-11-28

### Fixed

- On a busy server, the floor plan could stop working when an answer from the server went missing: searching for a place, opening a place's right-click menu, checking in, cancelling or moving a booking, saving the plan in the editor, or changing its background. The plan now asks again for anything it only reads (search, menus, the side panel, tooltips, the waitlist, templates), and never sends a change twice. When a change got no answer, it says "We could not confirm that this went through" and loads the current state again; in the editor it says the plan may not have been saved and offers to reload it. Also, with no answer, the side panel no longer stays empty and loading, a favorite is no longer switched off, the waitlist and saved templates are no longer emptied, and a template is no longer reported as deleted.

## [1.10.2] - 2026-11-27

### Fixed

- Pressing the button in a `recordActions()` dialog after someone else had deleted that place (or its record) did nothing and left the dialog open. The dialog now closes with "This item no longer exists. Someone else may have deleted it." and the plan is loaded again.

## [1.10.1] - 2026-11-27

### Fixed

- A floor on a page of one record (a resource page with `InteractsWithRecord`) could run your `recordActions()` on the page's own record when the place had just been deleted, was on a plan the page does not show, or no place was given. Those actions now refuse to open.
- The plan editor's actions (edit, delete, save as template, new plan from) answered with a server error when the browser sent a list instead of a plan ID. They now treat it as no plan.

## [1.10.0] - 2026-11-26

### Added

- **`FloorPicker` legend**: when `states()` returns a window, a legend under the plan shows the states of the offered places with the floor page's swatches and counts (*Available 28 · Booked 23 · Unavailable 1*), and how a chosen place looks once one is picked. Before, the green outline, the grey fill and the hatching could not be read from the screen.

### Changed

- **Names that do not fit drop the words all places of their type share**: when every place of one type on a plan starts with the same words (`3F B-01`, `3F B-02` …), a name too wide for its place is drawn without them (`B-02`) instead of `3F B-…`, which hid the part that tells places apart. Names that fit, hover labels, side panels, badges and lists keep the full name. `LabelFit::Shrink` is unchanged.
- **`FloorPicker` list buttons say why they are grey**: in "Or choose from a list", a place that cannot be picked shows the reason after its name (*3F A-01 · Booked*). Before, the reason was only in a tooltip, which phones do not show.

### Fixed

- **"How to use" only describes the time picker the plan has**: the plugin's own "Find and book a place" section started with "The days above the plan" on every plan. It now starts with "Now" and "Choose a time" on `hourly()` plans, leaves the line out on plans without a time picker (and hides it while a plan does not show one), and keeps the days line on plans with a day strip. Sections worded with `Floor::texts()` are shown as given. New text key: `help.hours_item`.

## [1.9.1] - 2026-11-26

### Fixed

- **`FloorPicker` keeps its zoom**: zooming in on the plan of a `FloorPicker` field was reset to the whole plan whenever something changed an attribute of the field's hidden data, such as a browser extension or a screenshot tool. The plan is now redrawn only when the form sends new data.
- **`FloorPicker` uses the floor's `height()`**: `->floor(fn (Floor $floor): Floor => $floor->height(600))` now sets the height of the plan in the field, so large plans can be shown big enough to read the place names. Without it the plan stays 22rem tall.
- **Who's where lists bookings with the same start time in a fixed order**: bookings are now ordered by start time, then ID, before the 1,000-booking limit, so on PostgreSQL the same places no longer swap order between page loads or drop in and out at the limit.

## [1.9.0] - 2026-11-24

### Added

- `Floor::texts()` words some of the plugin's texts for a floor's own places — the multi-place buttons, the empty side panel, the search box and the place sections of the "How to use" box (`help.view.pick`, `help.view.look`, `help.view.keyboard`, `help.view.keyboard_look`, each a heading with pairs of texts) — so a restaurant can say "table" instead of "place". Keys left out keep the plugin's text; unknown keys and badly shaped sections throw.

### Fixed

- `FloorPicker` showed the plan's name twice when a place's name already starts with it (plan "3F", desk "3F B-02" or "3F-A-21" read "3F 3F B-02" in the badge, the hover label and the "already booked" message). Such names are now shown as they are.
- `FloorPicker`: the name of the place under the pointer showed as a dark bar along the bottom of the plan and covered the bottom row of places. It now shows next to the pointer (above it in the lower part of the plan, to its left near the right edge).
- `FloorPicker`: in dark mode, "Or choose from a list" under the plan was dark grey on a dark background and hard to read.
- The search box was read out to screen readers as "Find a place or a person" on floors whose search does not find people. It now says "Find a place" there, like the hint in the box (new text key `search.label_people` for floors that do find people).
- Seat holds (`holdSeats()`): a guest who held seats and then signed in saw them as "Being chosen" by someone else, because Laravel gives the session a new ID on sign-in and guest holds belonged to that ID. Guest holds now belong to a key kept in the session's data, so they stay the buyer's after signing in. Holds made before the update still count as the guest's own until they expire.
- Translations: pt_BR says "assentos" (not "lugares") in the seat basket limits, ko uses the same polite form (주세요) in the picker, seat-hold and single-seat messages, and zh_CN / zh_TW use one word for the standing area in the basket hint.

## [1.8.0] - 2026-11-23

### Added

- `FloorPicker`, a plan selection field for Filament forms with single/multiple values, type filters and server-side availability validation.
- `BookingSource::places()` for one reservation across several places, atomic booking, per-place states and cancellation.

- Per-show category prices through `Session::prices()` and `Floor::priceUsing()`, shared by category chips, basket totals and tooltips.
- Opt-in `Floor::noSingleSeatGaps()` with matching browser/server checks and Best seats filtering.
- Section and seat view images, `ElementType::viewImage()`, safe URL validation, tooltip photos and expandable basket thumbnails.

- Opt-in `holdSeats(10)` with server-side seat holds, a basket countdown, automatic expiry, and checks at checkout.

### Changed

- New table `warp_floor_holds` (migration `update_warp_floor_holds_table`) for `holdSeats()`. It is a new migration only; existing migrations are unchanged. Run `php artisan migrate`.

### Fixed

- In the plan editor, a wall, line or polygon that was still being drawn (points placed, not yet finished with Enter or a double-click) was silently lost: Save was greyed out when it was the only change, Close editor closed the editor without asking, and leaving the page did not warn. Save and Close editor now finish the drawing first, as Enter does (Close editor then asks before discarding it, like any unsaved change), and leaving the page asks first. Esc still throws the drawing away.
- On the day timeline in the side panel, a very short booking (about 10 minutes) on a day stretched wide by an early or late booking was only a few pixels wide: hard to see and impossible to tap on a phone. A bar is now at least 1rem wide and stays inside the timeline at either end.
- On the day timeline in the side panel, a short booking (for example one hour) cut the guest's name off with no sign it was cut ("Bri"). The name now ends with an ellipsis (…), hovering shows the full text, and clicking or tapping the bar (or pressing Enter on it) shows the time and full name under the timeline.

## [1.7.2] - 2026-11-21

### Fixed

- **`TypeError` when opening a place whose record is gone**: if a place on the plan points to a record that no longer exists (deleted, or not there yet while your data is being rebuilt), clicking it rendered the `panelSchema()` array without a record, so a closure typed with the model (`fn (Rack $record) => ...`) failed with `must be of type Rack, null given`. The side panel now leaves the schema out for such a place. A `panelSchema()` closure is still called, with `$record` set to `null`.

## [1.7.1] - 2026-11-20

### Fixed

- **Console error `warpFloor is not defined`**: on pages where Livewire re-renders a floor plan inside another Alpine component, the browser console could show `warpFloor is not defined` before the component's script had arrived. Empty components are now registered up front, and the real ones replace them as soon as they load. No visible change.

## [1.7.0] - 2026-11-15

### Added

- Restricting pages per role: override `canAccess()` and `canWrite()` on your `FloorPage`, `VenuesPage` and `UsagePage`. A page whose `canWrite()` returns `false` stays open but read-only: editing, booking, checking in, moving and cancelling bookings, the waitlist and the venue actions are hidden, and the same calls from the browser are refused. It comes on top of `editable()`, `manageBookings()` and your policies.

### Fixed

- No more `Cannot read properties of undefined (reading 'focus')` in the browser console when you leave the page right after buying or booking (the plan tried to take the focus back after the page was gone).
- Accessibility: in light mode, "Check in from …" and "Checked in" in the list of your bookings above the plan are dark enough to read on its tinted background (4.5:1).

## [1.6.4] - 2026-11-14

### Fixed

- The list of your bookings and the names of places linked to a record no longer fail in apps that use `Model::shouldBeStrict()` or `Model::preventLazyLoading()`. The linked records of the listed places are loaded together, instead of one query per place.
- Accessibility: grey text in dark mode (muted notes, menu titles, opening hours, the usage page and its tables) is light enough to read (4.5:1), and white text sits on a darker color (the selected day, your own avatar, the person mark in the legend).
- Accessibility: the plan tabs use `aria-selected` only (not `aria-pressed`), the day buttons include their visible text in their name, the venue pictures have the venue name, the list of places is also `inert` while editing, and the scrolling tables of the usage page can be reached with the keyboard.

## [1.6.3] - 2026-11-14

### Fixed

- Searching for records to place on a plan no longer fails on PostgreSQL when a type's search columns include a number or date column (`operator does not exist: integer ~~* text`).

## [1.6.2] - 2026-11-12

### Changed

- Now requires Filament 5.9 or later (was 5.0). Parts of the plugin did not work on older 5.x versions, which were never tested. The tests now also run on the lowest supported versions before each release.

## [1.6.1] - 2026-11-10

### Security

- Usage report: place names that start with `=`, `+`, `-`, `@`, a tab or a line break are written to the CSV export as plain text, so they no longer run as formulas when the file is opened in Excel or another spreadsheet app.
- Floor plan backgrounds: SVG files with scripts, embedded HTML or links written with an XML namespace prefix are now rejected like other SVGs with active content.

## [1.6.0] - 2026-11-10

### Fixed

- Editor: "Unplaced" now starts with the linked type the open floor uses most, and follows the floor you switch to.
  A floor with places but none of a linked type (an arena of seats) picks no type, so it no longer says
  "24 × Desk not on any plan yet"; the menu asks you to choose one. A type you choose yourself stays.
- Editor toolbar: every icon shows its name in a tooltip, also while it cannot be pressed (Undo, Redo, Duplicate,
  Delete, Align). The drawing tools use the same tooltip instead of the browser's delayed `title`.
- Editor: the button that leaves the editor is called "Close editor" instead of "Done", and both it and Save explain
  themselves in a tooltip (Close editor shows the plan as people see it and asks first about unsaved changes; Save
  keeps the editor open).
- Plan: a room, table or shape name that does not fit on one line ("Meeting…", "Ta…") is wrapped by words (by
  characters in Japanese, Chinese and Korean), and made up to 9px smaller if needed, before it is cut with "…". This is
  for types without `labelSize()` / `labelFit()`; those keep their own rules. A name cut down to 3 letters or fewer
  ("T…", "…") is not drawn at all; zoom in to read it.
- Plan: the capacity line of a wide area whose name is at its top ("Terrace · 24 people") is left out while the area is
  narrower than 100px on screen, so it no longer overlaps the chairs inside.
- "Your upcoming bookings" wraps between the day, the time, the place and "Check in from 13:45" on a phone, instead of
  inside them ("To/day", "14:00–/15:00").
- On a phone, the print/save button above the plan shows its name ("Print or save") next to the icon, as there is no
  tooltip on touch screens.
- Plan: the name of a tall, narrow desk (W-01 by a window) is written upright when it does not fit across the desk,
  instead of across it and over its chairs. A capacity line that does not fit a small room ("1 pers…") is left out.
- "Who's in" puts each place of a person on its own line, with a dot between the place and the time
  ("4F Focus 1 · 16:00–17:00"); "4F Focus 1 16:00" read like "Focus 116:00". The list shows a shadow at the end where
  more people are hidden, so the first eight no longer look like all of them.
- On a phone, "next week" and the calendar stay at the right end of the day strip while it scrolls, instead of being
  hidden after the last day.
- Waitlist: the Seat and Remove buttons are always on the line under the name, instead of on the same line for short
  names only. Japanese: "名簿から外す" instead of "外す". The hint of the empty panel breaks Japanese, Chinese and Korean
  text between phrases where the browser can.
- The hint of the empty side panel no longer lists "a desk, a room, a table or a bay", which named desks on a restaurant
  floor: "Click a place on the plan to see its day and book it."

### Added

- The legend above the plan explains the marks drawn on it, only when the floor has them: the circle with initials of
  who booked a place ("Booked by (initials)"), windows, plants, and filled shapes nobody books ("Drawn area (not
  bookable)", with the color of the first one). The "Available" sample is a light fill with an outline, so it looks like
  both a free desk and a free room.
- A floor without the date bar (a dashboard widget) says which moment it shows, with the floor's time zone:
  "Right now (Mon, Nov 9, 15:05 UTC)". The time is in 24 hours like the booking times (09:00–13:00); the printed
  heading of "Right now" uses the same clock instead of the browser's.
- A bookable room that is free or partly booked has a thin inner outline in the color of its state, like a desk and
  the legend sample, inside its gray wall. The marks of the legend are a row of their own, so they wrap together.
- New translation keys `filters.booked_by`, `filters.drawn`, `editor.unplaced.choose`, `editor.done_help`,
  `editor.save_help` and `time.now_at` (10 languages); `editor.done` now reads "Close editor".

## [1.5.2] - 2026-11-07

### Documentation

- README: `panelWidth('clamp(20rem, 100% - 56rem, 38rem)')` keeps the panel at `20rem` until the plan has about `56rem`,
  then lets it grow up to `38rem`; it does not give the plan `56rem` on every screen (measured at 1100, 1440 and
  1920px: at 1440px with the sidebar, a `20rem` panel and a plan of about 720px).

## [1.5.1] - 2026-11-07

### Fixed

- `releaseAfter()` without `checkIn()` did nothing, so desks were never freed and nothing said why. It now throws an
  exception that names the booking source and says to add `->checkIn('checked_in_at')`.

### Documentation

- README "Check-in": `releaseAfter()` needs `checkIn()`, no scheduled job is needed to free a desk, and a booking made
  for a time that has already started is checked in when it is saved (its `checked_in_at` is not `null` in tests).
- Laravel Boost guidelines and skill: check-in and `releaseAfter()`.

## [1.5.0] - 2026-11-06

### Added

- `Floor::panelMode(PanelMode::Overlay)` shows the side panel only while a place is selected, as a drawer over the
  right side of the plan, so the plan keeps its full width with a wide panel (`RepeatableEntry::table()` needs `36rem`).
  The plan slides left when the clicked place would be under the drawer. `PanelMode::Side` stays the default.
- `ElementType::canvasLabel(fn (FloorElement $element, ?Model $record): ?string => ...)` draws a short text on the plan
  (`07`), while the side panel, tooltip, search and screen readers keep the full name (`F-07`).
- `placesOnScreen({ decorations: true })` returns walls, doors, furniture and text in view without the places outside
  the view, and `{ offScreen: true }` the places outside the view without the decorations. `{ all: true }` is both, as
  before. Each place also has `canvasLabel`.
- While `APP_DEBUG` is true, the browser console says when the names of a type are hidden because they do not fit, and
  points to the new README section "Place names do not show".
- README: what the default tooltip shows (name, then type and state, then the bookings or the `tooltipUsing()` lines),
  and `panelWidth('clamp(20rem, 100% - 56rem, 38rem)')` to keep the plan wide.

### Changed

- `LabelFit::Shrink` draws all names of one element type in view at the same size, the size the widest one needs. When
  one of them does not fit at the `labelSize()` min, the names of that type are all hidden at that zoom and come back
  together when you zoom in. Before, each name was shrunk on its own, so narrow names such as `11` stayed while `07`
  disappeared, which looked like a bug. To get a name per place back, lower `labelSize(min: ...)`, draw a shorter
  `canvasLabel()`, or use `LabelFit::Truncate`.

## [1.4.4] - 2026-11-06

### Fixed

- Keyboard users can move a booking on a plan with the side panel. After "Move", Enter on a place in the list of
  places went back to the panel instead of moving the booking there. The focus now goes to the list after "Move" (or
  "Seat" for a waiting party), and Enter moves the booking (or seats the party) on the picked place.

## [1.4.3] - 2026-11-06

### Fixed

- Moving a booking checks `people()` against the new place's chairs or capacity, as a new booking does. A party of 6
  could be moved to a free table with 4 chairs; the move is now refused with "That one is too small for this booking."

## [1.4.2] - 2026-11-06

### Changed

- README: a new section "Places in code (seeders and tests)" shows how to create `FloorElement`s with a full example:
  the `type`, `kind`, `shape` and `geometry` of each shape, linking records with `bookable()->associate()`, `code`,
  `label`, `props` and `category`, sections without seats, and linking the places of a template by their code.
- README: `BookingSource::canMoveTo()` is documented under "Moving and cancelling bookings", with an example that keeps
  a party at tables with enough chairs. Moves do not check `people()`; the README now says so.
- README: the usage statistics section is now "Usage report", so it no longer has the same heading (and link) as "Usage".

## [1.4.1] - 2026-11-06

### Fixed

- The callbacks of an element type (`unavailableWhen()`, `stateUsing()`, `statesUsing()`, `tooltipUsing()`,
  `modifyRecordsQueryUsing()`) got an empty new model when the record's parameter had another name than `$record`
  (`fn (Desk $desk)`), so a broken desk could be booked. The record, the range (`Window`) and the query are now passed by
  their type as well, and an argument that cannot be given throws an exception naming the arguments instead.

## [1.4.0] - 2026-11-06

### Added

- Instructions for AI coding assistants (Claude Code, Cursor, Codex) through [Laravel Boost](https://laravel.com/docs/boost):
  a guideline that Boost adds to `CLAUDE.md` and `AGENTS.md`, and the `warp-floor-development` skill for building
  floors, refusing bookings with the built-in rules and testing them. Select `qalainau/filament-warp-floor` in
  `php artisan boost:install`, or add it to `"packages"` in `boost.json`. See
  [AI coding assistants (Laravel Boost)](README.md#ai-coding-assistants-laravel-boost).

- `php artisan warp:assign-tenant "App\Models\Team" 1 [--dry-run]`: gives the plans and saved templates that have no
  tenant (made before the panel had tenancy) to one tenant, in every installed Warp plugin's tables at once. Rows of
  other tenants are not touched, and everything is changed in one transaction. See "Adding tenancy to an app that
  already has plans" in the README.
- The text of the places is in the page: each button of the hidden list after the plan has the place's name in its own
  `<span>` and `data-id`, `data-type`, `data-code`, `data-label`, `data-record` and `data-state` (the same values as
  `placesOnScreen()`). Playwright's `getByText()`, `innerText` and screen readers find the places drawn on the canvas.
  In the editor the list follows unsaved changes (placed, renamed and deleted places).
- `ElementType::statesUsing(fn (Collection $records, Collection $bookings, Window $window): array)`: works out the
  states of all the places of a type on the plan in one call (record key => state name), for states that come from a
  total such as stock against a reorder point. It wins over `stateUsing()`; records it leaves out or returns `null` for
  are decided by `stateUsing()`, `unavailableWhen()` and the bookings, as before. It runs again on every refresh, so no
  old state stays. See "Working out the states of all places at once" in the README.
- Plans can be linked to one of your records: `FloorPlan::owner()` (a morph relation on new `owner_type` and
  `owner_id` columns), so `$floor->plans(FloorPlan::query()->whereMorphedTo('owner', $location))` finds a plan even
  after it is renamed. A plan added from an open plan, and a floor copied on the venues page, get the same owner.
  **Run `php artisan migrate`** after updating. See "Linking a plan to one of your records" in the README.
- README: "Testing with tenancy" (another team's IDs are treated as not there, not as an error; how to check what a
  team sees) and "The text of the places in the page".

### Changed

- `Floor::panelWidth()` now wins over the limit of half the floor's width: the panel gets the width you set and the
  plan becomes narrower. When the plan would be narrower than 20rem beside it, the panel moves below the plan at full
  width. Without `panelWidth()` nothing changes.

## [1.3.1] - 2026-11-02

### Fixed

- Translations read more naturally. Japanese calls a floor of a building 「フロア」 everywhere (it mixed 「階」 and
  「フロア」); French, Spanish, Brazilian Portuguese and Chinese name "Let us pick the best seats" the way ticket sites
  do; Korean and Taiwanese Chinese use the words offices use for a desk island; Spanish speaks to the user with tú
  everywhere (it mixed usted and tú), like the demos; and a few German and French terms are now the same on every
  screen.

## [1.3.0] - 2026-10-31

### Added

- `Floor::labelSize(min, max)` and `ElementType::labelSize(min, max)`: the size of place names in screen pixels, for
  the whole floor or per type. `max` lets names grow beyond the default 12–13px as far as the place allows; `min` keeps
  them readable when zoomed out (a name is hidden only when the place is lower than `min`), so codes like `A-05-3` on a
  warehouse map can be read on a full-HD screen.
- `Floor::labelFit()` and `ElementType::labelFit()` with the new `LabelFit` enum: `LabelFit::Shrink` makes a name that
  is too wide smaller until all of it fits, instead of cutting it with "…" (`LabelFit::Truncate`, the default).
- `placesOnScreen()` on the floor's Alpine component: where each place is on the screen (center and box in viewport
  pixels, with its type, code, name, record and state), for browser tests, guided tours and screen recordings.

Floors that do not call `labelSize()` or `labelFit()` look exactly as before.

## [1.2.0] - 2026-10-31

### Changed

- The day strip (and the time picker of `hourly()` floors) is decided per plan: a plan without places of a type with
  bookings — a warehouse next to your office floors — no longer shows it. `->timePicker()` shows it on every plan as
  before, and `->timePicker(false)` still hides it everywhere.
- On plans without bookings, "How to use" explains how to find a place and see its details instead of how to book, and
  the side panel no longer asks people to click a place to book it.

### Removed

- The unused `panel.more` translation (the side panel shows record actions as buttons since 1.1.0).

## [1.1.0] - 2026-10-31

### Added

- `ElementType::panelSchema()`: show your own infolist (text, tables of related records, sections) in the side panel
  when a place is clicked, for types with or without bookings — for example what is on a warehouse rack.
  `ElementType::panelView()` renders a Blade view instead. The content is rendered again after bookings, record actions
  and polling, and never shows a previously selected place.
- `Floor::panelWidth()`: a wider side panel, for example to show `RepeatableEntry::table()` as a table.

### Changed

- The side panel lists the type's `recordActions()` as buttons instead of behind "More", so an action is one click
  away.

### Fixed

- The side panel no longer shows an older answer when the same place is read again twice in quick succession.

## [1.0.1] - 2026-10-27

### Changed

- A new banner image (`art/banner.jpg`): the editor and the booking basket from the demo. No code changes.

## [1.0.0] - 2026-10-27

### Added

- First release: floor plans and seat maps on a canvas for Filament 5, read from your own Eloquent models and booking
  tables. `FloorPage`, `FloorWidget`, a venues page with a card per venue and "New venue", and a usage page.
- Kinds of places drawn like a real plan: seats, sections, desks with chairs, rooms, tables with chairs, standing areas,
  parking bays, walls, doors, windows, furniture, text and shapes. Templates for offices, theaters, arenas,
  restaurants, car parks and blank plans.
- Workplaces: a side panel with features, who booked a place and its day; initials or photos of the people who booked;
  "Yours" for the signed-in user; check-in with automatic release; favorites; filters for features and the number of
  people; people search; repeat bookings, also on chosen days of the week; "Your upcoming bookings" for the next two
  weeks; `whoIsIn()`; team areas (`ElementType::neighborhood()`, `Floor::myNeighborhood()`) with an "Area" filter.
- Floors booked by the day (a strip of days, "Book for tomorrow") or by the hour (`hourly()`, within business hours).
  Click a free time on a place's schedule bar to book from then. `bookingLength()`, `onePerPerson()` and `people()`.
- Seat maps: sections that lay out their seats from rows, seats, spacing, curve and rotation, with row letters and seat
  numbers; shows instead of time ranges; price categories with seats left; a basket with "Best seats" ("Pick your seats
  on the map" or "Let us pick the best seats"); standing areas sold by headcount; `basketLimit()`.
- Restaurants and front desks: `walkIns()` ("Seat now"), `waitlist()` with `Waitlist`, and `manageBookings()` to move
  or cancel bookings from the side panel; `BookingSource::canMoveTo()` decides where a booking may move.
- Confirmations by email with an `.ics` file (`BookingSource::confirmations()`), `Floor::addToCalendar()`,
  `releaseNotices()` with the `warp-floor:release-notices` command, and the `BookingCreated`, `BookingMoved`,
  `BookingCancelled` and `BookingReleased` events.
- `checkInCodes()`: print QR codes for the desks; scanning one checks in to your booking there. `?element=` opens a page
  on a place.
- An editor with a "What to place" panel that starts with the records still to place, sliders for sections, walls with
  their length, doors and windows set into walls, alignment guides, price categories, shapes, rows and columns, undo,
  versioned saving, and saved templates of a floor or a selection. `openInEditor()` and `VenuesPage::editPageFor()`.
- A usage page with a heat map, busy hours, no-shows, use by kind and a CSV download.
- Bookings are checked in one transaction that holds the places, so two people cannot book the same seat or desk at
  the same moment.
- Element types linked to your models, booking states read from your own booking tables, record actions, tooltips,
  polling, PNG / JPG / GIF / WebP / SVG / PDF backgrounds, unplaced records linked by drag and drop, policies, search,
  printing and PNG export, an overview map, keyboard and screen reader support, touch gestures, dark mode, a guide for
  the people who use the floor (`help(false)` turns it off), and translations in English, Japanese, German, French,
  Spanish, Italian, Brazilian Portuguese, Korean, and simplified and traditional Chinese.
- Filament's multi-tenancy: in a panel with `->tenant(Team::class)`, places and bookings are scoped to the current team
  (`scopeToTenant()`, `tenantOwnershipRelationshipName()`, `VenuesPage::$isScopedToTenant`). Tenants and users with
  UUID or ULID keys are supported.
