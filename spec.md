# Drill 01 — Layout precision

**Goal:** get from a *written* spec to a matching layout in under 40 minutes.
Real tests give you a design file, but the skill is identical: read exact
values, translate to CSS, don't eyeball.

## How to do it

1. Read this whole file once, then close the tab.
2. Build in `start.html` (or a fresh file of your own).
3. Only when you're finished, open `target.html` alongside and compare.
4. Write down every visual difference. That's your practice list.

Do **not** view the target's source before you build. That defeats the point.

## Self-check when finished

- [ ] 3-column grid collapses to 1 column below 760px
- [ ] Corners are exactly 14px, not "looks about right"
- [ ] Price line is vertically consistent across all three cards
- [ ] "POPULAR" badge overlaps its card's top edge by 10px
- [ ] Buttons sit on the same baseline even though list lengths differ
      (hint: flexbox `margin-top: auto`)
- [ ] At 360px wide nothing overflows horizontally

---

# The spec

Every value below is deliberate. Nothing is approximate.

## Page

- Background `#f5f8f8`, text `#132033`
- Font: system UI stack — `-apple-system, "Segoe UI", Roboto, sans-serif`
- Wrapper: `max-width: 960px`, centred, `padding: 56px 24px`

## Intro block

| Element | Spec |
|---|---|
| Eyebrow | 12px, `letter-spacing: .14em`, uppercase, `#0e7c6b`, margin-bottom 12px |
| Heading `h2` | 32px / 1.15, weight 700, `letter-spacing: -.02em`, margin `0 0 10px` |
| Lead paragraph | 16px / 1.6, `#4a5a6e`, `max-width: 58ch`, margin `0 0 36px` |

## Grid

`display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px;`

## Card

| Property | Value |
|---|---|
| Background | `#fff` |
| Border | `1px solid #e3e8ee` |
| Radius | `14px` |
| Padding | `26px 24px 24px` |
| Layout | flex column, `position: relative` |
| Hover | `translateY(-2px)`, border `#0e7c6b`, transition `.2s ease` |

**Featured card** (middle): border `#0e7c6b`, `box-shadow: 0 10px 30px rgba(14,124,107,.12)`

### Card content

| Element | Spec |
|---|---|
| Plan name `h3` | 17px, weight 600, margin `0 0 4px` |
| Plan note | 13px, `#6b7785`, margin `0 0 18px` |
| Price | 30px, weight 700, `#132033`, margin 0 |
| Price suffix `/mo` | 14px, weight 500, `#6b7785` |
| Feature list | `list-style: none`, margin `18px 0 22px`, padding 0, 14px / 1.9, `#4a5a6e` |
| List marker | `✓` in `#0e7c6b`, 8px gap after it |
| Button | 14px, weight 600, padding `11px 18px`, radius `10px`, centred, `margin-top: auto` |

Buttons must align across all three cards regardless of list length.

- **Featured button:** bg `#0e7c6b`, colour `#fff`, no border
- **Other buttons:** bg `#fff`, colour `#0e7c6b`, border `1px solid #cfe0dd`

### Badge — featured card only

- `position: absolute`, `top: -10px`, `right: 18px`
- bg `#e8a33d`, colour `#4a2f00`
- 11px, weight 700, `letter-spacing: .08em`, uppercase
- padding `5px 10px`, radius `999px`
- text: `Popular`

## Responsive — below 760px

- Grid becomes one column, `gap: 16px`
- Heading drops to 26px
- Wrapper padding becomes `40px 18px`
- Everything else identical
