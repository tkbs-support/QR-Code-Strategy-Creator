# QR Code Strategy Creator

Self-contained, offline QR + UTM tracking tools. Each is a **single HTML file** —
double-click to open in a browser. No install, no CDN, no internet required. All
data stays in `localStorage` on the machine that generated it.

| File | For | Tracks |
|------|-----|--------|
| `FoundationsTreeExperts-QR-Tool.html` | **Client tool** — Foundations Tree Experts | USPS EDDM direct mail, one QR **per mail route** |
| `TKBS-Flyer-QR-Tool.html` | **Internal** — TKBS's own posted flyers | Posted flyers, one QR **per posting location** |
| `utm-generator.html` | General-purpose UTM builder (the original) | Any channel; presets + bulk |

## Shared design

Both QR tools use the same engine and the same privacy model:

- **One QR per row** (route / location), bulk-generated from a pasted list.
- **Targeting is anonymized.** The sensitive fields are hashed into an opaque
  `utm_term` code (e.g. `s15hx`). Anyone scanning the flyer sees a meaningless
  tag — the plain-English meaning exists only in the exported CSV legend.
- **Exports:** per-QR PNG, all-QRs `.zip` (hand-rolled store-only ZIP writer),
  and the CSV **tracking legend** (the decoder).
- **Import legend** rebuilds a whole run from its CSV — this is how you move a
  run between computers, since saved runs are per-machine.
- **Data map** — live tree of everything generated, with copy-link/PNG per row.

### UTM scheme

| Param | FTE (direct mail) | TKBS (posted flyers) | Readable? |
|-------|-------------------|----------------------|-----------|
| `utm_source` | `mailer` | `flyer` | fixed |
| `utm_medium` | `qr` | `qr` | fixed |
| `utm_campaign` | `{season}-{year}[-nick]` | `{month}-{year}[-nick]` | ✅ |
| `utm_content` | `{flyer}-{route}` | `{flyer}-{location}` | ✅ |
| `utm_term` | hash of age + income | hash of place type + business type | 🔒 opaque |

## Notes

- Brand tokens are pulled from each site's real source of truth — FTE from
  `global.css` (OKLch spruce/bark), TKBS from the `tkbs-branding` skill
  (Deep Charcoal `#1B2838` + Electric Mint `#00D4AA`).
- The QR library (`qrcode-generator`, MIT) is inlined, so the files work offline.
- USPS EDDM has **no CSV export** (PDF Route Summary only), which is why the FTE
  tool parses a pasted route table instead of offering route autocomplete.
