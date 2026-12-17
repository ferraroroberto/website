# Workshop Website Structure

This website supports multiple workshops driven by a single template page (`workshop.html`) and per-workshop config and data files.

## Structure Overview

The annotated file layout is kept in one place: [layout.md](layout.md). This file covers the workshop-specific parts: the per-workshop config and data shapes, the steps to add a workshop, and the status switches.

## How to Add a New Workshop

### 1. Create the config file
Create `js/config/new-workshop-config.js` using `createWorkshopConfig()` from the base. Only list the values that differ from `js/config/workshop-base.js`. The UTM campaign goes inside `utmParams.campaign` (source/medium come from the base); a flat `utmCampaign` is silently dropped by `buildLumaUrl()`.

```javascript
// js/config/new-workshop-config.js
// Wrap in an IIFE so the local `const WORKSHOP_CONFIG` is scoped here and does
// not collide with the same declaration in the other per-workshop config files
// that index.html loads back-to-back in the same page scope.
(function () {
const WORKSHOP_CONFIG = createWorkshopConfig({
    eventUrl: 'https://luma.com/your-event-id',

    // UTM campaign (source/medium come from the base)
    utmParams: {
        campaign: 'new-workshop'
    },

    title: 'Your Workshop Title',
    subtitle: 'Your workshop subtitle',
    date: 'Your workshop date',
    videoUrl: 'https://www.youtube.com/embed/your-video-id',
    meta: { /* SEO metadata: title, description, ogUrl, ogImage, ... */ }
});

// Make available globally for inline use
if (typeof window !== 'undefined') {
    window.WORKSHOP_CONFIG = WORKSHOP_CONFIG;
    // Named export for the workshop index (single source of truth for shared fields).
    // Slug converted to UPPER_CASE: e.g. 'new-workshop' → WORKSHOP_CONFIG_NEW_WORKSHOP.
    window.WORKSHOP_CONFIG_NEW_WORKSHOP = WORKSHOP_CONFIG;
}
})();
```

### 2. Create data files
Create the benefits and testimonials files using `exposeData()` from `js/data/_export.js`. The name passed to `exposeData()` is the global `main.js` reads — use `BENEFITS_DATA` and `TESTIMONIALS_DATA`:

```javascript
// js/data/new-workshop-benefits.js
const BENEFITS_DATA = [ /* { title, description }, ... */ ];

exposeData('BENEFITS_DATA', BENEFITS_DATA);
```

### 3. Register the slug in workshop.html
Add the slug and its three script paths to the `WORKSHOPS` map inside `workshop.html`:

```javascript
'new-workshop': {
  config: 'js/config/new-workshop-config.js',
  testimonials: 'js/data/new-workshop-testimonials.js',
  benefits: 'js/data/new-workshop-benefits.js'
}
```

### 4. Add a redirect shim
Create `new-workshop.html` for backward-compatible URLs. Include the full SEO `<head>` so link previews and search indexing work on the short URL before the redirect fires — omitting it loses the per-page Open Graph/Twitter meta that the shipped shims carry:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="robots" content="index, follow">
    <title>Your Workshop Title - Roberto Ferraro</title>
    <meta name="description" content="Your workshop description for SEO.">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://www.robertoferraro.net/new-workshop">
    <meta property="og:title" content="Your Workshop Title - Roberto Ferraro">
    <meta property="og:description" content="Your workshop description for social sharing.">
    <meta property="og:image" content="https://www.robertoferraro.net/assets/images/new-workshop-preview.jpg">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Your Workshop Title - Roberto Ferraro">
    <meta name="twitter:description" content="Your workshop description for social sharing.">
    <meta name="twitter:image" content="https://www.robertoferraro.net/assets/images/new-workshop-preview.jpg">
    <link rel="canonical" href="workshop.html?w=new-workshop">
    <!--
      Redirect shim: keeps the short URL working and redirects to the template.
      The SEO <head> above ensures link previews and search indexing work on
      the canonical URL before the redirect fires.
    -->
    <meta http-equiv="refresh" content="0; url=workshop.html?w=new-workshop">
    <script>window.location.replace('workshop.html?w=new-workshop');</script>
</head>
<body>
    <p>Redirecting to the workshop page&hellip; <a href="workshop.html?w=new-workshop">Continue</a>.</p>
</body>
</html>
```

### 5. Update Workshop Index Configuration
Two edits are required: **index.html** and **workshops-index-config.js**.

**5a. Add the config script to index.html** before `workshops-index-config.js` (so the named global is available when that file runs):

```html
<script src="js/config/new-workshop-config.js"></script>
<script src="js/config/workshops-index-config.js"></script>  <!-- already there -->
```

> **Important — IIFE required.** `index.html` loads all per-workshop config files back-to-back as classic `<script>` tags in the same page scope. Each file declares a local `const WORKSHOP_CONFIG`; without an IIFE wrapper the 2nd and 3rd `const` throw `SyntaxError: Identifier 'WORKSHOP_CONFIG' has already been declared`, leaving their `window.WORKSHOP_CONFIG_*` globals undefined. The template in Step 1 already uses an IIFE — keep it when copying to your new config file.

**5b. Add the workshop entry to `js/config/workshops-index-config.js`**. The `title`, `subtitle`, `date`, `duration`, `format`, and `status` fields are derived automatically from the named global you set in Step 1 via the `_field()` helper — do not duplicate them here. Only index-specific fields (`description`, `features`, `price`, `ctaText`, `ctaUrl`, `colorScheme`) belong in this entry. (The `_field()` derivation relies on `window.WORKSHOP_CONFIG_NEW_WORKSHOP` being defined — which only works if the config file uses the IIFE wrapper described in Step 5a above.)

```javascript
{
    id: 'new-workshop',
    slug: 'new-workshop',
    // title/subtitle/date/duration/format/status come from window.WORKSHOP_CONFIG_NEW_WORKSHOP via _field() —
    // they are the single source of truth in the per-workshop config.
    title: _field(window.WORKSHOP_CONFIG_NEW_WORKSHOP, 'title', 'Fallback Title'),
    subtitle: _field(window.WORKSHOP_CONFIG_NEW_WORKSHOP, 'subtitle', 'Fallback subtitle.'),
    date: _field(window.WORKSHOP_CONFIG_NEW_WORKSHOP, 'date', 'Coming Soon'),
    // Index-specific summary fields (not in the per-workshop config shape).
    description: 'One-sentence description for the index card.',
    features: ['Feature 1', 'Feature 2', 'Feature 3', 'Feature 4'],
    duration: _field(window.WORKSHOP_CONFIG_NEW_WORKSHOP, 'duration', '90 minutes'),
    format: _field(window.WORKSHOP_CONFIG_NEW_WORKSHOP, 'format', 'Small group (max 20 participants)'),
    price: 'From €10',
    ctaText: 'Learn More',
    ctaUrl: 'workshop.html?w=new-workshop',
    colorScheme: 'new-workshop',
    status: _field(window.WORKSHOP_CONFIG_NEW_WORKSHOP, 'status', 'active')
}
```

### 6. Add CSS Classes (Optional)
If you want custom styling for your workshop, add CSS classes in `css/workshop-index.css`:

```css
.workshop-card.new-workshop::before {
    background: linear-gradient(90deg, #your-color1, #your-color2);
}

.workshop-cta .cta-button.new-workshop {
    background: linear-gradient(135deg, #your-color1, #your-color2);
}
```

## Workshop Status

The per-workshop config carries a status with one of two values:
- `'active'` - Workshop is available and can be booked
- `'coming-soon'` - Workshop is planned but not yet available

**Workshop page** - `status` and `comingSoonMessage` in `js/config/<slug>-config.js`. `js/main.js` `isBookingOpen()` reads `status`: when it is `'coming-soon'` (or no event URL is set) the booking buttons are disabled and the pricing is replaced by `comingSoonMessage`. To open registration, remove `status` (or set `'active'`) here and set the real event URL.

**Index card** - the entry in `js/config/workshops-index-config.js` reads the same `status` (default `'active'`) from the per-workshop config, so one edit opens registration on the workshop page and the index card together.

## Color Schemes

Each workshop has a unique color scheme:
- `virtual-communication` - Blue gradient
- `personal-branding` - Red/Orange gradient
- `digital-leadership` - Green gradient

## File Naming Convention

- Workshop pages: `workshop-name.html`
- Configuration files: `js/config/workshop-name-config.js`
- Benefits data: `js/data/workshop-name-benefits.js`
- Testimonials data: `js/data/workshop-name-testimonials.js`

## Maintenance

To update workshop content:
1. Edit the appropriate configuration file for workshop details
2. Edit the appropriate data files for benefits and testimonials
3. Update the workshop index configuration if needed
4. All changes will be reflected automatically on the website

## Current Workshops

1. **Virtual Communication** - Active
   - Focus: Mastering virtual meetings and online communication
   - Status: Available for booking

2. **Personal Branding** - Coming soon
   - Focus: Building authentic personal brands in the digital age
   - Status: Coming soon (`status: 'coming-soon'` in `js/config/<slug>-config.js`)

3. **Digital Leadership** - Coming soon
   - Focus: Leading teams effectively in virtual environments
   - Status: Coming soon (`status: 'coming-soon'` in `js/config/<slug>-config.js`)