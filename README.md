# Noirtrade — brand concept

Direction: "noir" read as precision, depth and night. The mark is a geometric **N**
whose diagonal is drawn as two parallel tracks. The second track is the idea: layered
liquidity, a second book under the first, a depth a single line cannot show. It stays
readable as an N at a glance, but no other exchange has that double-track diagonal.

Deliberately avoided: rockets, moons, generic circuit boards, blue fintech gradients,
generic shield-and-globe marks.

## Files

| File | What it is |
|---|---|
| `noirtrade-wordmark.svg` | NOIRTRADE in monoline capitals, original letterforms drawn as paths |
| `noirtrade-mark.svg` | Symbol alone — the double-track N |
| `noirtrade-lockup.svg` | Symbol + wordmark, horizontal lockup (primary) |
| `noirtrade-mark-small.svg` | Simplified symbol for 16–24 px (single thick diagonal) |
| `noirtrade-mark-reversed.svg` | One-colour white version for dark UI |
| `noirtrade-lockup-reversed.svg` | One-colour white lockup for dark UI |
| `exports/noirtrade-mark-{512,256,128,64,32,16}.png` | Symbol, transparent PNG |
| `exports/noirtrade-mark-small-{512,64,32,16}.png` | Small-size symbol, transparent PNG |
| `exports/noirtrade-wordmark-{1024,512}.png` | Wordmark, transparent PNG |
| `exports/noirtrade-lockup-{1024,512,256}.png` | Lockup, transparent PNG |
| `exports/noirtrade-lockup-reversed-{1024,256}.png` | Lockup, white on transparency |
| `exports/noirtrade-mark-reversed-{512,64,16}.png` | Symbol, white on transparency |
| `exports/favicon.ico` | Multi-size favicon (16/32/48) built from the small symbol |

All artwork is original, drawn by me for this project. No third-party fonts and no
stock assets are used anywhere — the wordmark letterforms are constructed paths, so
there is no font licence to track and nothing to attribute.

## Usage notes

- **Clear space**: leave at least the width of one stroke (1/8 of the symbol height) on
  all four sides before any other element.
- **Minimum size**: symbol 16 px, lockup 120 px wide (about 96 px on a 2× display).
  Below 32 px use the simplified symbol — the thin second track merges into the first.
- **Backgrounds**: the full-colour version is the near-black `#101318` for light UI; the
  reversed white version is for dark UI and print. One accent is not used in the master
  files on purpose, so the mark survives any future accent colour.
- **Small detail**: the two verticals overshoot the cap line by a small amount on top,
  which is an optical correction, not a drafting error. It keeps the corners from
  looking short next to the diagonal.
- Print B&W: use the reversed-on-white artwork, i.e. export the same paths in pure black.

## Status

Concept stage, two rounds of revisions included in the quote. Feedback is welcome per
round; I will batch changes and send updated files.