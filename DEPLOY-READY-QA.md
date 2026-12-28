# Yankee Common Sense — Deploy-Ready QA (Dec 26, 2026)

Status: **Staged in `dev-v1` — awaiting Chris's final approval before publishing.** `current-live-20261226` remains untouched as the read-only backup.

## Ready-for-Muse Files (`yankeecommonsense/dev-v1`)

| File | Bytes | Role / Changes | Drive ID | Drive URL |
| :--- | ---: | :--- | :--- | :--- |
| `index.html` | 16,073 | New England Broadsheet v2 homepage (links `styles.css`, GA4 `G-PGW4TT66ZL`, Cloudflare beacon, canonical, Rich Pin/OG meta, 6 pin-ready 2:3 cards, sponsor slot, $5–9 printable teaser, Beehiiv signup, `id="about"` anchor) | `11I7I8z8ftMoaF8HlUd4DWpboGNc-L8WX` | https://drive.google.com/file/d/11I7I8z8ftMoaF8HlUd4DWpboGNc-L8WX/view?usp=drivesdk |
| `styles.css` | 9,575 | New England Broadsheet design system (`#F7F4EE`, `#14213D`, `#4A5568`, `#B8442A`, Newsreader, Inter, IBM Plex Mono, responsive 2:3 pin cards) | `1BQRxAtZKE6K7Yh6OL6-7SOxPRsslA21t` | https://drive.google.com/file/d/1BQRxAtZKE6K7Yh6OL6-7SOxPRsslA21t/view?usp=drivesdk |
| `sitemap.xml` | 1,774 | 15 valid URLs (added `studded-tires.html` & `yankee-common-sense-media.html`) | `1dMxajQ4FyAnRKWB1XW6_CETRlEjUUI5c` | https://drive.google.com/file/d/1dMxajQ4FyAnRKWB1XW6_CETRlEjUUI5c/view?usp=drivesdk |
| `nobody-wants-another-bot.html` | 7,914 | Fixed broken `about.html` & `contact.html` links (`index.html#about` & `mailto:chrisluckey@muse.ai`) | `1LSQXuDd36F3siadv9_3Um3IPVnVAp4-D` | https://drive.google.com/file/d/1LSQXuDd36F3siadv9_3Um3IPVnVAp4-D/view?usp=drivesdk |
| `amazon.html` | 55,141 | Self-referencing `<link rel="canonical">` added | `1fU5jYCrzYfO6PSeJ7aULVy-yRxTRN783` | https://drive.google.com/file/d/1fU5jYCrzYfO6PSeJ7aULVy-yRxTRN783/view?usp=drivesdk |
| `brands.html` | 40,288 | Self-referencing `<link rel="canonical">` added | `1TKNsD7EFuNTwqg80uhQ6Tk5OWSIFTMsP` | https://drive.google.com/file/d/1TKNsD7EFuNTwqg80uhQ6Tk5OWSIFTMsP/view?usp=drivesdk |
| `studded-tires.html` | 6,359 | Self-referencing `<link rel="canonical">` added | `1qM91hRyZv5kqR8BN-OrV1N9lrhLT3V5J` | https://drive.google.com/file/d/1qM91hRyZv5kqR8BN-OrV1N9lrhLT3V5J/view?usp=drivesdk |

## Automated QA Checks (`index.html` & `styles.css`)

- Style rules: `0` standalone `and`, `0` `, &`, `0` `— &`.
- Legacy CSS removed: `christmas-2026.css` absent from both files.
- Monetization hygiene: `0` Amazon Influencer video nudges or TikTok seller prompts.
- Analytics preserved: GA4 (`G-PGW4TT66ZL` + `amazon_outbound_click` listener) & Cloudflare Web Analytics beacon (`65eda03689a945d89d19263f8fb1df9f`).
- Anchor check: `footer#about` present in `index.html` so `nobody-wants-another-bot.html` (`index.html#about`) resolves cleanly.
- Canonical check: self-referencing `https://yankeecommonsense.com/` present in `index.html`.
- Note: Use the exact Drive IDs above when pushing live (earlier unpatched duplicates remain in `dev-v1` for manual cleanup if desired).
