<p align="center">
    <img src="art/readme-lockup.png" alt="Northwestern Filament Theme" width="650">
</p>

<p align="center">
    <a href="https://www.php.net"><img src="https://img.shields.io/badge/PHP-8.3+-777BB4?style=flat&logo=php&logoColor=white" alt="PHP Version"></a>
    <a href="https://laravel.com"><img src="https://img.shields.io/badge/Laravel-12.x%20|%2013.x-F05340?style=flat&logo=laravel&logoColor=white" alt="Laravel Version"></a>
    <a href="https://filamentphp.com"><img src="https://img.shields.io/badge/Filament-4.x%20|%205.x-FDAE4B?style=flat&logo=filament&logoColor=white" alt="Filament Version"></a>
</p>

<hr/>

<p align="center">
    A branded <a href="https://filamentphp.com">Filament</a> theme plugin for <a href="https://www.northwestern.edu">Northwestern University</a> applications. Applies the official NU color palette, typography, and institutional styling from <a href="https://common.northwestern.edu/dept/4.0/">Department Templates 4.0</a> to any Filament panel, and adds the required university footer.
</p>

<p align="center">
    <img src="art/preview.gif" alt="Before and after comparison of default Filament vs Northwestern theme" width="720">
</p>

## Installation

```bash
composer require northwestern-sysdev/northwestern-filament-theme
```

Register the plugin in your Filament panel provider:

```php
use Northwestern\FilamentTheme\NorthwesternTheme;

public function panel(Panel $panel): Panel
{
    return $panel
        ->plugins([
            NorthwesternTheme::make(),
        ]);
}
```

Then publish the theme assets:

```bash
php artisan filament:assets
```

The theme is an additive CSS layer registered through Filament's asset system, so a [custom panel theme](https://filamentphp.com/docs/5.x/styling/overview#creating-a-custom-theme) set with `->viteTheme()` keeps working alongside it. It follows Filament's dark mode setting with no extra configuration. To compile the theme into your own stylesheet instead, see [Vite Theme Integration](#vite-theme-integration).

## Configuration

`config/northwestern-filament-theme.php` describes your unit: its lockup, its contact details for the footer, the footer's Quick Links and its social accounts. Publish it to edit it:

```bash
php artisan vendor:publish --tag=northwestern-filament-theme-config
```

```php
return [
    // A unit lockup (URL or public path). null uses the dept 4.0 "Northwestern" wordmark.
    'lockup' => env('NU_LOCKUP'),

    // The unit responsible for the application, shown in the footer.
    'unit' => [
        'name' => env('NU_UNIT_NAME'),
        'address' => env('NU_UNIT_ADDRESS'),
        'city' => env('NU_UNIT_CITY'),
        'phone' => env('NU_UNIT_PHONE'),
        'fax' => env('NU_UNIT_FAX'),
        'email' => env('NU_UNIT_EMAIL'),
    ],

    'footer' => [
        // Shown under "Quick Links", as label => URL.
        'links' => [],

        // The "Connect" accounts, as network => URL. [] hides the section.
        'social' => [
            'facebook' => 'https://www.facebook.com/NorthwesternU',
            'instagram' => 'https://instagram.com/northwesternu',
            'youtube' => 'https://www.youtube.com/user/NorthwesternU',
        ],
    ],
];
```

A `null` value falls back to the built-in default: Information Technology's contact details, no fax, no Quick Links, Northwestern's social accounts and the dept 4.0 wordmark. An empty string hides the field. Per-panel behavior stays on the plugin: the footer, the environment indicator and the impersonation banner.

An app that still has `config/northwestern-theme.php` from [`northwestern-laravel-ui`](https://github.com/NIT-Administrative-Systems/northwestern-laravel-ui) keeps working: the theme reads that file when a value isn't set in the new one. [UPGRADING.md](UPGRADING.md#v40-to-v41) maps the old keys to the new ones.

## Footer

Every panel gets the Northwestern footer, built to the Department Templates 4.0 structure:

- the "Northwestern University" wordmark, linked to northwestern.edu, and your unit's name
- your unit's address, phone, fax and email
- social accounts under "Connect", Northwestern's unless you configure your own
- your own links under "Quick Links", if you add any
- the links the university requires, which can't be removed: Building Access, Campus Emergency Information, Careers, Contact Northwestern University, University Policies, Accessibility, Disclaimer, Privacy Statement and Report a Concern

[Northwestern's brand guidelines for websites](https://www.northwestern.edu/brand/applying-the-brand/websites/) list the footer, with its required links and your unit's contact information, among the elements required on every Northwestern website. **Leave it on for any panel end users see.** It is acceptable to turn it off on an internal panel that end users can't reach, such as an administration panel used only by your own team:

```php
NorthwesternTheme::make()
    ->footer(enabled: false)
```

`enabled` also takes a closure that returns a boolean.

On full pages the footer renders after the layout, through Filament's `BODY_END` render hook, so it spans the window below the sidebar and the content. On simple pages such as login it renders inside the layout through `SIMPLE_LAYOUT_END`, below the card.

### Unit Information

The footer shows the `unit` details from [the config](#configuration). The brand guidelines require your unit's contact information: its address, phone, fax (if you have one) and email.

```dotenv
NU_UNIT_NAME="Research Computing"
NU_UNIT_ADDRESS="2020 Ridge Ave"
NU_UNIT_CITY="Evanston, IL 60208"
NU_UNIT_PHONE="847-555-1234"
NU_UNIT_EMAIL="research@northwestern.edu"
```

### Quick Links and Social Accounts

`footer.links` adds label => URL pairs under "Quick Links", next to the required links. `footer.social` lists the accounts under "Connect", as network => URL, in display order; set it to `[]` to hide the section.

```php
'footer' => [
    'links' => [
        'Help' => 'https://example.northwestern.edu/help',
        'Service Status' => 'https://status.example.northwestern.edu',
    ],
    'social' => [
        'linkedin' => 'https://www.linkedin.com/company/example-unit',
        'bluesky' => 'https://bsky.app/profile/example.northwestern.edu',
    ],
],
```

The networks are the ones Department Templates 4.0 has icons for: `bluesky`, `facebook`, `flickr`, `instagram`, `linkedin`, `pinterest`, `rss`, `spotify`, `threads`, `tiktok`, `tumblr`, `vimeo`, `wordpress`, `x` and `youtube`. Other keys are skipped.

The `office*` and `links` arguments to `->footer()`, and the matching footer component props, are deprecated. They still override the config until a future major release removes them.

### Required Links

The required links live in the `Northwestern\FilamentTheme\Footer\RequiredLink` enum, so anything else that needs them, such as a text-only mail footer, reads the same list:

```php
use Northwestern\FilamentTheme\Footer\RequiredLink;

RequiredLink::Accessibility->url();      // https://www.northwestern.edu/accessibility/report/
RequiredLink::PrivacyStatement->label(); // Privacy Statement

RequiredLink::RESOURCES; // the five links under "Northwestern Resources"
RequiredLink::LEGAL;     // the four links in the bottom bar
```

### Outside a Panel

The `<x-northwestern-filament-theme::footer />` component renders the same footer from the config without Filament, auth or the database, so it works on public pages and on error pages that render while the database is down:

```blade
<x-northwestern-filament-theme::footer />
```

The footer inlines its own styles, which use the `--nu-*` custom properties and fonts. Inside a panel those come from the theme CSS; on a page without it, load `dist/tokens.css` as well (see [Tokens Without Filament](#tokens-without-filament)). The standalone footer is light only.

## Brand Logo and Favicon

The plugin sets a Northwestern favicon and brand logo when the panel hasn't configured its own with `->favicon()` or `->brandLogo()`. The logo is the configured `lockup`, passed through `asset()`, or else the Department Templates 4.0 "Northwestern" wordmark as inline SVG: Northwestern Purple on light backgrounds and white in the top bar and in dark mode. The favicon is `https://common.northwestern.edu/favicon.ico`, the one dept 4.0 pages use.

### Lockup Outside a Panel

`NorthwesternTheme::lockupUrl()` returns the configured `lockup` passed through `asset()`, or `null` when none is set. It is the white version the panels' purple top bar shows.

The `<x-northwestern-filament-theme::lockup />` component renders that lockup, or the white dept 4.0 wordmark when none is set, for a purple header outside a panel, such as a public page:

```blade
<header class="bg-nu-purple-120 nu-focus-on-purple flex items-center px-4">
    <x-northwestern-filament-theme::lockup href="https://www.northwestern.edu/" />
</header>
```

`href` wraps it in a link, `height` sets its height (default `1.5rem`, the panels' logo height) and `label` its accessible name (default "Northwestern University", followed by the unit name when a lockup is set). It keeps clear space of half its height above, below and after it, and it does not shrink in a flex row. It reads only config, so error pages can render it.

## Top Bar

The top bar fits every width from 320px up. Below 1024px, where Filament hides the brand, the theme keeps the wordmark at a smaller size. When the bar runs short, global search narrows and anything on `PanelsRenderHook::TOPBAR_LOGO_AFTER`, such as an application name, truncates; below 640px search folds to its magnifying glass and opens across the bar when it has focus. At 320px the bar has room for the wordmark, search, notifications and the user menu, so hide anything else your application adds there in its own theme.

### Your Own Top Bar Items

An item your application adds to the top bar, such as a Help menu on `PanelsRenderHook::GLOBAL_SEARCH_AFTER`, can show only its icon below 1280px (Tailwind's `xl`). Put `nu-topbar-icon-below-xl` on the item's control, make the icon the control's first child, and give the control an `aria-label`. The rest of its content leaves the screen but stays in the page for screen readers.

```blade
<x-filament::dropdown placement="bottom-end" teleport>
    <x-slot name="trigger">
        <button class="nu-topbar-icon-below-xl flex h-9 items-center gap-1.5 px-3 text-sm text-white" type="button"
            aria-label="Help">
            <x-filament::icon class="size-5" icon="heroicon-o-question-mark-circle" />
            <span>Help</span>
            <x-filament::icon class="size-4" icon="heroicon-m-chevron-down" />
        </button>
    </x-slot>

    {{-- ... --}}
</x-filament::dropdown>
```

### Focus on Purple

Keyboard focus on the top bar, the footer and the lockup is a 3px white outline set 2px off the control, because the theme's purple focus ring would vanish on purple. Your own markup on purple, such as a public page's header, gets the same ring with the `nu-focus-on-purple` class, on the link or button itself or on any element around them. The ring is also available as two custom properties:

```css
.my-purple-banner a:focus-visible {
    outline: var(--nu-focus-outline-on-purple);
    outline-offset: var(--nu-focus-outline-offset-on-purple);
}
```

## Environment Indicator

Outside production, the theme shows a gold badge and a colored top border: in the top bar of full pages, and at the top of simple pages such as login. The top bar badge hides on small screens and shows only the environment's name, such as "Staging", below 1280px. Simple pages show the full label, "Environment: Staging", at every width.

`visible` and `label` take a value or a closure. A custom label shows at every width.

```php
NorthwesternTheme::make()
    ->environmentIndicator(
        visible: fn () => ! app()->isProduction() && auth()->user()?->hasRole('admin'),
        label: Str::upper(App::environment()),
    )

NorthwesternTheme::make()
    ->withoutEnvironmentIndicator()
```

## Impersonation Banner

A red bar above the top bar shows while a user is being impersonated. It detects [`lab404/laravel-impersonate`](https://github.com/404labfr/laravel-impersonate) sessions on its own; without lab404, pass a `visible` closure. Every argument is optional, and the leave form posts by default:

```php
NorthwesternTheme::make()
    ->impersonationBanner(
        visible: fn () => session()->has('impersonating'),
        label: fn () => 'Acting as ' . auth()->user()->name,
        leaveUrl: '/my-app/stop-impersonating',
        leaveLabel: 'Return to Admin',
        leaveMethod: 'DELETE',
    )

NorthwesternTheme::make()
    ->withoutImpersonationBanner()
```

If your application registers its own impersonation banner as well, remove it to avoid two banners. The theme logs a warning in local environments when it finds both.

### Outside a Panel

The `<x-northwestern-filament-theme::impersonation-banner />` component renders the same banner on pages outside a panel, such as a public layout. It renders nothing unless someone is impersonating, and it needs no Filament panel. Its props match `->impersonationBanner()`:

```blade
<x-northwestern-filament-theme::impersonation-banner leave-url="/my-app/stop-impersonating" leave-method="DELETE" />
```

Put it before the page header: it sticks to the top of the window and is `--nu-impersonate-banner-height` (56px) tall at every width.

## Date Range Filter

`DateRangeFilter` builds a table filter with **From** and **To** dates, its query and its indicators. Both dates use the browser's own date input: Filament's custom picker nests its input inside a button, which screen readers can't operate and axe reports as a nested interactive control.

```php
use Northwestern\FilamentTheme\Filters\DateRangeFilter;

public static function table(Table $table): Table
{
    return $table->filters([
        resolve(DateRangeFilter::class)->make(
            name: 'created_at_range',
            label: 'Date Range',
            column: 'created_at',
        ),
    ]);
}
```

By default it compares timestamps from the start of the From day to the end of the To day. Pass `mode: DateRangeFilter::ModeDate` for a date column. `icon`, `limitUntilToToday`, `fromLabel`, `untilLabel`, `fromField` and `untilField` adjust the fields, and `showIndicators: false` keeps Filament's default indicator.

## Vite Theme Integration

Instead of loading the theme as a separate `<link>` tag, you can import it into your panel's Vite-compiled stylesheet. You get one CSS bundle, Northwestern design tokens as Tailwind v4 utility classes, and the ability to override theme styles in your own CSS.

```bash
php artisan northwestern-theme:install
```

The command creates a panel theme CSS file if you don't have one, adds the Northwestern theme `@import` after the Filament base import, and optionally adds the design tokens. Then turn off automatic asset registration so the CSS doesn't load twice, and build:

```php
NorthwesternTheme::make()
    ->withoutAssetRegistration()
```

```bash
npm run build
```

### Tailwind v4 Design Tokens

The design tokens need **Tailwind CSS v4+**, because they use the `@theme` syntax. The core theme CSS works with any Tailwind version.

```html
<div class="bg-nu-purple-100 text-white">Purple background</div>
<span class="text-nu-gold">Gold accent text</span>
<div class="border border-nu-black-20">Subtle border</div>
<h2 class="font-nu-display text-nu-purple-100">Serif heading</h2>
```

| Group             | Examples                                                                                  |
| ----------------- | ----------------------------------------------------------------------------------------- |
| Purple scale      | `nu-purple-10` through `nu-purple-160`                                                    |
| Grays             | `nu-black-10`, `nu-black-20`, `nu-black-50`, `nu-black-80`, `nu-black-100`                |
| Brand colors      | `nu-green`, `nu-teal`, `nu-blue`, `nu-yellow`, `nu-gold`, `nu-orange`                     |
| Dark brand colors | `nu-dark-green`, `nu-dark-teal`, `nu-dark-blue`, etc.                                     |
| Semantic colors   | `nu-success`, `nu-info`, `nu-warning`, `nu-danger`                                        |
| Fonts             | `font-nu-body` (Akkurat Pro), `font-nu-heading` (Poppins), `font-nu-display` (Noto Serif) |

The palette, fonts and radius come from [`@nu-appdev/northwestern-tokens`](https://github.com/NIT-Administrative-Systems/northwestern-tokens), which this package bundles into `dist/` at build time. You don't install the npm package yourself.

### Tokens Without Filament

`dist/tokens.css` contains only the Northwestern `@font-face` rules and the `--nu-*` custom properties, with no Filament selectors. Use it on pages that render outside a panel, such as an error layout, together with the [footer component](#outside-a-panel). Inside a panel you don't need it: `dist/theme.css` already includes it.

`dist/tokens.css` still has the older Rich Black tints from `@nu-appdev/northwestern-tokens`. `dist/theme.css` overrides `--nu-black-80`, `--nu-black-50`, `--nu-black-20` and `--nu-black-10` with the [current palette](https://www.northwestern.edu/brand/visual-identity/color-palettes/), the same values as `Colors::RICH_BLACK_*`.

## Customizing Views

To change the markup of the environment indicator, impersonation banner, footer or lockup, publish the views:

```bash
php artisan vendor:publish --tag=northwestern-filament-theme-views
```

This copies these templates to `resources/views/vendor/northwestern-filament-theme/`:

- `environment-indicator.blade.php`: the environment badge and border
- `impersonation-banner.blade.php`: the impersonation session banner
- `footer.blade.php`: the institutional footer
- `components/footer.blade.php`, `components/impersonation-banner.blade.php` and `components/lockup.blade.php`: the Blade components for pages outside a panel
- `social-icon.blade.php`: the "Connect" icons
- `wordmark.blade.php`: the inline dept 4.0 wordmarks

The required footer links come from the `RequiredLink` enum, not from the view.

## External CDN Dependency

The theme loads fonts and the favicon from Northwestern's CDN (`common.northwestern.edu/dept/4.0/`); the wordmark and footer icons are inline SVG. If your environment restricts outbound requests or enforces a strict CSP, allowlist `https://common.northwestern.edu`. Akkurat Pro is licensed for central hosting by the university only, so the fonts always load from the CDN and are never bundled into this package.

## Upgrading

See [UPGRADING.md](UPGRADING.md) for migration guides between major versions.

## License

The MIT License (MIT). Please see [LICENSE](LICENSE) for more information.
