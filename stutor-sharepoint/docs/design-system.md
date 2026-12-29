# Design system

One palette, one type pairing and one set of components are shared by the SharePoint pages, all three Power Apps and the notification emails, so the site reads as one product.

## Colour

| Role | Colour | Hex | Contrast |
| --- | --- | --- | --- |
| Primary (buttons, headers, hero band) | Deep teal | `#0F4D57` | 9.5:1 on white |
| Accent (links, secondary buttons) | Teal | `#2A6E73` | 5.9:1 on white |
| Tint (chips, selected states, cards) | Pale teal | `#E3EEEC` | deep teal text 8.0:1 |
| Page background | Warm off-white | `#F6F4EF` | ink text 14.2:1 |
| Body text | Ink | `#13262F` | 14.2:1 on off-white |
| Secondary text | Muted | `#56676C` | 5.9:1 on white |

Every text pairing passes WCAG 2.2 AA (4.5:1). Status colours (amber, green, red) appear only in status pills.

In Power Apps, the palette is defined once in **App.Formulas**, for example:

```
cPrimary = ColorValue("#0F4D57");
cAccent  = ColorValue("#2A6E73");
cTint    = ColorValue("#E3EEEC");
cBg      = ColorValue("#F6F4EF");
cInk     = ColorValue("#13262F");
```

## Typography and components

- **Headings:** serif; **body:** clean sans-serif
- **Primary button:** deep-teal pill, white text, one per section
- **Card:** white, rounded corners, soft shadow
- **Status pill:** amber Pending, green Approved, red Rejected
- **Step bar:** numbered steps, completed steps filled teal
- **Logo:** single-colour white wordmark on dark navy or deep-teal bands
- **Touch targets:** at least 40 × 40 px
