# STAATUS Content Ideas

Shared source of truth for STAATUS content ideas — Teo + Conor.
Fed daily from the 7 approved Instagram Saved Collections on **@staatusstudios**.
The dashboard reads from this repo.

## Included @staatusstudios collections (priority order)

Process newest saves across all 7 collections first, then catch up on the backlog (~20/day) in this order:
1. `For posts` (collaborative)
2. `PRODUCT SHOTS` (collaborative)
3. `a new raw hope for what we wanna do` (collaborative)
4. `UGCs????` (private)
5. `STAATUS CONTENT IDEAS` (collaborative)
6. `Ad Ideas` (private)
7. `Inspo` (private)

**Excluded (leave for future brand/product/personal pages):**
`Business`, `BRAND HELP`, `PRODUCT DESIGNS INSPO`, `Graphics and shi`,
`Staatus Product Ideas`, `manu`, `Self improvement`, `Fasion`.

## Automatic collection-to-tag mapping

Keep each item's collection name(s) in `COLLECTION` (comma-separated if saved in multiple included collections), and always include these matching micro-themes:
- Saved in `UGCs????` -> include `UGC` in `MICRO-THEMES`
- Saved in `Ad Ideas` -> include `Ad Ideas` in `MICRO-THEMES`
- Saved in `PRODUCT SHOTS` -> include `Product Pictures` in `MICRO-THEMES`

## How it works

1. Each night (~9pm ET), an agent pulls from the 7 approved collections and diffs
   against `processed-shortcodes.json`. Only new/unprocessed saves get processed.
2. Each new post is inspected (transcript, on-screen text, stored visual summary)
   and tagged with the STAATUS system below plus its source `COLLECTION`.
3. Entries land in `entries/YYYY-MM-DD-<person>.md`, one file per night per person,
   in a single batched commit. `processed-shortcodes.json` is updated in the same commit.
4. If a night is missed, entries queue and ride along in the next commit. Nothing is lost.

## Entry format

- TITLE: (2-5 plain words)
- SOURCE: (clean Instagram link)
- ACCOUNT: (@handle)
- COLLECTION: (comma-separated collection name(s) from the 7 above)
- VISUAL & AUDIO BREAKDOWN: (2-3 sentences: shot-by-shot visuals, on-screen text, audio)
- THEMES: (pick 1-3)
- MICRO-THEMES: (all existing ones that fit, including mapped collection micro-themes)
- NEW MICRO-THEME SUGGESTION: (only if nothing existing fits well)
- LOCATION: (pick 1-2)

## Tagging system

**Themes:** Aesthetically Lavish, Authentic, Dreaming Big, European Warmth, Intimacy,
Present (appreciating the mundane in the moment), Rebellious (going against the
norm/classical), Young Energy

**Micro-themes:** Ad Ideas, BTS, Can Post Immediately, Clever Editing (Steven Womback Style),
Digital Devices, Doing an Activity, Embarrassing Ourselves, Fun Challenge,
Girl is the Boss, Idea for YT, Instagram Specific, Need Group,
Photoshoot Content (when we're shooting for photoshoots), Product Pictures,
Retro Digital Devices, Shadows, Sharing Sauce, Side Quest, So GenZ,
Something New We Can Learn, Text Over Screen, TikTok Dance, UGC, Winter Only

**Locations:** Anywhere, Arcade, Balcony, Bar, Beach, Coffee Shop, Escalator,
Grocery Store, Gym, Hills, In the Streets, On my PhoneORComputer, Park, Party,
Soccer Field, Studio, Tennis Court, A Location We Need To Find

## Rules

- Dedupe by shortcode, never by position. The processed list lives here so both
  sides share it — whoever runs first marks it, the other side skips it.
- Tag only from the lists above. Suggest a new micro-theme only when nothing fits.
- One commit per night per person. Append-only entry files; don't rewrite history.
