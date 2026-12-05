# Warp Floor

![A theater seat map with curved sections in three price categories and two seats in the basket](https://raw.githubusercontent.com/qalainau-labs/filament-warp-floor-docs/main/art/theater.png)

**Seat maps and floor plans for Filament. Sell theater and arena seats by price category, let people book desks and meeting rooms, and see who sits where. The place is drawn on a `<canvas>` and edited in the browser; the records and the bookings are your own Eloquent models.**

<a href="https://demo.warpui.com/floor"><img src="https://raw.githubusercontent.com/qalainau-labs/filament-warp-floor-docs/main/art/live-demo.png" alt="Try the live demo: demo.warpui.com/floor" width="592"></a>

Pick the best seats for tonight's show, book a desk next to a colleague, shape a curved section with a few sliders, create a new venue from a template and read three months of usage at **[demo.warpui.com/floor](https://demo.warpui.com/floor)**. No sign-up needed; the data is reset every hour.

Seat map services and desk booking tools come with their own database and their own app. Warp Floor works the other way round: you point it at the models you already have (`Desk`, `Room`, `Ticket`…) and at the table your bookings are in, and it works out what is free for any day, time range or show.

```php
use Qalainau\FilamentWarpFloor\BookingSource;
use Qalainau\FilamentWarpFloor\ElementType;
use Qalainau\FilamentWarpFloor\Enums\Kind;
use Qalainau\FilamentWarpFloor\Floor;
use Qalainau\FilamentWarpFloor\Pages\FloorPage;
use Qalainau\FilamentWarpFloor\Session;

class Theater extends FloorPage
{
    public function floor(Floor $floor): Floor
    {
        return $floor
            ->editable()
            ->sessions([
                Session::make('tonight')->label('Tonight, 19:00')->between('2026-11-03 19:00', '2026-11-03 22:00'),
            ])
            ->elementTypes([
                ElementType::make('seat')
                    ->kind(Kind::Seat)
                    ->bookings(
                        BookingSource::make(Ticket::class)
                            ->element('floor_element_id')
                            ->schema([TextInput::make('holder')->required()]),
                    ),
            ]);
    }
}
```

## Contents

- [Why](#why) · [Features](#features) · [Requirements](#requirements) · [Installation](#installation) ([AI coding assistants](#ai-coding-assistants-laravel-boost))
- [Usage](#usage): [Where to put a floor](#where-to-put-a-floor) · [Plans](#plans) ([Places in code](#places-in-code-seeders-and-tests)) · [Element types and kinds](#element-types-and-kinds) · [The size of place names](#the-size-of-place-names) · [Bookings and states](#bookings-and-states) · [Booking form](#booking-form) · [Choosing a place in a form](#choosing-a-place-in-a-form) · [One booking, several places](#one-booking-several-places)
- Venues: [Seat maps](#seat-maps) ([View from the seat](#view-from-the-seat)) · [Shows](#shows) · [Price categories](#price-categories) ([Prices per show](#prices-per-show)) · [The basket](#the-basket) ([Holding seats](#holding-seats), [No single empty seats](#no-single-empty-seats)) · [Standing areas](#standing-areas) · [The box office](#the-box-office)
- Workplaces: [The side panel](#the-side-panel) · [Who booked it](#who-booked-it) · [Check-in](#check-in) · [Favorites, features and search](#favorites-features-and-search) · [Repeat bookings](#repeat-bookings) · [Moving and cancelling bookings](#moving-and-cancelling-bookings) · [Booking rules](#booking-rules) · [Time between bookings](#time-between-bookings) · [Who can book a place](#who-can-book-a-place) · [Assigned places](#assigned-places) · [Bookings that need approval](#bookings-that-need-approval)
- [Calling your places by their name](#calling-your-places-by-their-name) · [Your own content in the side panel](#your-own-content-in-the-side-panel) · [Menus and tooltips](#menus-and-tooltips) · [Editor](#editor) · [Templates](#templates) · [Venues and floors](#venues-and-floors) · [Usage report](#usage-report)
- [Backgrounds and PDF floor plans](#backgrounds-and-pdf-floor-plans) · [Tenancy](#tenancy) ([Testing with tenancy](#testing-with-tenancy)) · [Help for your users](#help-for-your-users) · [Keyboard](#keyboard) · [Where places are on the screen](#where-places-are-on-the-screen-javascript) · [Limitations](#limitations) · [Troubleshooting](#troubleshooting)

## Why

- **Your data stays yours.** Places are your models and bookings are your tables. Warp Floor adds tables for the drawing (plans, the elements on them, and favorites), plus temporary seat holds when enabled.
- **Venues and workplaces with one plugin.** Curved sections, row letters, seat numbers, price categories and a basket for theaters and arenas; desks with chairs and the faces of who booked them, rooms with their day and check-in for offices.
- **Fast with large plans.** Only what is on screen is drawn, seats become simple dots when zoomed out, and a spatial index finds what is under the pointer. Thousands of seats pan and zoom smoothly.
- **The plan is part of the app.** Users with permission create venues from templates, shape sections with sliders, draw walls with doors and windows, and link places to records by dragging them from a list.

## Features

- **Choose places inside a form.** `FloorPicker` embeds a plan in any Filament form, with single or multiple selection and server validation.
- **One booking, several places.** `BookingSource::places()` books joined tables or groups of places in one transaction.

- **Prices per show**: override category prices for a matinee or evening, or resolve them with a callback.
- **No single empty seats**: optionally prevent selections that leave an isolated empty seat, including row ends.
- **View from the seat**: section or seat photos in tooltips and the basket, with an enlarged preview.

- **Optional seat holds.** `holdSeats(10)` reserves basket seats for ten minutes, with a countdown and checks at checkout.
- **Booking policies, all optional.** [Booking rules](#booking-rules) (per day, per week, how far ahead, cancellation deadline), [time between bookings](#time-between-bookings), [who can book a place](#who-can-book-a-place), [assigned places](#assigned-places) that their owners can free for a day, and [bookings that need approval](#bookings-that-need-approval).

![An office floor: desks with chairs and the initials of who booked them, and the side panel of a desk](https://raw.githubusercontent.com/qalainau-labs/filament-warp-floor-docs/main/art/office.png)

- **Kinds of places**: seats, desks, rooms, tables with chairs, standing areas, parking bays, sections, walls, doors, windows, furniture, text and shapes, each drawn the way it looks on a real plan.
- **Seat maps**: sections lay out their seats from rows, seats per row, spacing, curve and rotation; rows are lettered and seats numbered from the left, the right or the middle. Zoomed out you see the section names, zoomed in every seat number.
- **Shows and price categories**: pick a show instead of a time range; seats are colored by price category and gray when sold; filter by category and see how many are left.
- **Basket and best seats**: click seats into a basket, or let "Best seats" pick seats side by side near the front and the middle; book them all in one form.
- **Workplaces**: a side panel with the features, who booked a place and its schedule for the day; check-in with automatic release; favorites; repeat bookings; filters for features; search for colleagues by name.
- **States for any time range**: available, yours, partly booked, booked and unavailable, worked out from your bookings with one query per type. Add your own states with `stateUsing()`.
- **Editor**: "What to place" panel, sliders for sections, walls with their length, doors and windows that snap into walls, alignment guides, price categories painted onto sections, undo and redo, versioned saving.
- **Templates and venues**: office, theater, arena, restaurant, parking and blank templates; a page with every venue as a card and a "New venue" button.
- **Usage**: a heat map of the plan, busy days and hours, no-shows and a CSV download.
- **Backgrounds**: PNG, JPG, GIF, WebP, SVG, or a page of a PDF rendered in the browser.
- **Filament inside**: forms, actions, notifications, policies, tenancy, dark mode and translations (English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean and Chinese, simplified and traditional). Keyboard, screen readers and touch are supported.

## Requirements

- PHP 8.3+
- Laravel 12 or 13
- Filament 5.9 or later (Livewire 4)
- SQLite, MySQL 8.0+, MariaDB 10.11+ or PostgreSQL 14+

### Tested on

Before each release, the full test suite runs on PHP 8.3, 8.4 and 8.5 × Laravel 12 and 13 × SQLite, MySQL, MariaDB and PostgreSQL, with each database at its newest and its oldest supported version: 42 combinations in all. A version is released only when every combination passes.
[See the results for each release](https://github.com/qalainau-labs/filament-warp-floor-docs/tree/main/test-runs).

## Installation

> **Warp Floor is a commercial plugin.** A license is required. After purchase you receive credentials for the private Composer repository.

Add the repository and authenticate:

```bash
composer config repositories.qalainau composer https://qalainau.privato.pub/composer
composer config --auth http-basic.qalainau.privato.pub "your-email" "your-license-key"
```

Install the package, run the migrations and publish Filament's assets:

```bash
composer require qalainau/filament-warp-floor
php artisan migrate
php artisan filament:assets
```

The migration creates `warp_floor_plans`, `warp_floor_elements` and `warp_floor_favorites`. Your tables are not changed. To edit the migration, publish it with `php artisan vendor:publish --tag=filament-warp-floor-migrations`. Publish it before you run `php artisan migrate` for the first time: Warp Floor then runs your copy instead of its own. If the tables already exist, change them with a migration of your own instead.

> Run `php artisan filament:assets` again after every update of the package.
>
> Also run `php artisan migrate` after updating: new versions can add columns (for example `owner_type` and `owner_id` on `warp_floor_plans`). Those migrations run from the package even when you published the earlier ones.

### AI coding assistants (Laravel Boost)

Warp Floor ships instructions for AI coding assistants such as Claude Code, Cursor and Codex. If your app uses
[Laravel Boost](https://laravel.com/docs/boost), the assistant learns how to use Warp Floor from them: which classes to
extend, how places are linked to your records, which booking rules are built in, what is easy to get wrong, and how to
test a floor.

- **Guidelines** (`resources/boost/guidelines/core.md`): a short summary that Boost adds to `CLAUDE.md`,
  `AGENTS.md` and the other agent files. It also points the assistant to this README in `vendor/`, so it reads the
  documentation of the version you have installed instead of guessing.
- **Skill** `warp-floor-development` (`resources/boost/skills/`): the steps for adding a floor (including plans and
  places in a seeder), refusing bookings, coloring places, and writing feature and browser tests. The assistant loads
  it when it works on a floor.

Boost does not add guidelines of other vendors' packages on its own. When `php artisan boost:install` asks
"Which third-party AI guidelines/skills would you like to install?", select `qalainau/filament-warp-floor`. To do
it without the question, add the package to `boost.json` and run the command again:

```json
{
    "packages": ["qalainau/filament-warp-floor"]
}
```

```bash
php artisan boost:install --guidelines --skills -n
```

## Usage

### Where to put a floor

Extend `FloorPage` for a full page or `FloorWidget` for a dashboard widget, and implement `floor()`. A widget can show a heading with `protected static ?string $heading = 'Free desks';` and hide the side panel with `->sidePanel(false)`.

A widget can follow the dashboard's filters. Use Filament's `InteractsWithPageFilters` and read `$this->pageFilters` in `floor()`. When a filter changes, the floor reads its settings again and reloads the open plan (or the first plan, if the open one is filtered out):

```php
use Filament\Widgets\Concerns\InteractsWithPageFilters;

class FreeDesks extends FloorWidget
{
    use InteractsWithPageFilters;

    public function floor(Floor $floor): Floor
    {
        return $floor->plans(FloorPlan::query()->where('group', $this->pageFilters['building'] ?? 'Head office'));
    }
}
```

The same happens whenever the component around the floor renders again with different settings (other plans, types or shows). A plan with unsaved changes in the editor is reloaded when the editor closes.

In any other Livewire component, implement `HasFloor`, `HasSchemas` and `HasActions`, use `InteractsWithFloor`, `InteractsWithSchemas` and `InteractsWithActions`, and render `{{ $this->getWarpFloor() }}`. The floor's properties and methods are prefixed with `warpFloor`.

### Plans

A plan is a drawing with elements on it, such as one floor of a building or one hall. Create plans from a [template](#templates), on the [venues page](#venues-and-floors), in the editor, or in code:

```php
use Qalainau\FilamentWarpFloor\Models\FloorPlan;

FloorPlan::create(['name' => '3F', 'group' => 'Head office', 'width' => 1600, 'height' => 1000]);
```

Plans with the same `group` belong to the same venue: a venue picker for the groups and tabs for the plans in a group. Choose which plans a floor shows with `plans()`:

```php
$floor
    ->plans(FloorPlan::query()->where('group', 'Head office'))
    ->initialPlan(fn (): ?int => auth()->user()->home_plan_id)
    ->urlKey('plan')       // the open plan is kept in ?plan=…; false to turn it off
    ->height(600);         // or a CSS length; by default the plan's own proportions, up to the height of the page
```

Opening a floor page with `?edit=1` starts the editor right away (the venues page links there).

#### Linking a plan to one of your records

When a plan belongs to something in your app — one warehouse map per storage location, one floor plan per building — link it with the `owner` morph relation instead of finding it by name (names change) or by `group`. Warp Floor stores the link in `owner_type` and `owner_id` and never reads the record itself.

```php
use App\Models\Location;
use Qalainau\FilamentWarpFloor\Models\FloorPlan;

// when you create the plan
$plan = new FloorPlan(['name' => $location->name, 'group' => 'Warehouses']);
$plan->owner()->associate($location);
$plan->save();

// find the plan of a location
$plan = FloorPlan::query()->whereMorphedTo('owner', $location)->first();

// a page that shows only that location's plans
$floor->plans(FloorPlan::query()->whereMorphedTo('owner', $location));

// read it back
$plan->owner;   // the Location, or null
```

Good to know:

- `owner_id` is a string column, so records with UUID or ULID keys work too. If you use `Relation::enforceMorphMap()`, the alias is stored, as with any morph relation.
- The owner is kept when the plan is renamed, edited in the editor, or filled from a [template](#templates) (applying a template replaces the elements and the `template` column, not the owner).
- A plan added on the floor page with "New floor" gets the owner of the plan that was open, and a floor added on the [venues page](#venues-and-floors) as a copy of another floor gets that floor's owner. So a page narrowed with `whereMorphedTo('owner', …)` still shows the new plan. A blank floor added on the venues page, a new venue, and a plan created while no plan was open have no owner; set it in your own code if you need one.
- Ownership is separate from [tenancy](#tenancy). The floor still shows only the current tenant's plans, so `whereMorphedTo('owner', $location)` never shows a plan of another team, even if it points at the same record.
- Deleting the owner record does not delete its plans. Delete them yourself (for example in a model event), or they stay with an `owner` that returns `null`.

#### Places in code (seeders and tests)

Every thing on a plan is a `FloorElement` row in `warp_floor_elements`. The editor writes these rows, but you can create them yourself, for example in a seeder or in a test. Create them through the plan's `elements()` relation:

```php
use App\Models\Desk;
use App\Models\Room;
use Qalainau\FilamentWarpFloor\Enums\Kind;
use Qalainau\FilamentWarpFloor\Enums\Shape;
use Qalainau\FilamentWarpFloor\Models\FloorPlan;

$plan = FloorPlan::create(['name' => '3F', 'group' => 'Head office', 'width' => 1600, 'height' => 1000]);

// desks linked to your Desk records, 6 in a row
foreach (Desk::orderBy('name')->get() as $i => $desk) {
    $element = $plan->elements()->make([
        'type' => 'desk',                     // the name in ElementType::make('desk')
        'kind' => Kind::Desk,
        'shape' => Shape::Rect,
        'geometry' => ['x' => 100 + ($i % 6) * 90, 'y' => 100 + intdiv($i, 6) * 80, 'w' => 70, 'h' => 44],
        'props' => ['features' => ['monitor']],
    ]);
    $element->bookable()->associate($desk);   // fills bookable_type and bookable_id
    $element->save();
}

// a meeting room for 8, linked to a Room record
$plan->elements()->make([
    'type' => 'room',
    'kind' => Kind::Room,
    'shape' => Shape::Rect,
    'geometry' => ['x' => 900, 'y' => 100, 'w' => 300, 'h' => 200],
    'props' => ['capacity' => 8],
])->bookable()->associate(Room::where('name', 'Ocean')->first())->save();

// a theater seat without a model (booked with BookingSource::element())
$plan->elements()->create([
    'type' => 'seat',
    'kind' => Kind::Seat,
    'shape' => Shape::Point,
    'geometry' => ['x' => 400, 'y' => 700],
    'code' => 'A-1',
    'category' => 'S',                        // a key of the plan's price categories
    'props' => ['row' => 'A', 'number' => 1],
]);

// decoration: no type, no record
$plan->elements()->create([
    'kind' => Kind::Wall,
    'shape' => Shape::Line,
    'geometry' => ['points' => [[20, 20], [1580, 20], [1580, 980], [20, 980], [20, 20]]],
    'props' => ['thickness' => 10],
]);
```

The columns:

- **`type`**: the name of an `ElementType` of the page (`ElementType::make('desk')` → `'desk'`). A place whose `type` matches no element type of the page is drawn gray and cannot be booked. Leave it `null` for decoration (walls, doors, furniture, text).
- **`kind`**: a `Kind` (or its value, `'desk'`). It decides how the element is drawn and which `props` it uses (see [Element types and kinds](#element-types-and-kinds)).
- **`shape`** and **`geometry`**: a `Shape` (or its value) and its coordinates in plan units, from the top left of the plan:
  - `Shape::Point`: `['x' => …, 'y' => …]`, the middle (seats, and desks or bays drawn as a dot);
  - `Shape::Rect`: `['x' => …, 'y' => …, 'w' => …, 'h' => …]`, the top left corner and the size;
  - `Shape::Circle`: `['x' => …, 'y' => …, 'r' => …]`, the middle and the radius (round tables);
  - `Shape::Polygon` and `Shape::Line`: `['points' => [[x, y], …]]` (areas; walls, doors, windows);
  - `Shape::Text`: `['x' => …, 'y' => …]`, the middle of the text.
- **The record**: `$element->bookable()->associate($record)` links the place to a record of the element type's `model()`. It stores `$record->getMorphClass()` in `bookable_type`, which is what Warp Floor looks for, so it also works with `Relation::enforceMorphMap()`. A place of a type with a model but no record is drawn gray until it is linked (in code, or in the editor).
- **`code`**: the name of a place inside the plan, such as a seat number (`'A-1'`) or a desk number. Bookings made with `element()` point at the element's `id`, not at its code.
- **`label`**: the name drawn on the place. Leave it `null` to show the record's title (`titleAttribute()`).
- **`props`**: the settings of the kind: `capacity` for rooms and areas, `chairs` for tables, `features` (a list of [feature](#favorites-features-and-search) keys) for desks, rooms and bays, `row` and `number` for seats, `thickness` for walls, `icon` for furniture (`'plant'`, `'sofa'`, `'printer'`…).
- **`category`**: the key of one of the plan's [price categories](#price-categories), for seats, tables and areas.
- **`rotation`** (degrees, around the middle) and **`z`** (higher is drawn on top) are optional.

Good to know:

- A section created this way has no seats: the seats of a section are elements of their own (with `parent_id` set to the section), made by the editor or a template. In code, create the seats one by one, as above, or fill the plan from a [template](#templates) that has sections.
- To start from a ready-made layout and link its places to your records, apply a template and then link the places by their code. The templates name desks, tables and bays (`A-01`, `T1`…) in `code`:

```php
use Qalainau\FilamentWarpFloor\ElementType;
use Qalainau\FilamentWarpFloor\Templates\OfficeTemplate;

OfficeTemplate::make()->apply($plan, [ElementType::make('desk')->kind(Kind::Desk)]);

foreach (Desk::all() as $desk) {
    $plan->elements()->where('code', $desk->name)->first()?->bookable()->associate($desk)->save();
}
```

- Creating elements in code does not change the plan's `version`. A plan open in the editor at the same time is not warned, so seed plans before people edit them.

### Element types and kinds

An element type says which model can be placed and how it is named. Its **kind** says what it is, and so how it is drawn and which settings the editor shows. Elements without a type are decoration (walls, doors, furniture, text).

```php
use Qalainau\FilamentWarpFloor\Enums\Kind;

ElementType::make('room')
    ->label('Meeting room')
    ->kind(Kind::Room)
    ->model(Room::class)
    ->color('info')                               // a Filament color or any CSS color, used when there is no state
    ->titleAttribute('name')                      // or fn (Room $room): string => …
    ->searchable(['name', 'code'])                // columns for the search box and the editor's list
    ->modifyRecordsQueryUsing(fn (Builder $query): Builder => $query->where('active', true));
```

| Kind | Drawn as | Settings in the editor |
| --- | --- | --- |
| `Seat` | A dot, with its number when zoomed in | Number, price category |
| `Section` | The seats it lays out (see [seat maps](#seat-maps)) | Rows, seats, spacing, curve, rotation, row names, numbering |
| `Desk` | A desk with its chair, and the booker's initials | Number, features |
| `Room` | A glass room with its name and capacity | Capacity, features |
| `Table` | A table with chairs around it | Chairs, price category |
| `Area` | A dashed area with its name and capacity | Capacity, price category |
| `Parking` | A bay, with a bolt when it has an EV charger | Number, features |
| `Wall`, `Door`, `Window` | Thick walls, doors that open, glass | Thickness, which way a door opens |
| `Furniture`, `Text`, `Shape` | Plants, sofas, stairs…, labels, stages and zones | What the furniture is |

When a type has no kind, it follows its shape (`->shape(Shape::Rect)` is a room, a point is a seat). Point sizes are set with `->size(14)`.

`modifyRecordsQueryUsing()` limits which records can be listed, linked and loaded, for example to active ones. In a panel with [tenancy](#tenancy), the records are already limited to the current team.

### The size of place names

Names are drawn in screen pixels, so they stay sharp when you zoom. By default they are at most 12–13px, get smaller with the place, are cut with "…" when they do not fit, and are hidden when the place is small on screen. That suits rooms and desks, but on a warehouse map with codes like `A-05-3`, the codes are what people need to read. `labelSize()` and `labelFit()` change this for the whole floor or for one element type:

```php
use Qalainau\FilamentWarpFloor\Enums\LabelFit;

public function floor(Floor $floor): Floor
{
    return $floor
        ->labelSize(min: 9)                          // every type: never smaller than 9px
        ->elementTypes([
            ElementType::make('rack')
                ->kind(Kind::Room)
                ->model(Rack::class)
                ->titleAttribute('code')
                ->labelSize(min: 11, max: 22)        // rack codes: 11px to 22px
                ->labelFit(LabelFit::Shrink),         // show the whole code, smaller, instead of "A-0…"
            ElementType::make('desk')->kind(Kind::Desk), // 9px minimum from the floor, cut with "…"
        ]);
}
```

- **`labelSize(?int $min = null, ?int $max = null)`** — on `Floor` (every type) and on `ElementType` (one type; what it leaves `null` comes from the floor). Both are screen pixels and at least 1, and `$min` may not be larger than `$max`.
  - **`$max`**: names grow up to this size as far as the place's height allows (about 70% of its height when it shows only its name). Without it, the default sizes are kept.
  - **`$min`**: names are never drawn smaller than this, also when you zoom out. Where the default would hide a name because the place is narrow, it is drawn as long as the place is at least `$min` pixels high. When the place gets lower than `$min` on screen, the name is hidden, and it comes back when you zoom in.
- **`labelFit(LabelFit|string|null $fit)`** — what to do when a name is wider than its place: `LabelFit::Truncate` (`'truncate'`, the default) keeps the size and ends the name with "…" (see the note on shared prefixes below); `LabelFit::Shrink` (`'shrink'`) makes it smaller until all of it fits. On its own, `labelFit()` keeps the default sizes.
  - With `LabelFit::Shrink`, all names of one element type that are in view are drawn at **the same size**: the size the widest of them needs. So `11`, `07` and `120` on racks of the same width look the same, instead of `120` being smaller than its neighbours.
  - If one of them would have to be smaller than `$min` (6px without `$min`), the names of that type are all hidden at this zoom, and all come back together when you zoom in. A name is never cut in half, and never shown for only some places of a type (that looked like a bug: narrow names such as `11` stayed while `07` disappeared). Each type is measured on its own, so a long dock name does not hide the rack numbers.
- **Shared prefixes are dropped when a name does not fit.** When every place of one type on a plan starts with the same words — desks `3F B-01`, `3F B-02`, `3F C-01` … all start with `3F ` — a name that is too wide is drawn without them (`B-02`), instead of being cut to `3F B-…`, which hides the part that tells the desks apart. The plan's tab already says which floor it is. Names that fit are drawn in full; the hover label, the side panel, badges and lists always use the full name. Names with no shared words (or a type with a single place) are cut with "…" as before. `LabelFit::Shrink` is not affected.

Things to know:

- Nothing changes until you call one of them: plans look exactly as before.
- It applies to the names inside places: rooms, areas, desks, tables, parking bays, shapes, furniture, seat numbers and places without a kind. Text elements keep their own font size, and section and row names are not affected.
- Rooms and areas still show their capacity under the name only when they are tall enough; a larger name leaves less room for it.
- To read codes on a large plan, `$min` is usually the setting you want, together with `LabelFit::Shrink` for long codes. Very small places on a zoomed-out plan still hide their names, because a name larger than its place would cover the neighbouring places.
- When names are hidden, see [Place names do not show](#place-names-do-not-show). While `APP_DEBUG` is true, the browser console also says which type's names are hidden and why.

#### A short name on the plan

On a warehouse map, the full code of a rack (`F-07`) is what the side panel, the tooltip, search and screen readers should say, but inside a 20-pixel rack only `07` fits, and the aisle is already clear from where the rack is. `canvasLabel()` draws a shorter text on the plan only:

```php
use Qalainau\FilamentWarpFloor\Models\FloorElement;

ElementType::make('rack')
    ->kind(Kind::Room)
    ->model(Rack::class)
    ->titleAttribute('code')                                   // "F-07": panel, tooltip, search, screen readers
    ->canvasLabel(fn (FloorElement $element, ?Rack $record): ?string => $record?->number) // "07": inside the rack on the plan
    ->labelSize(min: 9, max: 14)
    ->labelFit(LabelFit::Shrink);
```

- **`canvasLabel(?Closure $callback)`** — the text drawn inside the place on the plan. The closure receives the place as `$element` (a `FloorElement`, with its `code` and `label`) and the linked record as `$record` (or by its model class). Return `null` or `''` to draw the usual name for that place.
- Everything else keeps the full name: the side panel's heading, the tooltip, the search, the list for screen readers (`.fi-warp-flr-a11y`) and `label` in `placesOnScreen()` (which also returns the short text as `canvasLabel`).
- A closure that type-hints the record without `?` (`fn (Rack $record) => ...`) is not called for places without a linked record; they show their usual name.
- The editor draws the full name, so a name you change there shows at once.
- It runs once per place when the plan is loaded, so keep it to attributes of the element and the record (no queries per place).

### Choosing a place in a form

`FloorPicker` is a Filament field. It uses the same plan renderer, with zoom and pan, selected-place badges and no editor. Its state is a single value, or an array with `multiple()`.

```php
use Filament\Schemas\Components\Utilities\Get;
use Qalainau\FilamentWarpFloor\Forms\FloorPicker;
use Qalainau\FilamentWarpFloor\Models\FloorPlan;
use Qalainau\FilamentWarpFloor\Floor;
use Qalainau\FilamentWarpFloor\Window;

FloorPicker::make('desk_id')
    ->plan(fn (): ?FloorPlan => FloorPlan::where('name', '4F')->first())
    // Or ->plans([$fourthFloor, $fifthFloor]) to switch between plans.
    ->types(['desk'])
    ->multiple()
    ->maxItems(4)
    ->value('record')
    ->states(fn (Get $get): ?Window => Window::between($get('starts_at'), $get('ends_at')))
    ->floor(fn (Floor $floor): Floor => $floor->elementTypes([
        ElementType::make('desk')->model(Desk::class)->titleAttribute('name')
            ->bookings(BookingSource::make(Reservation::class)->resource('desk_id')),
    ]));
```

- `plan()` accepts a `FloorPlan`, its ID or a closure. `plans()` accepts an array of plans or IDs, or a closure returning it. Only the current tenant's visible plans are offered and accepted.
- `types()` accepts element type names or kind keys. By default, every reservable type in the configured `Floor` is eligible.
- `multiple()` returns an array; without it the value is scalar. `maxItems()` limits the array on both client and server.
- `value('record')` (default) returns the linked model's key; `value('element')` returns the `FloorElement` ID; `value('code')` returns its code. Use `element` or `code` for places without models. Codes should uniquely identify places across the offered plans.
- `states()` optionally returns a `Window` for availability checks. Make the start/end fields `live()` to refresh the diagram when their values change. Booked, partly booked, unavailable and other people's held places cannot be selected. Validation rechecks the window when the form is submitted.
- `floor()` configures element types, booking sources, availability and optional `holdSeats()` as on a floor page. Unavailable records remain unselectable even without `states()`. Without a window, existing bookings do not restrict selection.
- When `states()` returns a window, a legend under the plan shows what the colors mean, with the same swatches as the floor page and how many of the offered places are in each state (for example *Available 28 · Booked 23 · Unavailable 1*), and, once a place is picked, how a chosen place looks. Without a window there is no legend.
- In "Or choose from a list", a place that cannot be picked is greyed out and says why after its name (*3F A-01 · Booked*), so the reason can be read on a phone too. The full reason stays in the button's tooltip.
- The plan is 22rem tall by default. For a large plan whose place names get cut off (`3F A…`), give it more room with the floor's `height()`: `->floor(fn (Floor $floor): Floor => $floor->height(600)->elementTypes([...]))` (pixels, or a CSS length such as `'32rem'`). People can also zoom with the + and − buttons, the mouse wheel or two fingers.

Apply normal field rules such as `required()` as needed. The field validates the submitted values; your resource or form saves them to your own model or relationship.

### Bookings and states

`bookings()` tells Warp Floor where the bookings of a type are. The booking points at the place in one of three ways:

```php
BookingSource::make(ParkingBooking::class)->resource('parking_spot_id');   // a foreign key to the place's model
BookingSource::make(Reservation::class)->morph('bookable');               // a morph relation to the place's model
BookingSource::make(Ticket::class)->element('floor_element_id');          // the element on the plan (places without a model, like theater seats)

BookingSource::make(Reservation::class)
    ->morph('bookable')
    ->start('starts_at')                         // the default
    ->end('ends_at')                             // the default
    ->modifyQueryUsing(fn (Builder $query): Builder => $query->where('status', '!=', 'cancelled'))
    ->title(fn (Reservation $reservation): string => $reservation->title);   // shown in tooltips and the day schedule
```

For the day, time range or show on screen, each place is **available** (no booking), **yours** (a booking of the signed-in user, see [`owner()`](#who-booked-it)), **partly booked** (bookings cover part of the range), **booked** (bookings cover all of it) or **unavailable** (`unavailableWhen()` is true). A booking that ends when the range starts does not count. Pass several sources to read bookings from more than one table.

Change the states with `stateUsing()`, which receives the record, its bookings in the range and the range. Return a state name, or `null` for the default:

```php
use Illuminate\Database\Eloquent\Collection;
use Qalainau\FilamentWarpFloor\State;
use Qalainau\FilamentWarpFloor\Window;

$floor
    ->states([
        State::make('cleaning')->label('Being cleaned')->color('warning'),
        State::make(State::Booked)->label('Taken'),            // relabel a default state
    ])
    ->elementTypes([
        ElementType::make('desk')
            ->model(Desk::class)
            ->bookings($reservations)
            ->stateUsing(fn (Desk $record, Collection $bookings, Window $window): ?string => $record->needs_cleaning ? 'cleaning' : null),
    ]);
```

`stateUsing()` also works without bookings, for example to color warehouse shelves by stock level.

The callbacks of an element type (`unavailableWhen()`, `stateUsing()`, `statesUsing()`, `tooltipUsing()` and
`modifyRecordsQueryUsing()`) receive their arguments by name: `$record`, `$records`, `$bookings`, `$window` and `$query`.
The record, the range and the query are also passed by their type, so `fn (Desk $desk)` and `fn (Window $range)` work
too. Other classes are made by Laravel's container. An argument that can be given neither way (an untyped `$desk`, a
model of another class, or a collection with another name) throws an exception that lists the names it can pass.

#### One booking, several places

Use a `BelongsToMany` or `MorphToMany` relationship on your booking model. Its related model is the place model (`Desk`, `Table`, …), or `FloorElement` for places without their own model:

```php
ElementType::make('table')->model(Table::class)->bookings(
    BookingSource::make(Reservation::class)
        ->places('tables', max: 6) // default maximum: 10
        ->owner('user_id')->person('guest_name')
        ->schema([
            TextInput::make('guest_name')->required(),
            DateTimePicker::make('starts_at')->required(),
            DateTimePicker::make('ends_at')->required()->after('starts_at'),
        ]),
);
```

For a relationship to `FloorElement`, leave out `model()` on the element type. Provide the booking table and pivot migration in your app; Floor does not create booking tables.

Click a place, then Shift-click further places. On a phone, tap **Add another place** before tapping the next one. The side panel lists the selection; **Book 3 places together** opens one form. All places must share the same booking model and relationship. One transaction validates every place's time, availability, overlap, `onePerPerson()` and policy, then creates one booking and attaches all places. A rejected place is named, and no booking or pivot row is saved. Submitted element IDs are checked against the page's plans, tenant, type and maximum; duplicate IDs are refused.

The booking contributes to the state, person, schedule, Who's in and usage of every related place. With `manageBookings()`, a booking occupying several places offers **Cancel** only; it cannot be moved. Cancel deletes the booking and detaches its places. The existing `resource()`, `morph()` and `element()` APIs keep their single-place behavior.

#### Working out the states of all places at once

`stateUsing()` is called once per place. When a state comes from a total — stock on hand against a reorder point, open orders per rack — that means one query per place, or a cache of your own. `statesUsing()` is called **once per type** with all the records on the plan, and returns their states keyed by the record's key:

```php
use Illuminate\Database\Eloquent\Collection;
use Illuminate\Support\Collection as SupportCollection;
use Qalainau\FilamentWarpFloor\Window;

ElementType::make('rack')
    ->model(Rack::class)
    ->statesUsing(function (Collection $records, SupportCollection $bookings, Window $window): array {
        // one query for every rack on the plan
        $stock = Stock::query()
            ->whereIn('rack_id', $records->modelKeys())
            ->selectRaw('rack_id, sum(quantity) as quantity, sum(reorder_point) as reorder_point')
            ->groupBy('rack_id')
            ->get()
            ->keyBy('rack_id');

        return $records->mapWithKeys(fn (Rack $rack): array => [
            $rack->id => match (true) {
                ! $stock->has($rack->id) => 'empty',
                $stock[$rack->id]->quantity <= $stock[$rack->id]->reorder_point => 'reorder',
                default => null,   // decide the usual way
            },
        ])->all();
    });
```

- **`$records`** — the records linked to places of this type on the plan, each once. For the tooltip and the side panel of one place it holds only that place's record, so keep the query keyed by `$records`, not by everything in the table.
- **`$bookings`** — the bookings in the time range, keyed by the record's key (an empty collection for records without bookings). **`$window`** — the time range on screen. Ask only for the arguments you need, by name.
- **The return value** — an array (or a collection) of record key ⇒ state name. A record that is missing from it or whose state is `null` is decided the usual way: `stateUsing()` first, then `unavailableWhen()`, then the bookings. Keys of records that are not in `$records` are ignored.
- **Order** — `statesUsing()` wins over `stateUsing()` when a type has both, so you can move the common cases to one query and keep `stateUsing()` for the rest.
- **Fresh values** — it runs again every time the floor reads the states: when the page opens, when another plan or day is picked, after a booking, a record action or a save, and when polling. Warp Floor keeps nothing between those calls, so a changed stock level shows on the next refresh.
- It needs `model()`; places that are not linked to a record keep the default states.

There is no `tooltipsUsing()`: the tooltip is fetched for one place when the pointer rests on it, so `tooltipUsing()` already runs once per request.

Above the plan, people pick **the day**: a strip of the next seven days (today first, ◀ ▶ for other weeks) and a calendar for days further ahead. The plan then shows each place for that whole day — free, partly booked or booked within business hours — which is what someone booking a desk or a parking bay wants to know. It appears on plans that have at least one place of a type with bookings, when there are no [shows](#shows). A plan with only places without bookings — a warehouse colored by stock next to your office floors — shows no day strip, and switching back to an office floor brings the strip back with the day you picked. `timePicker()` decides it for every plan instead: `->timePicker()` shows the strip on all plans (for example when your own `stateUsing()` depends on the day), `->timePicker(false)` hides it everywhere:

```php
$floor
    ->timezone('Europe/Berlin')            // defaults to Filament's display time zone
    ->businessHours('08:00', '19:00')      // the day shown on the plan, and the hours measured on the usage page
    ->timePicker(false)                    // hide it (the plan then shows right now)
    ->poll('30s');                         // re-read the states while the page is visible
```

When the time of day matters — a restaurant where a table is free at 18:00 but not at 19:30 — use `hourly()`. People then choose between **Now** (for walk-ins) and **Choose a time**: a date, a start and an end, offered within business hours. Choosing a time starts at the next half hour for the length you give, and moving the start keeps the length:

```php
$floor
    ->hourly(length: 120)                  // a table is booked for two hours
    ->businessHours('11:00', '23:00');
```

The chosen day is kept in the URL (`?date=2026-11-03`), so a reload or a shared link shows the same day.

Times in the picker are wall-clock times in that time zone, also on the days the clocks change: 09:00–18:00 on the last Sunday of March in Berlin is 09:00–18:00 local time. "Today" follows the time zone too, so a page left open overnight moves on to the new day.

While the page is visible, polling also notices when someone else saved the plan in the editor and reloads it, keeping the basket, the filters and the side panel. When someone deleted the open plan, the floor opens another one.

### Booking form

When a source has a `schema()`, booking a place opens a Filament create action for the booking model. The place and the time range are filled in; when the form has fields for the start and end columns, they are filled too and the user can change them.

```php
BookingSource::make(Reservation::class)
    ->morph('bookable')
    ->schema([
        TextInput::make('title')->required(),
        DateTimePicker::make('starts_at')->seconds(false)->required(),
        DateTimePicker::make('ends_at')->seconds(false)->after('starts_at')->required(),
    ])
    ->allowOverlap();       // let several bookings share a place (by default, overlaps are refused)
```

Before saving, the booking is checked: a valid time, `unavailableWhen()`, no overlapping booking of the same place, and enough room in a [standing area](#standing-areas). The booking model's policy (`create`) decides who can book, when there is one. In "now" mode, the booking starts at the current half hour and lasts an hour.

On a floor booked by the day, "Book" fills in the whole day (business hours), which suits desks and parking bays. Things booked for an hour or so, like meeting rooms, get a `bookingLength()`: the form then starts at the first free slot of that length on the chosen day (from the next half hour when the day is today):

```php
ElementType::make('room')->kind(Kind::Room)->model(Room::class)->bookingLength(60)->bookings(...);
```

`onePerPerson()` lets a person hold one booking of the source at a time — one desk in the morning, not two. The person is read from the `owner()` column (from the form when it has that field, or the signed-in user). A second booking at the same time is refused with the place they already have ("You already have 4F K-02 at that time."), and [repeat bookings](#repeat-bookings) skip those dates:

```php
BookingSource::make(Reservation::class)->morph('bookable')->owner('user_id')->onePerPerson();
```

`people()` names the column for how many people a booking is for (a restaurant's party size). When the plan is [filtered by number of people](#favorites-features-and-search), the form starts with that number. Unlike `quantity()`, it does not use up a capacity.

When a check fails (for example, someone else booked the place a moment ago), the form stays open with a notification and the plan reads the states again, so the place no longer looks free. After a booking, every floor on the page reads its states again, not just the one that was booked from. A model event that stops the save (`creating` returning `false`) is reported: the basket then books none of its seats, a repeat counts that date as skipped, and a check-in says it did not work.

## Venues

### Seat maps

![An arena: stand blocks around a standing floor, filtered by price category](https://raw.githubusercontent.com/qalainau-labs/filament-warp-floor-docs/main/art/arena.png)

A **section** is a block of seats laid out from a few settings. Its position is the middle of its first row; rows go down from there, and with a curve they bend around a point above (the stage). In the editor, click a section and drag the sliders; the seats move as you drag.

| Setting | Meaning |
| --- | --- |
| Rows, seats per row | How many |
| Seat spacing, row spacing | In plan units |
| Curve | 0 for straight rows, 100 for rows bent into a third of a circle |
| Rotation | Around the middle of the first row |
| Row names | `A, B, C` (I and O are skipped) or `1, 2, 3`, starting at "First row" |
| Seat numbers | From the left, from the right, or from the middle out (right first), starting at "First number" |

Each seat is an element of its own, with a number (`code`, such as `C D-14`: the section's code, the row and the seat number), a row and a number. When you change a section, seats that stay in the same place keep their identity, so bookings stay attached. Deleting a section deletes its seats; copying it copies them.

Seats need no model: give the seat type bookings through `element()` and every seat on the plan can be booked.

```php
ElementType::make('seat')
    ->kind(Kind::Seat)
    ->bookings(BookingSource::make(Ticket::class)->element('floor_element_id')->schema([...]));
```

Single seats (a bar counter, a box) can be placed one by one with the Seat tool.

#### View from the seat

Help visitors judge their view of the stage before choosing a seat. In the editor, select a section or seat and enter an image URL under **View from here** (`props.view`). A section image applies to its seats; a seat image takes priority:

```php
$section->update(['props' => [...($section->props ?? []), 'view' => '/images/stalls.jpg']]);
$seat->update(['props' => [...($seat->props ?? []), 'view' => '/images/A-12.jpg']]);

ElementType::make('seat')->viewImage(
    fn (FloorElement $element): ?string => $element->code === 'A-12' ? '/images/custom.jpg' : null,
);
```

A non-null callback URL takes priority over props. Seat tooltips show a small photo; basket rows show a thumbnail that opens **View from :seat**. Only HTTP(S) URLs and relative paths are accepted, including on editor saves; data URLs, protocol-relative URLs and script URLs are discarded. Images are used as `img` sources, never HTML. No image is shown unless configured. Choose photos representative of the actual seat; the plugin does not host or upload them.

### Shows

`sessions()` replaces the time picker with buttons for the shows. Bookings inside a show's start and end belong to that show. The first show is open when the page loads.

`between()` takes dates or text. Text such as `'2026-11-03 19:00'` is read in the floor's time zone (`timezone()`, by default Filament's display time zone), like the time picker. Dates and Carbon instances are used as the moment they stand for.

```php
use Qalainau\FilamentWarpFloor\Session;

$floor->sessions(fn (): array => Show::upcoming()->map(
    fn (Show $show): Session => Session::make((string) $show->id)
        ->label($show->starts_at->format('D j M, H:i'))
        ->between($show->starts_at, $show->ends_at),
)->all());
```

### Price categories

A plan with price categories is sold like a theater: seats are painted in their category's color, gray when sold, and the toolbar shows a chip per category with its price and the seats left. Click chips to show only some categories.

Categories belong to the plan. Add them in the editor (with nothing selected, under "Price categories"), or set them in code. Assign them to a section or a seat in the inspector, or with the "Paint a price category" tool: click a section to paint all its seats, Shift-click to paint one seat.

```php
$plan->update(['categories' => [
    ['key' => 'S', 'name' => 'Premium', 'color' => '#6d28d9', 'price' => '$120'],
    ['key' => 'A', 'name' => 'Standard', 'color' => '#ea580c', 'price' => '$85'],
]]);
```

`price` is shown as written. When every price in the basket has digits in it, the basket also shows the total, written like the first price.

#### Prices per show

Use the same plan for shows with different prices. Set only the category keys that change:

```php
$floor->sessions([
    Session::make('mat')->between('2026-12-03 14:00', '2026-12-03 17:00')
        ->prices(['S' => '$90', 'A' => '$60']),
    Session::make('eve')->between('2026-12-03 18:00', '2026-12-03 21:00')
        ->prices(['S' => '$120']),
]);

$floor->priceUsing(fn (array $category, ?Session $session): ?string =>
    $session?->getKey() === 'mat' && $category['key'] === 'B' ? '$40' : null);
```

The callback receives the original plan category and the selected session (null without shows). A non-null result wins; otherwise the session override wins, then the plan price. Unlisted keys keep the plan price. Chips, basket rows, numeric totals and tooltips refresh with the selected show. The editor continues to edit the original plan prices. With neither option the existing prices remain unchanged.

Prices are **display only**: `BookingSource` has no dedicated price field or price injection hook. Set and validate any charge or stored amount in your own booking model/application; do not trust a displayed basket total as a payment amount. The existing total rule still applies: every basket price must contain digits.

### The basket

On a plan with price categories, clicking a free seat puts it in the basket on the right instead of opening a form. In the "Best seats" box above the basket, choose how many seats you want and press "Pick 3 seats": it takes that many seats, side by side in one row, in the first category (or the categories you filtered), preferring rows near the front and the middle of a row, and puts them in the basket in place of the seats there. "Book 3 seats" at the bottom opens one form for all of them: the form of the seat type's booking source, saved once per seat. If someone took a seat in the meantime, nothing is booked and the taken seats are named.

The basket holds up to 50 seats. For a page where people buy their own tickets, set a lower limit; the basket says so, "Best seats" asks for no more, and a click on one seat too many shows a notice instead:

```php
$floor->basketLimit(6);    // up to 6 seats per booking
```

#### No single empty seats

To avoid unsellable single seats between bookings or at row ends, opt in:

```php
$floor->noSingleSeatGaps(); // ->noSingleSeatGaps(false) turns it off
```

Within each section and row, reservations, active holds and basket seats count as occupied. Best seats skips runs that would create a single empty seat; if none fit it shows the existing unavailable notice. Manual selection is checked when **Book N seats** is pressed, and checked again on the server before anything is booked. Selecting all remaining seats is allowed. Different sections across an aisle are separate rows. Existing isolated seats elsewhere do not prevent a selection that creates no new isolated seat.

The rule uses `props.row` and `props.slot` (physical seat order), falling back to `props.number` for individually placed seats. It is disabled by default and does not change how holds are acquired or expire. A basket can temporarily contain an invalid choice while visitors finish selecting seats; checkout enforces the rule.

#### Holding seats

For ticket sales with a payment step, enable temporary holds so another buyer cannot choose the same seat while the booking form is open:

```php
$floor->holdSeats(10);
```

Adding a seat to the basket creates a server-side hold. Other buyers see **Being chosen** and cannot add it. Removing a seat or clearing the basket releases it. The countdown starts with the first seat; adding more seats does not extend it. At zero the basket is cleared and the buyer is asked to choose again. The server checks holds again at checkout and refuses the entire booking if another buyer holds a chosen seat. Successful booking releases the buyer's holds for that plan and show. An expired own hold does not prevent booking a seat that is still free.

Run `php artisan migrate` before enabling this option to create `warp_floor_holds`. The bundled migration is `update_warp_floor_holds_table` (the add_warp_floor_holds_table migration uses the existing `update_` naming convention so unpublished migrations run after `create_warp_floor_tables`). No existing migration changes. Applications that omit `holdSeats()` never read the holds table.

Holds belong to the signed-in user's morph type and key, or, for guests, to a random key the plugin keeps in the Laravel session. A guest who signs in during checkout keeps their seats: Laravel gives the session a new ID when someone signs in, but the session's data (and so the key) stays. Signing out ends the session, and with it the guest's claim; the seats free up when the countdown ends. Each show has its own holds; without `sessions()`, the selected start and end define the key. Expired holds are ignored on reads and deleted when a new hold is created, so no scheduler is needed. The server also enforces `basketLimit()`.

### Standing areas

An `Area` with a capacity can be sold by headcount. Give the source a `quantity()` column and allow overlaps; the area stays available until the quantities of its bookings reach its capacity, and a booking for more places than are left is refused.

```php
ElementType::make('standing')
    ->kind(Kind::Area)
    ->bookings(
        BookingSource::make(Ticket::class)
            ->element('floor_element_id')
            ->quantity('quantity')
            ->allowOverlap()
            ->schema([TextInput::make('quantity')->integer()->minValue(1)->required(), ...]),
    );
```

On a seat map, clicking a standing area opens the booking form directly. The area shows how many places are left and, with an `owner()` column, how many tickets the signed-in person holds ("You have 3 tickets"); it does not turn wholly "yours", and other buyers' names are never sent for it.

### The box office

A ticket buyer and the box office look at the same seat map, but want different things: the buyer picks a few free seats, the box office also needs to see who bought a sold seat and to change it. Make two pages over the same plans. On the box office page, `manageBookings()` lets a click on a sold seat open the panel with the booking: who bought it, for when, and **Move** and **Cancel**.

```php
// For the people buying tickets
class Tickets extends FloorPage
{
    public function floor(Floor $floor): Floor
    {
        return $floor->elementTypes([...])->sessions(...)->basketLimit(6);
    }
}

// For the staff at the box office
class BoxOffice extends FloorPage
{
    public function floor(Floor $floor): Floor
    {
        return $floor->elementTypes([...])->sessions(...)->manageBookings();
    }
}
```

**Move** asks you to click the new seat (Escape stops); the booking keeps its show and everything else, and a seat that is taken, unavailable or too small is refused with the reason. **Cancel** asks once more, then deletes the booking. The booking model's policy decides too, when there is one: `update` for moving, `delete` for cancelling.

On the box office, a form that books for someone else usually picks the customer. When the booking source has an `owner()` column and the form leaves it empty, it is filled with the signed-in user, so on the buyer's page the form need not ask who the booking is for.

## Workplaces

### The side panel

On plans without price categories, clicking a place opens a panel on the right with its kind, name and where it is, its capacity and features, who has booked it, its schedule for the chosen day ("Schedule · Tomorrow") as a bar and a list, and buttons to book it ("Book for tomorrow", or "Book 19:00–21:00" on an [hourly](#bookings-and-states) floor), check in and run its [record actions](#menus-and-tooltips). Add your own content to it with [`panelSchema()`](#your-own-content-in-the-side-panel). A place that is booked for the whole chosen time has no "Book" button, and on a day that is only partly booked the panel lists who has it when instead of naming one person. On narrow screens the panel moves below the plan.

**Book a free time from the schedule.** Click a free (green) part of the schedule bar and the booking form opens for that time: from the half hour you clicked, for the type's `bookingLength()` (a room's hour), or up to the next booking when the type has none (a desk for the rest of the day). On an [hourly](#bookings-and-states) floor it is the `hourly()` length. A booked part or a time that has passed says so instead.

### Who's in

`whoIsIn()` lists, while no place is selected, everyone with a booking on the chosen day (or time) on any floor of the page, with their places and times: "Who's in · Tomorrow (21)". Clicking a person opens their floor and selects their place. It needs `person()` on the booking source.

```php
$floor->whoIsIn();
```

### Team areas

`neighborhood()` puts places in team areas ("Sales", "Design"). An "Area" filter then appears above the plan and fades out the places of other areas (places of types without areas, like meeting rooms, stay as they are). `myNeighborhood()` names the signed-in user's area: it comes first in the filter as "Sales (your team)". The side panel shows the area of a place, and with an area chosen, "Who's in" lists only the people sitting there.

```php
$floor
    ->myNeighborhood(fn (): ?string => auth()->user()?->team)
    ->elementTypes([
        ElementType::make('desk')
            ->model(Desk::class)
            ->neighborhood('team')   // an attribute of the record, or fn (?Model $record, FloorElement $element): ?string
            ->bookings(...),
    ]);
```

### Who booked it

`person()` names the person behind a booking. Desks and seats then show the person's initials (or photo) in a colored circle, the side panel shows the name, and the search box finds the person on the plan.

```php
BookingSource::make(Reservation::class)
    ->morph('bookable')
    ->person(fn (Reservation $reservation): array => [
        'name' => $reservation->user->name,
        'avatar' => $reservation->user->avatar_url,   // optional
    ])
    ->owner('user_id');    // bookings of the signed-in user are shown as "Yours" in the primary color
```

`person()` also takes an attribute name (`->person('guest_name')`). With `owner()`, the bar above the plan lists the signed-in user's **upcoming bookings**: the next 14 days on every floor of the page, up to eight, each with its day ("Today", "Tomorrow", "Thu 23 Oct"), time and place. Clicking one opens that day and floor and selects the place. On a seat map with shows it lists the user's tickets for the show on screen instead.

### Check-in

`checkIn()` names the column that records when someone arrived. The signed-in user can check in from the bar above the plan or the side panel, on the day of the booking from 15 minutes before the start. With `releaseAfter()`, a booking that nobody checked in to is treated as free that many minutes after it started, so desks are not held by people who did not come.

```php
BookingSource::make(Reservation::class)
    ->morph('bookable')
    ->owner('user_id')
    ->checkIn('checked_in_at')
    ->releaseAfter(30);
```

- `releaseAfter()` needs `checkIn()`: without the column there is nothing to tell who came, so Warp Floor throws an exception that says so instead of never freeing a desk.
- No scheduled job is needed to free the desk: a booking nobody checked in to stops counting the moment the time has passed, for the states, the overlap check and new bookings. The `warp-floor:release-notices` command below only sends the emails and events.
- A booking made for a time that has already started (booking a desk at 10:30 for the whole day) is checked in at once (`checked_in_at` is set to now), because the person is there. Otherwise it would be released the moment it is saved. In a test, the `checked_in_at` of such a booking is not `null`.

The usage page counts bookings that were never checked in to as no-shows.

**QR codes on the desks.** `checkInCodes()` adds "Print check-in QR codes" to the "Print or save" menu: a sheet with one code per place that has check-in, named like the plan ("A-03"), to cut out and stick on the desks. Scanning a code opens the page on that place and checks the signed-in user in to their booking there, or says that they have none right now (they can book it from the panel if it is free). Without arguments it is offered to people who can edit the plan; pass a closure to decide.

```php
$floor->checkInCodes();                                       // or ->checkInCodes(fn (): bool => auth()->user()->isOfficeManager())
```

The codes point at the page itself with `?plan=…&element=…&check-in=1`, so they keep working when the plan is edited. The same link without `check-in=1` just opens the page on that place.

**When a booking is freed.** `releaseNotices()` emails the person whose booking was freed because they did not check in (the `owner()` column, read as a user of your `auth.providers.users.model` that uses `Notifiable`). The `BookingReleased` event is fired either way. Run the command every few minutes with the pages that show the floor:

```php
// routes/console.php
Schedule::command('warp-floor:release-notices', [Office::class])->everyFiveMinutes();
```

Each booking is noticed once (`--every=5` tells the command how often it runs; it looks back twice that long).

### Favorites, features and search

Signed-in users can star places in the side panel; "Favorites" above the plan shows only those. Favorites are kept per user in `warp_floor_favorites`.

Features are a list of keys on each element (`window`, `monitor`, `standing`, `quiet`, `screen`, `video`, `ev`, `wheelchair`), set with checkboxes in the editor. A chip appears above the plan for each feature the plan uses, with "Free only". Add or rename features:

```php
$floor->features(['dual_screen' => 'Two screens', 'window' => 'By the window']);
```

When the plan has places of different sizes (meeting rooms by capacity, tables by chairs), a "Number of people" chip appears: "4+ people" fades out every place that is too small, so a host or someone booking a room sees at once where a group fits. With `people('attendees')` on the booking source, that number is filled into the form, and a booking for more people than the place's capacity or chairs is refused ("This place fits only 8 people").

Every entry of the legend is a button too: clicking "Available" (or your own state, such as "Running low" on a warehouse) fades out every other place. Click it again to show all.

The search box finds places by their name or the searchable columns of their record on every plan, and people by name on the open plan (its hint says so when a source has `person()`).

### Repeat bookings

`repeatable()` adds "Repeat" (every day, every weekday, every week, or on chosen days of the week such as Tuesday and Thursday) and "Repeat until" to the booking form. With "On days of the week", the day of the booking is chosen at first. After the first booking is saved, the copies are made; dates that are already taken are skipped and counted in the notification. Copies go up to a year ahead. Days are counted in the floor's time zone, so a booking at 09:00 stays at 09:00 after the clocks change.

```php
BookingSource::make(Reservation::class)->morph('bookable')->repeatable()->schema([...]);
```

### Moving and cancelling bookings

`manageBookings()` adds **Move** (then click the new place) and **Cancel** to the rows of the day's schedule in the side panel; on a seat map, clicking a sold seat shows its booking with the same buttons. Cancel asks once more in the row ("Cancel this booking? Yes, cancel / Keep it") instead of a browser dialog. Pass a closure to decide per booking; it receives the booking as `$booking` and the place's record as `$record`. For example, people may change only their own bookings, and the front desk all of them:

```php
$floor->manageBookings(fn (Reservation $booking): bool => $booking->user_id === auth()->id());
```

A move keeps the booking's time and checks the new place like a new booking: free, not unavailable, with room. With `people()`, a party does not fit a place with fewer chairs or a lower capacity (a party of 6 cannot move to a table with 4 chairs). The booking model's policy (`update`, `delete`) decides too, when there is one.

A booking can only be moved to a place of the same element type. To refuse more of those places, give the booking source `canMoveTo()`. It receives the booking and the element it would move to, and returns `false` to refuse. For example, a party that needs step-free access may move only to a table that has it:

```php
use Qalainau\FilamentWarpFloor\Models\FloorElement;

BookingSource::make(TableBooking::class)
    ->resource('table_id')
    ->people('party_size')
    ->canMoveTo(fn (TableBooking $booking, FloorElement $to): bool => ! $booking->needs_step_free || $to->bookable?->is_step_free);
```

- **`canMoveTo(?Closure $callback)`**: `fn (Model $booking, FloorElement $to): bool`. The arguments are passed in this order (not by name), so name them as you like. `$to` is the element on the plan; its record is `$to->bookable` (`null` for places without a model, such as seats). `null` removes the check.
- When it returns `false`, nothing is saved and the side panel says "That one is too small for this booking." (the same words as for too few chairs). It is checked before the new place is checked for overlaps.
- It is only used for moves. New bookings, walk-ins and the waitlist do not call it.
- The chairs and capacity are checked before `canMoveTo()`, so you do not need to compare them yourself. A place without `chairs` or `capacity` takes any number of people.

### Booking rules

When desks or parking bays are scarce, one person can take them all a week in advance. `bookingRules()` limits how many bookings a person may hold, how far ahead they may book and until when they may cancel. Nothing is limited until you call it.

```php
use Illuminate\Contracts\Auth\Authenticatable;

$floor
    ->bookingRules(
        maxPerDay: 1,                 // bookings per person on one day
        maxPerWeek: 3,                // bookings per person in one week (Monday to Sunday)
        maxDaysAhead: 14,             // book up to 14 days ahead (0 = today only)
        cancelUntilHoursBefore: 2,    // no cancelling in the last 2 hours before the start
        exemptWhen: fn (Authenticatable $user): bool => $user->is_admin,   // the front desk is not limited
    )
    ->elementTypes([
        ElementType::make('desk')->model(Desk::class)->bookings(...),
        // A type can change single rules: parking bays two a day, and no limit on how far ahead
        ElementType::make('spot')->model(ParkingSpot::class)->bookingRules(maxPerDay: 2, maxDaysAhead: false)->bookings(...),
    ]);
```

- **Arguments** — all optional. On `ElementType::bookingRules()` an argument you pass replaces the floor's value for that type, one you leave out keeps it, and `false` removes that rule for the type.
- **Who counts as the person** — the booking source's [`owner()`](#who-booked-it) column: the value from the form when the form has that field, otherwise the signed-in user. `maxPerDay` and `maxPerWeek` need `owner()`; on sources without it they are ignored, while `maxDaysAhead` and `cancelUntilHoursBefore` still apply.
- **What is counted** — the person's bookings of the same element type (one desk and one parking bay a day are counted separately), through the source's query, so `modifyQueryUsing()`, the tenant and released bookings are respected. Days and weeks follow the floor's [time zone](#bookings-and-states) and the day a booking starts.
- **Where it is checked** — the booking form, booking several places, the basket (no seat is booked when one would break a rule), [repeat bookings](#repeat-bookings) (dates that break a rule are skipped and counted as skipped) and the [place picker](#choosing-a-place-in-a-form). The reason is shown in the notification: "You can have 1 booking per day, and you already have one for Thu 23 Oct."
- **Cancelling** — after the deadline, **Cancel** disappears from the side panel and the upcoming bookings, and a cancel sent anyway is refused with "Bookings can't be cancelled less than 2 hours before they start."
- **Not checked** — moving a booking (its day and the count do not change) and [walk-ins](#restaurants-walk-ins-and-the-waitlist), which staff seat at the door.
- `exemptWhen` receives the signed-in user. Someone it returns `true` for is not limited by any of the rules.

### Time between bookings

Meeting rooms need tidying, restaurant tables need resetting, car bays need a few minutes between drivers. `buffer()` keeps that time free before and after every booking of an element type:

```php
ElementType::make('room')->kind(Kind::Room)->model(Room::class)->buffer(15)->bookings(...);
```

- A booking that ends at 12:00 leaves the room free from 12:15; a booking at 13:00 can be preceded by one that ends at 12:45. Bookings closer than that are refused as overlapping.
- The buffer counts as taken time: on an [hourly](#bookings-and-states) floor, a room booked until 11:50 shows as partly booked from 12:00 to 13:00. The schedule bar in the side panel draws the buffer as a lighter band next to each booking, and clicking a free part of the bar starts after the buffer. The first free slot offered by the form starts after it too.
- It does not apply to sources with `allowOverlap()` or `quantity()` (standing areas), where bookings share a place anyway.
- `buffer(null)` (the default) keeps bookings back to back.

### Who can book a place

`neighborhood()` only colors and filters team areas. To decide who may book a place, give the element type `bookableBy()`. It receives the signed-in user (`null` for guests), the element and its record, by name or by type, and returns `true` to allow, `false` to refuse, or a string that says why:

```php
use Illuminate\Contracts\Auth\Authenticatable;
use Qalainau\FilamentWarpFloor\Models\FloorElement;

ElementType::make('desk')
    ->model(Desk::class)
    ->neighborhood('team')
    ->bookableBy(fn (?Authenticatable $user, ?Desk $record): bool|string => $user?->team === $record?->team ?: __('Only the :team team can book this desk.', ['team' => $record?->team]));
```

- People who may not book a place see it as **unavailable** (gray), with the reason in the side panel and no Book button. The booking form, booking several places, the basket, repeat bookings, moving a booking there, walk-ins and the place picker all refuse it with the same reason. The reason is shown as text, not HTML.
- `bookableBy(..., hidden: true)` hides those places from people who may not book them instead: they are left out of the plan, the search, the place picker and Who's in, and requests for them are refused as if they did not exist. People who [edit the plan](#editor) still see every place.
- It runs for the places on screen whenever states are read, so keep it cheap: compare attributes you already have, or load what you need once (for example the user's teams) before returning the closure.
- The booking model's policy (`create`) still decides as before; `bookableBy()` is checked in addition.

### Assigned places

Offices with both fixed and flexible desks give some desks to one person. `assignedTo()` names the owner of a place: a column of the place's record, an element property for places without a model, or a closure.

```php
ElementType::make('desk')
    ->model(Desk::class)
    ->assignedTo('user_id')                                   // or fn (Desk $record): ?int => $record->owner_id
    ->assignedName(fn (User $user): string => $user->nickname) // optional; Filament's user name by default
    ->bookings(...);
```

- An assigned place shows its owner's initials on the plan (unless the type has its own [`canvasLabel()`](#a-short-name-on-the-plan)) and is **Assigned** for everyone else, who cannot book it. Its owner sees it as theirs and may book it like any place. A place whose owner is `null` is an ordinary place.
- **Letting others use it.** In the side panel the owner can press **Let others book it for Thu 23 Oct**. On that day the place is bookable by anyone, like an ordinary place. **I'm using it after all** takes the day back, as long as nobody has booked it yet ("Someone has already booked it for that day." otherwise). A booking over several days needs every one of them to be free.
- The free days are stored in the `warp_floor_releases` table (one row per place and day, deleted with the place). Run `php artisan migrate` after updating.
- The owner is the user key compared with the signed-in user's ID (or the booking's [`owner()`](#who-booked-it) value). Only the owner can free or take back a day.

### Bookings that need approval

A board room, a guest parking bay or equipment on loan may need someone to say yes first. `requiresApproval()` on the booking source turns new bookings into requests:

```php
use Illuminate\Contracts\Auth\Authenticatable;

BookingSource::make(Reservation::class)
    ->morph('bookable')
    ->owner('user_id')
    ->requiresApproval(
        condition: fn (Reservation $booking): bool => $booking->people > 8,   // or true for every booking
        column: 'approval_status',     // the default
        reasonColumn: 'decline_reason', // optional
        approvers: fn (Authenticatable $user, Reservation $booking): bool => $user->is_facility_manager,
        expireAfterHours: 48,          // optional
    );
```

Add the columns to your booking table (Floor does not create booking tables):

```php
$table->string('approval_status')->nullable();   // pending, approved or declined; null counts as approved
$table->string('decline_reason')->nullable();
```

- **Requesting.** When `condition` is true (the default), the booking is saved as `pending` and the person sees "Request sent. It becomes a booking once it is approved." Otherwise it is saved as `approved`. The basket, booking several places and repeat bookings save their bookings the same way; walk-ins are always approved.
- **While it waits** the place is held: nobody else can book that time, and the plan shows it as **Awaiting approval**.
- **Approving and declining.** Approvers see the requests in the place's schedule in the side panel, with **Approve** and **Decline** (and an optional reason) on each row. Declining frees the place. `approvers` receives the signed-in user and the booking; without it, the booking policy's `approve` ability decides (`Gate::allows('approve', $booking)`).
- **Events and emails.** `BookingRequested`, `BookingApproved` and `BookingDeclined` (with the approver and the reason) are dispatched, so you can notify people your own way. With [`confirmations()`](#confirmations-calendars-and-events) the confirmation email is sent when a request is approved, not when it is made.
```php
use Illuminate\Support\Facades\Event;
use Qalainau\FilamentWarpFloor\Events\BookingApproved;
use Qalainau\FilamentWarpFloor\Events\BookingDeclined;
use Qalainau\FilamentWarpFloor\Events\BookingRequested;

Event::listen(BookingRequested::class, function (BookingRequested $event): void {
    // tell the approvers about $event->booking ($event->element, $event->source)
});
Event::listen(BookingDeclined::class, function (BookingDeclined $event): void {
    // tell the person, with $event->reason (null when none was given) and $event->approver
});
```

- **Expiry.** With `expireAfterHours`, a request still pending that many hours after it was created no longer holds the place and no longer appears in the side panel. Its row keeps `pending`; filter it out in your own lists with `BookingSource::isExpired()`.
- Bookings that existed before you added `requiresApproval()` have `null` in the column and count as approved.

### Confirmations, calendars and events

`confirmations()` emails the person who booked (the signed-in user, when the model uses `Notifiable`) a confirmation with a calendar file (`.ics`) attached. A booking with its repeats, or several seats from the basket, go in one email.

```php
BookingSource::make(Reservation::class)->morph('bookable')->owner('user_id')->confirmations();
```

`addToCalendar()` puts a calendar button next to each of the user's upcoming bookings; it saves an `.ics` file that every calendar app opens.

To send your own messages (Slack, SMS) or keep a log, listen to the events. Each has `$booking`, `$element` (the place) and `$source`:

| Event | When |
| --- | --- |
| `Events\BookingCreated` | a booking was made from the form, the basket or as a repeat |
| `Events\BookingMoved` | a booking was moved (`$from` is the old place) |
| `Events\BookingCancelled` | a booking was cancelled from the side panel |
| `Events\BookingReleased` | nobody checked in, so the booking was freed (`warp-floor:release-notices`) |

```php
Event::listen(BookingCreated::class, fn (BookingCreated $event) => Log::info("Booked {$event->element->label}"));
```

### Restaurants: walk-ins and the waitlist

`walkIns()` adds "Seat now (walk-in)" to the side panel of a free table: the booking form opens from now (rounded down to the quarter hour, so give the form's times a 15-minute step) for the `hourly()` length. It shows only when the table is free for that long.

`waitlist()` keeps the parties waiting for a table. While no table is selected, the side panel lists them in the order they came, with how long they have waited, and "Add to waitlist" opens your form. "Seat" fades out the tables that are too small for the party; clicking a free table opens the booking form from now with their name and party size filled in, and the party leaves the list once booked.

```php
use Qalainau\FilamentWarpFloor\Waitlist;

$floor
    ->hourly(length: 120)
    ->walkIns()
    ->waitlist(Waitlist::make(WaitingParty::class)
        ->name('guest_name')
        ->people('party_size')
        ->schema([
            TextInput::make('guest_name')->required(),
            TextInput::make('party_size')->integer()->required(),
            TextInput::make('phone')->tel(),
        ])
        ->fillBookingUsing(fn (WaitingParty $party): array => ['guest_name' => $party->guest_name]));
```

The party size goes into the booking source's `people()` column. `onSeated(fn (Model $party, Model $booking) => ...)` replaces the default (deleting the party), and `modifyQueryUsing()` narrows the list (today only, for example). In a panel with tenancy, the list is scoped to the team like the bookings.

### Calling your places by their name

The plugin's own texts say "place", because a plan can hold desks, rooms, tables or bays. When a floor has only one kind, `texts()` lets you word a few of them for it, so a restaurant says "table" everywhere:

```php
$floor->texts([
    'multiple.add' => __('restaurant.add_table'),               // Add another table
    'multiple.book' => __('restaurant.book_tables'),            // Book :count tables together
    'panel.empty' => __('restaurant.click_a_table'),            // Click a table on the plan to see its evening.
    'search.label_people' => __('restaurant.find_table_or_guest'), // Find a table or a guest
    'search.placeholder_people' => __('restaurant.find_table_or_guest_hint'),
    'help.view.pick' => [                                       // A section of the “How to use” box
        'heading' => __('restaurant.help.heading'),             // Find and book a table
        'items' => [
            [__('restaurant.help.click'), __('restaurant.help.click_result')],  // Click a table → See its evening and book it
            [__('restaurant.help.search'), __('restaurant.help.search_result')], // The search box → Find a table or a guest by name
        ],
    ],
]);
```

| Key | Where it shows | Plugin default (en) |
|---|---|---|
| `multiple.add` | Button in the side panel, with `BookingSource::places()` | Add another place |
| `multiple.book` | Button and form heading for several places; `:count` is the number of places | Book :count places together |
| `panel.empty` | Side panel while nothing is selected, on a plan with bookings | Click a place on the plan to see its day and book it. |
| `panel.empty_view` | Side panel while nothing is selected, on a plan without bookings | Click a place on the plan to see its details. |
| `search.label` | Label of the search box (read by screen readers) | Find a place |
| `search.label_people` | Label of the search box when it also finds people (a booking source with `person()`) | Find a place or a person |
| `search.placeholder` | Hint in the search box | Find a place… |
| `search.placeholder_people` | Hint in the search box when it also finds people | Find a place or a person… |
| `help.view.pick` | “How to use” box: the section for a plan with bookings | Find and book a place |
| `help.view.look` | “How to use” box: the section for a plan without bookings | Find places and see their details |
| `help.view.keyboard` | “How to use” box: keyboard, on a plan with bookings | With the keyboard |
| `help.view.keyboard_look` | “How to use” box: keyboard, on a plan without bookings | With the keyboard |

A `help.view.*` key replaces the whole section: give `heading` and `items`, a list of pairs (what you do, what happens). Write keys between backticks (`` `Enter` ``) to show them as keys. The other sections (moving around, colors, seats) do not name places and stay as they are.

Pass translated strings (or closures that return them) — the plugin does not translate them for you. Keys you leave out keep the plugin's text in the user's language, and any other key throws an `InvalidArgumentException`. `:count` is replaced as it is, so write a text that reads well for 2 and more (the button shows from the second place).

## Your own content in the side panel

When someone clicks a place, the side panel shows its name, state and (for types with bookings) its schedule. To show more about the record behind the place — what is on a warehouse rack, a machine's last service, a room's equipment — give the element type an infolist schema with `panelSchema()`. It works the same for types with and without bookings, so a plan that only colors places by state (a warehouse, a factory floor) gets a useful panel too.

```php
use Filament\Infolists\Components\RepeatableEntry;
use Filament\Infolists\Components\RepeatableEntry\TableColumn;
use Filament\Infolists\Components\TextEntry;

public function floor(Floor $floor): Floor
{
    return $floor
        ->panelWidth('38rem')                    // optional: room for a table (see below)
        ->elementTypes([
            ElementType::make('rack')
                ->model(Rack::class)
                ->shape(Shape::Rect)
                ->titleAttribute('code')
                ->stateUsing(fn (Rack $record): string => $record->status()->value)
                ->panelSchema([
                    TextEntry::make('aisle'),
                    RepeatableEntry::make('products')
                        ->table([
                            TableColumn::make('SKU'),
                            TableColumn::make('Product'),
                            TableColumn::make('Qty')->alignEnd(),
                        ])
                        ->schema([
                            TextEntry::make('sku'),
                            TextEntry::make('name'),
                            TextEntry::make('stock_quantity')->numeric()->alignEnd(),
                        ]),
                ])
                ->recordActions([
                    Action::make('restock')->action(fn (Rack $record) => $record->restock()),
                ]),
        ]);
}
```

- **`panelSchema(array|Closure|null $components)`** — infolist components (`TextEntry`, `IconEntry`, `RepeatableEntry`, `Section`, `Grid` …). The schema's record is the record linked to the place, so `TextEntry::make('aisle')` reads `$rack->aisle` and closures can type-hint the record (`fn (Rack $record) => ...`): when the place has no record (it is not linked, or its record was deleted), an array schema is not shown at all. A closure for the whole schema receives `$record` (`null` when the place is not linked to a record) and `$element` (the `FloorElement`): `->panelSchema(fn (?Rack $record, FloorElement $element): array => [...])`. An existing method that returns a schema array, such as one you already use in a modal, can be passed as is.
- **`panelView(string|Closure|null $view)`** — your own Blade view instead of a schema. It receives `$record` and `$element`. A closure returns the view name, or `null` to show nothing.
- **`Floor::panelWidth(int|string|Closure|null $width)`** — the width of the side panel (an integer is pixels, a string any CSS length; the default is `20rem`). Filament shows `RepeatableEntry::table()` as a table only when it has at least `36rem`; in a narrower panel each row is stacked as label and value, which is fine for a few fields.
  - Without `panelWidth()`, the panel never takes more than half of the floor's width.
  - With `panelWidth()`, the panel gets the width you asked for and the plan becomes narrower. When the plan would be narrower than `20rem` next to it (or the width is wider than the whole floor), the panel moves below the plan and takes the full width. On screens narrower than `48rem` it is always below the plan at full width.
  - A wide panel beside the plan costs the plan its width: at 1440px with the Filament sidebar, a `38rem` panel leaves the plan about 440px, and small places such as racks get too small for their names. To keep the plan wide, put the panel over the plan instead (below), or let the panel shrink first with a CSS `clamp()`: `->panelWidth('clamp(20rem, 100% - 56rem, 38rem)')` keeps the panel at `20rem` until the plan has about `56rem`, then lets it grow up to `38rem`. At 1440px with the sidebar that is a `20rem` panel and a plan of about 720px instead of 440px; at 1920px a `38rem` panel and a plan of about 920px. The panel never gets narrower than `20rem`, so on smaller screens the plan gets less than `56rem` (the `RepeatableEntry::table()` is stacked when the panel is narrower than `36rem`).
- **`Floor::panelMode(PanelMode|string|Closure|null $mode)`** — where the panel goes. `PanelMode::Side` (`'side'`, the default) puts it beside the plan, always visible. `PanelMode::Overlay` (`'overlay'`) shows it only while a place is selected, as a drawer over the right side of the plan, so the plan keeps its full width and a wide panel (for a table) costs nothing:

```php
use Qalainau\FilamentWarpFloor\Enums\PanelMode;

return $floor
    ->panelMode(PanelMode::Overlay)   // the plan keeps its full width
    ->panelWidth('38rem')             // room for RepeatableEntry::table()
    ->elementTypes([/* ... */]);
```

  - The drawer covers the plan from the top to the bottom of the plan area, below the zoom buttons. When the place you clicked would be under it, the plan slides left so the place stays in view. The × button (or clicking another place) closes or replaces it.
  - With nothing selected the drawer is hidden. Plans that show lists in the empty panel (the waitlist of a restaurant, "Who's in") should keep `PanelMode::Side`, or those lists are not shown.
  - On plans with [price categories](#price-categories) (the basket) and on screens narrower than `48rem`, the panel is shown as with `PanelMode::Side`.

Where it appears: under the place's name, state, features and the person who booked it, and above the day's schedule and the "Book" button. The [record actions](#menus-and-tooltips) of the type are listed as buttons at the bottom of the panel.

The content is rendered on the server each time the panel opens, and again whenever the floor re-reads the states (after a booking, after a record action, when polling or when the time changes). So after a "Restock" action the panel shows the new quantities, and picking another place never shows the previous place's content, even when the answers arrive out of order.

Things to know:

- Actions inside the schema (an entry's `suffixAction()`, a `Section`'s header actions) are not supported; put them in `recordActions()`, which the panel shows as buttons.
- The panel is not shown on plans with [price categories](#price-categories) (the basket takes its place), on a floor with `sidePanel(false)`, or in the editor.
- Keep the schema light: it runs on every click. Eager load what a `RepeatableEntry` needs inside its `state()` closure (`$record->locations()->with('products')->get()`).

## Menus and tooltips

`recordActions()` adds Filament actions to the right-click menu (press and hold on touch screens) and as buttons at the bottom of the side panel. They receive the place's record; labels and visibility are evaluated for that record when the menu opens. After an action, the plan is reloaded, so a renamed record shows its new name.

```php
ElementType::make('desk')
    ->recordActions([
        Action::make('outOfOrder')
            ->label(fn (Desk $record): string => $record->is_available ? 'Mark as out of order' : 'Mark as working')
            ->action(fn (Desk $record) => $record->update(['is_available' => ! $record->is_available])),
    ])
    ->tooltipUsing(fn (Desk $record, Collection $bookings): array => ["Monitor: {$record->monitor}"]);
```

What the tooltip shows by default, from top to bottom:

1. **The name** of the place: its own label, the record's `titleAttribute()`, or its code (the type's label when it has none). It is the full name also when the plan shows a shorter [`canvasLabel()`](#a-short-name-on-the-plan).
2. **The type and the state**, as "Rack · Low stock": the element type's `label()` and the label of the place's [state](#bookings-and-states) now (`stateUsing()`, the booking states). You do not need to repeat the state in `tooltipUsing()`.
3. **The lines**: the bookings in the time range with their times and titles, or, with `tooltipUsing()`, the lines your closure returns instead (the name, type and state above stay).

Seats with a price category show their section, row, number, category and price without asking the server.

## Editor

![The editor: "What to place" on the left, a curved section selected, and its sliders on the right](https://raw.githubusercontent.com/qalainau-labs/filament-warp-floor-docs/main/art/editor.png)

`editable()` adds an Edit button. When `FloorPlan` has a policy, `update` decides who may edit a plan, `create` who may add plans and `delete` who may delete them; `view` hides plans.

```php
$floor
    ->editable(fn (): bool => auth()->user()->is_facility_manager)
    ->backgroundDisk('s3')       // defaults to Filament's upload disk
    ->unitsPerMeter(50);         // how many plan units make a meter (for wall lengths); the default grid of 10 is 20 cm
```

People who book and people who draw plans are usually not the same. Keep `editable()` off the booking pages and make a page for the people who draw, which opens straight in the editor:

```php
class Layouts extends FloorPage
{
    public function floor(Floor $floor): Floor
    {
        return $floor->elementTypes([...])->editable()->openInEditor()->timePicker(false)->sidePanel(false);
    }
}
```

**Screen size.** The editor shows “What to place” on the left (240 px) and the selected element's settings on the right (288 px), with the plan in between. Next to Filament's sidebar, that leaves the plan about 1,000 px on a 1920 × 1080 screen, which is ideal, and only about 500 px on 1440 × 900. Make the sidebar collapsible so the people who draw plans can make room — on 1440 × 900 the plan then gets about 750 px, which is comfortable:

```php
// in your PanelProvider
$panel->sidebarCollapsibleOnDesktop();
```

Below about 1280 px wide, edit on a bigger screen. Booking works at any width, down to phones.

In the editor:

- **What to place**: the panel on the left groups seats (seat, section, curved section, table, round table, standing area), places (desk, desk island, room, phone booth, parking bay), building parts (wall, door, window, column, stairs, elevator, toilets, stage, zone, text) and furniture. Click one, then click the plan. Seats, desks, parking bays, plants and columns can be placed one after the other; Escape stops. Places get the element type of the same kind, so they can be booked once linked.
- **Walls**: click to add corners, double-click or press Enter to finish. The length of each side is shown in meters.
- **Doors and windows**: click on a wall; they are set into the nearest side of the wall with the wall's thickness. They stay on their wall: moving the wall, dragging, adding or removing its corners carries them along, and deleting or copying the wall deletes or copies them too.
- **Sections**: click a seat to select its section, click again to select that seat. The inspector shows the section's sliders, row names and numbering. Each new section gets its own code (S1, S2 …) that starts its seat numbers, so seats never share a number. Seats you delete from a section (an aisle, a pillar) stay deleted when you move the sliders; "Bring back removed seats" in the inspector restores them.
- **Price categories**: add, rename, recolor and remove them in the inspector; all of it can be undone. Removing a category takes it off the seats it painted.
- **Moving and shaping**: drag to move, snapped to the plan's grid and to the edges and middles of nearby places (pink guides; hold Alt to place freely). Drag the handles to resize or rotate, drag a polygon's vertices, drag the dot in the middle of an edge to add a vertex, Alt + click a vertex to remove it. Arrow keys move the selection by a grid step.
- **Inspector**: name, number, price category, capacity, chairs, features, thickness, door direction and what a piece of furniture is, depending on the kind; position and size; the linked record.
- **Shapes**: select (V), point (P), rectangle (R), circle (C), polygon (G), line (L) and text (T) for anything the panel does not have.
- **Selection**: click, Shift + click, drag over empty space, Ctrl/Cmd + A. Align, distribute, bring to front and send to back from the toolbar.
- **Rows and columns**: place a grid of points, rectangles or circles with numbered labels (`A-{n}`, `{ROW}{col}`, `Seat {n:3}`) and, optionally, link them to the unplaced records in list order.
- **Unplaced records**: the records of a type that are on no plan yet. Drag one onto the plan to place it, or onto an unlinked element to link it.
- **Bookings ahead**: deleting places that still have bookings ahead, or changing their type, asks first and says how many bookings it affects.
- **Saving**: only the changes are sent. If someone else saved the plan in the meantime, nothing is overwritten and the editor offers to reload it. While a save or a background upload is on its way, the plan can be panned but not changed, so no change made in that moment is lost. A background goes to the plan it was chosen for, even if you switch to another plan while it uploads.

### Restricting pages per role

When your app has roles that decide, page by page, who may open a screen and who may only look at it (a receptionist who books, a visitor who only looks at the plan), override `canAccess()` and `canWrite()` on the pages you extend: `FloorPage`, `VenuesPage` and `UsagePage`. Floor has no plugin class, so the pages themselves are where your rules go.

```php
use Qalainau\FilamentWarpFloor\Pages\FloorPage;

class Office extends FloorPage
{
    // Who may open the page at all: the menu item, the URL and every call from the browser
    public static function canAccess(): bool
    {
        return parent::canAccess() && (auth()->user()?->canOpen(static::class) ?? false);
    }

    // Who may change anything on it. Everyone else can still look
    public static function canWrite(): bool
    {
        return parent::canWrite() && ! (auth()->user()?->isReadOnlyOn(static::class) ?? true);
    }
}
```

Return `false` for people who are not signed in (`auth()->user()` is `null`), as in the example.

`canAccess()` is checked when the page opens and on every Livewire request, so a page that is closed after it was opened stops answering too. The menu item goes away, and the venues page no longer links to a floor page the person cannot open.

When `canWrite()` returns `false`, the page stays open but becomes read-only:

| Page | Hidden | Refused with 403 when called directly |
| --- | --- | --- |
| `FloorPage` | Edit, New plan, Rename / Delete plan, Save as template; Book, the basket, Seat now, booking from the day timeline; Check in; Move / Cancel on bookings; adding to, seating from and removing from the waitlist | saving the plan, setting or removing the background, unplaced records, deleting a saved template, checking in, cancelling and moving bookings, removing from the waitlist; the booking and waitlist actions are refused too |
| `VenuesPage` | New venue, Add floor, Rename, Delete, Edit layout | the same actions |
| `UsagePage` | nothing (the page only reads) | — |

What still works on a read-only page, because it only reads: opening plans, the side panel and tooltips, choosing a time, search, who is in, your own bookings, adding a booking to your calendar, printing the check-in QR codes (for people who may edit plans), favorites (a personal setting of each person), and the CSV download of the usage report. The "Edit layout" link on a venue card also goes away when the edit page itself is read-only.

These rules come on top of the ones you already have — `editable()`, `manageBookings()`, `checkInCodes()` and the policies of `FloorPlan` and of your booking model — and can never widen them: `canWrite()` returning `true` does not let anyone edit a plan that `editable()` keeps closed. Record actions you add to element types (`recordActions()`) are yours; hide the ones that write with `->visible(fn (): bool => Office::canWrite())`.

## Templates

![New venue: pick a name, a template and the floors](https://raw.githubusercontent.com/qalainau-labs/filament-warp-floor-docs/main/art/venues.png)

A template fills a plan with a ready-made layout. Warp Floor comes with `OfficeTemplate`, `TheaterTemplate`, `ArenaTemplate`, `RestaurantTemplate`, `ParkingTemplate` and `BlankTemplate`.

```php
use Qalainau\FilamentWarpFloor\Templates\TheaterTemplate;

$plan = FloorPlan::create(['name' => 'Main hall', 'group' => 'Harbor Hall']);

TheaterTemplate::make()->apply($plan, $floor->getElementTypes());
```

`apply()` replaces what the plan had, sets its size and price categories, and gives each element the element type of the same kind (seats, desks, rooms…), so they can be booked once linked. Places with a model are not linked to records; link them in the editor.

**Templates from the editor.** In the editor, "Floor plan" → "Save floor as template" keeps the whole floor (walls, places, sections with their seats and price categories), and "Save selection as template" keeps only what is selected — a desk island, a meeting room with its furniture — moved to the top left. Saved templates are offered when someone creates a new venue or a new floor ("Start from"), and appear at the top of "What to place": click one, then click the plan where its top left corner should go. Places are not linked to records (link them from "Not placed yet"), and places of a type the page does not have get the type of the same kind. Saved templates live in `warp_floor_templates` and follow the panel's tenancy like the plans. A floor started from a piece keeps the size you asked for.

Make your own by extending `PlanTemplate` and drawing with the `Blueprint`:

```php
use Qalainau\FilamentWarpFloor\Templates\Blueprint;
use Qalainau\FilamentWarpFloor\Templates\PlanTemplate;

class CoworkingTemplate extends PlanTemplate
{
    public function getName(): string
    {
        return 'coworking';
    }

    public function getSize(): array
    {
        return [1200, 800];
    }

    protected function build(Blueprint $b): void
    {
        $b->walls(20, 20, 1160, 760);
        $b->door(560, 780, 640, 780);
        $b->island(100, 100, 4, 'A');                       // 4 × 2 desks named A-01 …
        $b->room(800, 40, 300, 200, 'Studio', 6, ['screen']);
        $b->section(600, 450, 'Talks', ['rows' => 5, 'seats' => 12, 'curve' => 30], 'S');
        $b->plant(1100, 700);
    }
}
```

## Venues and floors

`VenuesPage` shows each venue (each `group` of plans) as a card: a picture of its first plan, what kind of venue it is, what it holds ("624 seats", "104 desks · 10 rooms", "3,000 places" for places of your own types), its floors, how full it is — for the next show, today on a floor booked by the day, or now on an [hourly](#bookings-and-states) floor — and buttons to open it or edit its layout. "New venue" asks for a name, a template and the floors, creates them and opens the editor on the first one. The menu on each card adds a floor (blank or as a copy of another floor), renames the venue or deletes it with its floors.

Extend it and tell it which floor page opens the plans:

```php
use Qalainau\FilamentWarpFloor\Pages\VenuesPage;

class Venues extends VenuesPage
{
    protected static ?string $floorPage = Office::class;
}
```

When venues open in different pages, override `floorPageFor()`:

```php
protected function floorPageFor(FloorPlan $plan): ?string
{
    return $plan->template === 'theater' ? Theater::class : Office::class;
}
```

The element types and bookings of that page are used for the "how full" bar and for the templates.

"Edit layout" and "New venue" open the editor on the same page. When layouts are drawn on a page of their own (see [Editor](#editor)), override `editPageFor()`; its element types are then offered in the templates:

```php
protected function editPageFor(FloorPlan $plan): ?string
{
    return Layouts::class;
}
```

## Usage report

![Usage: a heat map of the floor, busy days and hours, and the rooms](https://raw.githubusercontent.com/qalainau-labs/filament-warp-floor-docs/main/art/usage.png)

`UsagePage` measures how much each place was booked within business hours on weekdays, over the last week, four weeks or three months (up to yesterday):

- the average usage against the period before, the busiest day, the share of no-shows (with [check-in](#check-in)) and how much the rooms were booked, with their number of bookings;
- the plan with each place colored by its usage;
- a weekday by hour grid of how full the plan was;
- what stands out (the busiest and least used places, the fullest hour, no-shows);
- a table of the places of one kind (rooms first, or desks, tables…), most used or least used first — the least used desks are the ones nobody needs — and a CSV download of every place.

```php
use Qalainau\FilamentWarpFloor\Pages\UsagePage;

class Usage extends UsagePage
{
    protected static ?string $floorPage = Office::class;
}
```

It reads the plans, element types, bookings, business hours and time zone of that page. Bookings that were never checked in to still count as booked time. Places that are out of order right now (`unavailableWhen()`) are marked "Unavailable" in the table, come last in "Least used" and are not named as the least used place: they need fixing, not removing.

## Backgrounds and PDF floor plans

Choose a PNG, JPG, GIF, WebP or SVG file, or a PDF: for a PDF the editor shows the pages, renders the one you pick to an image in the browser (with pdf.js, loaded only then) and uploads that. A plan without elements takes the size of the image (the long side capped at 2,400 units); a plan with elements keeps its width so the elements stay where they are. SVGs with scripts, event handlers or external references are refused. Draw walls, rooms and seats on top of the drawing.


Livewire limits temporary uploads to 12 MB by default, below the 20 MB the floor accepts. To allow larger drawings, raise it in `config/livewire.php` (or in a service provider):

```php
config(['livewire.temporary_file_upload.rules' => ['required', 'file', 'max:20480']]);
```

## Tenancy

Warp Floor works with Filament's [multi-tenancy](https://filamentphp.com/docs/5.x/users/tenancy), so one app can serve many teams or companies (a SaaS). Each team sees and changes only its own plans, places and bookings, in the same panel. A panel without tenancy in the same app (an `/admin` panel) shows only the plans made without a team, never the teams' plans.

A full panel, with teams that users join through a `team_user` table:

```php
use App\Models\Team;

public function panel(Panel $panel): Panel
{
    return $panel
        ->id('app')
        ->path('app')
        ->tenant(Team::class)                 // or ->tenant(Team::class, slugAttribute: 'slug')
        ->pages([Office::class, Venues::class, Usage::class])
        ->login();
}
```

```php
use Filament\Models\Contracts\HasTenants;

class User extends Authenticatable implements FilamentUser, HasTenants
{
    public function teams(): BelongsToMany
    {
        return $this->belongsToMany(Team::class);
    }

    public function getTenants(Panel $panel): Collection
    {
        return $this->teams;
    }

    public function canAccessTenant(Model $tenant): bool
    {
        return $this->teams()->whereKey($tenant)->exists();
    }
}
```

Give the models of your places and bookings a `team()` relationship, the same one Filament's resources use:

```php
Schema::table('desks', fn (Blueprint $table) => $table->foreignId('team_id')->constrained());
Schema::table('reservations', fn (Blueprint $table) => $table->foreignId('team_id')->constrained());

class Desk extends Model
{
    public function team(): BelongsTo
    {
        return $this->belongsTo(Team::class);
    }
}
```

Warp Floor's own table already has the columns it needs: `warp_floor_plans.tenant_type` and `tenant_id` (a morph, so any tenant model works). They are string columns, so teams and users with UUID or ULID keys work too (`warp_floor_favorites.user_id` as well). No other migration is needed.

**Places with UUID or ULID keys.** The link from an element to its record (`warp_floor_elements.bookable_id`) follows Laravel's morph key type. When your desks, rooms or other places use UUID or ULID keys, set it before you run Warp Floor's migrations, for example in `AppServiceProvider`:

```php
use Illuminate\Support\Facades\Schema;

public function boot(): void
{
    Schema::morphUsingUuids();     // or Schema::morphUsingUlids()
}
```

Mixing places with number keys and places with UUID keys in the same app is not supported.

**What is kept apart for each team**

| What | How |
| --- | --- |
| Plans and their elements | A plan belongs to the team that created it (in the editor, on the venues page or from a template). The plan list, `?plan=` in the URL, search, the side panel, tooltips, menus, favorites, saving in the editor and backgrounds only see the team's plans. A plan or element ID of another team is treated as missing. |
| Places (desks, rooms, parking spots) | The editor's "Not placed yet" list and linking an element to a record only offer the team's records, through the model's `team()` relationship. A record counts as placed only when it is on one of the team's plans. |
| Bookings | States, "who booked it", the day schedule, "My bookings today", check-in, the box office (moving and cancelling) and the usage page only read the team's bookings. A new booking, every seat of the basket and every repeat get the team. |
| Venues and usage | `VenuesPage` lists, creates, copies, renames and deletes only the team's venues. `UsagePage` only offers the team's plans. |

The names are checked per team too: two teams can each have a "Head office" with a "3F".

**Other relationship names**

Filament's `ownershipRelationship` on the panel is used for places and bookings as well, so `->tenant(Team::class, ownershipRelationship: 'company')` reads `company()` on your models. When one model names it differently, or belongs to teams through a many-to-many relationship, say so on the type or the source:

```php
ElementType::make('room')
    ->model(Room::class)
    ->tenantOwnershipRelationshipName('teams')        // a BelongsToMany: rooms shared by some teams
    ->bookings(
        BookingSource::make(Reservation::class)
            ->morph('bookable')
            ->tenantOwnershipRelationshipName('organization'),
    );
```

A `BelongsTo` or `MorphTo` relationship is filled in on new bookings; a `BelongsToMany` one is attached after saving.

**Sharing between teams**

- `$floor->scopeToTenant(false)` shares the plans of the floor with every team (and then nothing is scoped by the floor: places and bookings neither). Set `protected static bool $isScopedToTenant = false;` on your `VenuesPage` as well, so the venues page shows the same plans.
- `ElementType::make('desk')->scopeToTenant(false)` lets every team place the same records (for example rooms in a shared building), while the plans stay apart.
- `BookingSource::make(...)->scopeToTenant(false)` shows the bookings of every team on those records and does not set the team on new bookings. Use it together with the shared records above, so that two teams cannot book the same shared room at the same time.

**Good to know**

- The records you place need the relationship. If the model of an `ElementType` has no `team()` relationship (and no other name is given), Warp Floor throws an exception instead of offering every team's records; it says which relationship is missing. Add the relationship, name it with `tenantOwnershipRelationshipName()`, or call `scopeToTenant(false)` when the records are shared by every team. A booking model without the relationship is not scoped by it (its bookings still only show on the team's plans); when you name a relationship that it does not have, Warp Floor throws an exception too.
- `modifyRecordsQueryUsing()` and `modifyQueryUsing()` still work and run after the team scope, for extra filters.
- Bookings made before you added `team_id` have no team, so a team no longer sees them. Fill the column for existing rows (for example from the place they belong to) before turning tenancy on.
- Plans made before the panel had tenancy have no tenant and are not shown to any team; they are shown only in panels without tenancy. Give them to a team with `php artisan warp:assign-tenant` (see [Adding tenancy to an app that already has plans](#adding-tenancy-to-an-app-that-already-has-plans)), or one by one with `$plan->tenant()->associate($team)->save()`.
- In a team panel before the team is known, no plan is shown. Outside a panel (a job, a command) plans are not filtered.
- A page outside the panel (a public booking page, a job, a command) has no current tenant. Pass the plans yourself with `plans(FloorPlan::query()->whereMorphedTo('tenant', $team))`, and scope your own queries.
- Policies (`view`, `update`, `create`, `delete` on `FloorPlan` and the booking model) work as before and are checked on top of the team.

### Adding tenancy to an app that already has plans

When you turn on tenancy in an app that already has floors, the plans and saved templates you made before have no tenant, so no team sees them. One command gives them all to one team:

```bash
php artisan warp:assign-tenant "App\Models\Team" 1 --dry-run   # only count them
php artisan warp:assign-tenant "App\Models\Team" 1             # give them to team 1
```

- The first argument is your tenant model class (or its morph alias), the second the key of the tenant. The command stops with an error when there is no such model or tenant, and changes nothing.
- It only changes rows whose `tenant_type` and `tenant_id` are both empty. Rows that already belong to a team are never touched.
- It looks at the tables of every Warp plugin installed in the app that has these columns, not only Warp Floor's (`warp_floor_plans` and `warp_floor_templates`; for example Warp Pivot's saved views too), and prints how many rows of each table have no tenant. With `--dry-run` it stops there.
- Everything is changed in one database transaction. If a row would break a unique index together with a row the team already has, nothing is changed at all; the command says so, and you can rename or delete one of them and run it again.
- `custom` in place of a model class is for tenants that are only a key (no model), which some Warp plugins support.
- The command only covers Warp's own tables. Your own models (desks, rooms, bookings) need their `team_id` filled by you, as described above.

### Testing with tenancy

In a test, act as a user, set the panel and the tenant, and open your floor page with Livewire, as Filament's own tests do. What the floor shows is then what that team sees.

**Another team's plan or place is "not there", not an error.** When you pass the ID of a plan or element of another team, Warp Floor answers as if it did not exist: the plan list leaves it out, `?plan=` opens the team's first plan instead, and the calls the browser makes return "gone", `null` or an empty list. Nothing throws, so do not write `expect(...)->toThrow()` for reading. Only the calls that would change another team's plan (saving the editor, backgrounds, check-in, cancelling and moving bookings with that plan's ID) stop with a 404 (`NotFoundHttpException`), as if the plan had been deleted.

```php
use Filament\Facades\Filament;
use Livewire\Livewire;
use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;

it('shows a team only its own plans and places', function () {
    $this->actingAs($user);
    Filament::setCurrentPanel('app');
    Filament::setTenant($tokyo);

    $component = Livewire::test(Office::class)->assertOk();
    $page = $component->instance();
    $floor = $page->getWarpFloor();

    // The plans the team can switch to (id, name, group)
    expect(collect($floor->getPlansPayload())->pluck('name')->all())->toBe(['Tokyo 3F'])
        ->and($floor->findPlan($osakaPlan->id))->toBeNull();

    // The state of each place on a plan: element ID => state name
    expect((array) $page->warpFloorStates($tokyoPlan->id)['states'])->toMatchArray([$desk->id => 'available']);

    // Another team's plan and places: "not there"
    expect($page->warpFloorStates($osakaPlan->id))->toMatchArray(['gone' => true])
        ->and($page->warpFloorLoadPlan($osakaPlan->id))->toMatchArray(['gone' => true])
        ->and($page->warpFloorPanel($osakaDesk->id))->toBeNull()     // the side panel
        ->and($page->warpFloorDetails($osakaDesk->id))->toBeNull()   // the tooltip
        ->and($page->warpFloorSearch('Osaka'))->toBe([]);

    // Changing another team's plan: 404
    expect(fn () => $page->warpFloorSavePlan($osakaPlan->id, [], 1))->toThrow(NotFoundHttpException::class);

    // The plan data is in the page's HTML: names of the team's plans and places are there, the other team's are not
    $component->assertSee('Tokyo 3F')->assertSee('Desk 12')->assertDontSee('Osaka 3F');
});
```

- `warpFloorStates()` returns `states` as an object, so cast it with `(array)` before comparing.
- `warpFloorPanel($elementId)` returns the side panel (`title`, `content` as HTML, actions), so you can check what a team reads about a place: `expect($page->warpFloorPanel($desk->id)['content'])->toContain(e($product->sku))`.
- `assertSee()` finds plan and place names because the plan data for the browser is part of the page. It cannot tell the state of a place or whether it is on the screen; use `warpFloorStates()` for states, and in a browser test the list described in [Where places are on the screen](#where-places-are-on-the-screen-javascript).

## Help for your users

People who open a floor for the first time often don't know that they can drag, zoom or right-click. Every floor has a **How to use** button above the plan, next to the zoom buttons. It opens a short guide on top of the plan. Pressing **?** while the plan has the focus opens it too, and **Escape** closes it.

The guide changes with what is on screen:

- **Booking** (an office, a car park): how to move and zoom, how to see and book a place, the keyboard, and the colors of the states on this plan.
- **Plans without bookings** (a warehouse or a factory floor colored by `stateUsing()`): how to move and zoom, how to find a place and see its details and actions, and the keyboard — without any lines about booking. This is decided per plan, so on a floor that has both, the guide follows the plan that is open.
- **Seat maps** (plans with price categories): how to put seats in the basket, standing areas and "Best seats", and the colors of the price categories, sold seats and seats in the basket.
- **Editor** (only on editable floors): how to place things, walls, doors and windows, unplaced records, selecting, moving, resizing and rotating, and every shortcut. In the editor, the panel on the right also says what to do first ("Pick something under What to place …") and, once something is picked, how to place it — so this works on touch screens too, where there is no hover.

The guide is translated like the rest of the plugin (ten languages). To turn it off, for example in a small dashboard widget:

```php
public function floor(Floor $floor): Floor
{
    return $floor
        ->plans(FloorPlan::query())
        ->help(false);
}
```

`help()` also takes a closure, so you can show it only to some users: `->help(fn (): bool => ! auth()->user()->is_admin)`.

## Keyboard

| Key | Action |
| --- | --- |
| ? | Open or close the guide (see [Help for your users](#help-for-your-users)) |
| Enter / Space | Pick the place nearest the center of the plan |
| Arrow keys | Move to the next place in that direction (with nothing picked: move the plan) |
| Enter | Book the picked place (or open its menu) |
| Shift + F10 | Open the picked place's menu |
| Escape | Clear the selection |
| + / − / 0 | Zoom in, zoom out, fit the plan |
| Shift + arrow keys | Move the plan |

The mouse wheel scrolls the page until the plan is clicked; then it moves the plan. Ctrl/Cmd + wheel or a pinch zooms at any time. On phones and tablets one finger scrolls the page and two fingers move and zoom the plan; a tap picks a place and a long press opens its menu. While zoomed in, the small map in the corner shows where you are; click or drag it to move. Screen readers get a list of the bookable places in reading order after the plan. On a plan with the side panel, Enter on a place in that list goes to the panel's main button. After "Move" on a booking (or "Seat" on a waiting party), the focus goes to the list. Pick the new place with the arrow keys and press Enter to move the booking there. Escape stops the move.

**Show these keys to your users (opt-in).** Call `->warpShortcutHelp()` on the panel (in your `PanelProvider`).
Then `?` opens a list of the keys that work on the current page, in the user's language, grouped by the Warp
components on that page. It does nothing while someone is typing in a field, and Esc closes it.
With several Warp plugins installed there is still one list. Without the call, pages are unchanged.

```php
return $panel
    // ...
    ->warpShortcutHelp(); // or ->warpShortcutHelp(fn (): bool => auth()->user()->prefers_shortcuts)
```

Add your own keys to the list with two attributes on any element of the page (`Mod` is ⌘ on a Mac and Ctrl elsewhere,
`/` separates alternatives):

```blade
<x-filament::button wire:click="save" data-warp-shortcut="Mod+S" data-warp-shortcut-label="{{ __('Save') }}">
```

## Where places are on the screen (JavaScript)

The plan is drawn on a canvas, so its places are not elements you can select in the page. For browser tests, guided tours and screen recordings, the floor tells you where each place is on the screen:

```js
const floor = Alpine.$data(document.querySelector('.fi-warp-flr'))

const rack = floor.placesOnScreen().find((place) => place.code === 'A-05-3')
// { id: 12, type: 'rack', kind: 'room', code: 'A-05-3', label: 'A-05-3', record: '41', state: 'low',
//   x: 812, y: 436, left: 790, top: 424, width: 44, height: 24, visible: true }
```

With Playwright, `await page.mouse.click(rack.x, rack.y)` clicks that rack.

- **`placesOnScreen({ decorations = false, offScreen = false, all = false } = {})`** — the places (elements with a type) whose center is in view. `x` and `y` are the center and `left`, `top`, `width`, `height` the box around the place, in the same viewport pixels as `getBoundingClientRect()`. `record` is the key of the linked record as a string (`null` when not linked), `state` the state shown now, and `canvasLabel` the short text drawn on the plan by [`canvasLabel()`](#a-short-name-on-the-plan) (`null` without it).
  - `{ decorations: true }` also returns the elements without a type that are in view: walls, doors, furniture, shapes and text such as "Loading dock". Use it to point at a label on the plan.
  - `{ offScreen: true }` also returns places whose center is outside the view, with `visible: false`.
  - `{ all: true }` is both. Each option can be combined with the others (`{ all: true, decorations: false }` is the same as `{ offScreen: true }`).

```js
const dock = floor.placesOnScreen({ decorations: true }).find((place) => place.label === 'Loading dock')
await page.mouse.move(dock.x, dock.y)
```
- It reads the plan as it is drawn now and never moves it. After zooming, panning, switching plans or resizing the window, call it again. Before the plan is drawn it returns `[]`.
- With several floors on one page, pick the one you want with `document.querySelectorAll('.fi-warp-flr')[n]`.
- Playwright's `getByText()` cannot read the canvas; find the places by their text with the list below.

### The text of the places in the page

The names and states drawn on the canvas are also in the page, as text: after the plan there is a list with one button for each place (each element with a type), in reading order. It is hidden from sight but not from screen readers, so `document.body.innerText`, Playwright's `getByText()` and `getByRole()`, and the accessibility tree all find the places:

```html
<nav class="fi-warp-flr-a11y" aria-label="Bookable elements">
  <ul>
    <li><button type="button" data-id="12" data-type="rack" data-code="A-05-3" data-label="A-05-3" data-record="41" data-state="low">
      <span>A-05-3</span>, Rack, Low stock
    </button></li>
  </ul>
</nav>
```

```js
// Playwright
await expect(page.getByText('A-05-3', { exact: true })).toHaveCount(1)
await expect(page.getByRole('button', { name: 'A-05-3, Rack, Low stock' })).toBeAttached()
await expect(page.locator('.fi-warp-flr-a11y [data-code="A-05-3"]')).toHaveAttribute('data-state', 'low')
```

- The text is the place's name, then its type and the label of its state, as a screen reader reads it. The name alone is in the `<span>`, so `getByText(name, { exact: true })` finds it. For seats the name is the full one ("Row E, seat 7").
- The `data-` values are the same as in `placesOnScreen()`: `id` (an element not saved yet has a temporary ID), `type`, `code`, `label`, `record` and `state` (the state's name). An empty value is left out.
- The list has every place on the plan, also the ones outside the view. Decorations without a type (walls, furniture, text) are not in it.
- It is hidden, so Playwright's `toBeVisible()` is false and you cannot `click()` it like a visible button. To click a place on the plan, use the point from `placesOnScreen()`. To check that it is there, use `toHaveCount()`, `toBeAttached()` or `toHaveAttribute()`.
- It is rebuilt when the plan, the date or time, or the states change, so no old name or state is left. In the editor it follows your changes a quarter of a second after you stop (placing, renaming, deleting), and goes back to the saved plan when you leave without saving. In the editor it is hidden from screen readers (`aria-hidden`), but the text is still there.
- It is built as one string, so even a plan with thousands of places stays fast (a warehouse with 3,000 racks takes about 30 ms in Chrome).

## Limitations

- Single-place sources use `resource()`, `morph()` or `element()`. Opt into multi-place bookings with `places()`; multi-place bookings can be cancelled but cannot be moved.
- The basket books seats for one show at a time and does not hold seats while the form is open unless `holdSeats()` is enabled; a seat taken in the meantime stops the whole booking.
- Backgrounds from another domain are left out of printouts and PNG files unless that domain allows CORS.
- PDF floor plans are converted to an image when they are uploaded; the PDF itself is not kept.

## Troubleshooting

### `php artisan warp:doctor`

If something does not work after installing or updating, run:

```bash
php artisan warp:doctor
```

It checks every Warp plugin in your app at once and changes nothing: the installed versions and whether Filament and Livewire meet each plugin's minimum, whether `php artisan filament:assets` was run after the last update, whether all Warp migrations have run, saved rows that a tenant panel cannot see, and the queue (the `sync` driver, failed Warp jobs). It exits with code 1 when it finds an error, so you can also run it after a deploy. Add `--json` for a machine-readable report. `php artisan about` also shows a short "Warp" section (versions and assets).

When you contact support, please paste the output.

**Nothing is drawn.** Run `php artisan filament:assets` after installing or updating, and check that the page shows no JavaScript errors.

**Every place is gray or has no state.** Check that the element type has `bookings()`, and either a `model()` with the elements linked to records (the editor's inspector shows the linked record) or `element()` on the booking source.

**Seats placed from a template cannot be booked.** The template gives elements the element type of the same kind. Pass the floor's types to `apply()`, or give your seat type `->kind(Kind::Seat)`.

**Two people booked the same place at the same moment and one got "database is locked".** On SQLite, give the connection a `busy_timeout` (for example `5000`) in `config/database.php`, so the second booking waits for the first one and is then refused cleanly. MySQL and PostgreSQL need nothing.

<a id="place-names-do-not-show"></a>**Place names do not show (or only some of them).** A name is hidden when its place is too small on the screen for it. In order:

- Zoom in: names come back when the places are large enough.
- Give the plan more room: a taller plan with `->height()` (for example `->height('max(32rem, 100dvh - 16rem)')`), and a narrower side panel, or `->panelMode(PanelMode::Overlay)` so the panel no longer takes width from the plan (see [Your own content in the side panel](#your-own-content-in-the-side-panel)).
- Set `labelSize(min: ...)` lower, or use `LabelFit::Shrink` so long names get smaller instead of "…" ([The size of place names](#the-size-of-place-names)). With `LabelFit::Shrink`, when one name of a type does not fit at `$min`, the whole type is hidden at that zoom.
- Draw a shorter text on the plan with [`canvasLabel()`](#a-short-name-on-the-plan) (`07` instead of `F-07`).
- While `APP_DEBUG` is true, the browser console says which type's names are hidden and why.

**The background does not appear.** Make sure the disk serves files (for the `public` disk, run `php artisan storage:link`), or use a disk that can create temporary URLs.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Content Security Policy (CSP nonce)

If your app sends a Content Security Policy without `'unsafe-inline'` in `script-src` and gives each response a nonce with Laravel's `Vite::useCspNonce()` (in a middleware, before the page is rendered), the plugin's inline scripts carry that nonce, so nothing is blocked. This is the small script that registers the plugin's Alpine components early on every panel page. Livewire and Filament add the same nonce to their own scripts. Without a nonce, the plugin outputs exactly the same HTML as before.

```php
use Illuminate\Support\Facades\Vite;

// In a middleware, before $next($request):
Vite::useCspNonce();

$response = $next($request);
$response->headers->set(
    'Content-Security-Policy',
    "script-src 'self' 'nonce-".Vite::cspNonce()."' 'unsafe-eval'",
);
```

Keep `'unsafe-eval'`: the Alpine.js bundled with Livewire evaluates `x-data` and `x-on` expressions with `new Function`.

## Support

Ask a question or report a bug at https://warpui.com/support?plugin=floor. Do not post your license key in your question.

## License

Warp Floor is commercial software. See [LICENSE.md](LICENSE.md) for the license terms.
