# Trunq brand guidelines

Version 1.0, 15 December 2026. Use this guide with the files in this folder.

## 1. Brand foundation

- **What Trunq is:** a team of AI specialists that watches the money of an Indian retail investor. The money stays with the broker of the customer. Nothing moves without the approval of the customer.
- **Tagline:** A team for your money.
- **Personality:** calm, plain-spoken, watchful, warm, exact.
- **Name:** "Trunq" (say "trunk"). A trunk holds money. The trunk of the elephant carries the load. The pots in the product are "trunqs".

## 2. Logo

- **Primary logo:** the wordmark "trunq" in stencil letters. Each curve is cut from its stem. The stem of the q is the trunk of the elephant. The trunk reaches for one coin.
- **Symbol:** the q and the coin. Use the symbol alone only where the name is already present (app icon, favicon, avatar).
- **Colours:** letters in Ink on light grounds, in White on Ink. The coin is the gold mark (#E7C27A). In the dark theme of the app, use the dark-ui files: letters #E8EDF2, coin #BFAE86. Use the one-colour files for one-colour print and for sizes below 24 px.
- **Clear space:** keep a margin equal to the height of the letter u on all sides.
- **Smallest size:** wordmark 88 px or 22 mm wide. Symbol 16 px or 5 mm high.
- **Do not:** stretch the logo, rotate it, recolour the letters, remove or move the coin, put it on gold, add a shadow or an outline, or set other text beside it as part of the logo.

## 3. Colour

All values are from the Trunq colour and gradient kit (15 December 2026). Trunq has no loud brand colour. The brand is deep ink on calm grounds, with one small gold mark.

| Name | Light | Dark | Use |
|---|---|---|---|
| Ink | #10122A | #E8EDF2 | Logo, headings, every primary button |
| Second line | #4A5068 | #C9CED6 | The quieter second line of a heading |
| Gold mark | #E7C27A | #BFAE86 | The coin in the logo. A mark only |
| Gold text | #7A5300 | | Gold-toned words on white |
| Agent blue | #3A67C9 | #8AB4F8 | Agents: status dot, mentions, "working" |
| Change blue | #3F57C9 | | "Change" label on marketing notes |
| Research teal | #1F7A6E | | "Research" label on marketing notes |
| Up green | #2E7D4F (app #1E7347) | #4CC38A | Money that went up. No other use |
| Down | Ink in the app, #B23A2E on marketing | #E8EDF2 | Money that went down |
| Body text | #3B4057 | #C9CED6 | Paragraphs |
| Meta text | #565B70 | #A3ABB5 | Labels, time stamps |
| Page | #F5F6F8 (marketing #FFFFFF) | #0C1116 | Page ground |
| Card | #FFFFFF | #151B21 | Cards, list groups |
| Soft surface | #F6F7FB | #1C242C | Tiles, notes, inputs |
| Line | #E3E6EF | #27313A | Dividers, card edges |

**Trunq colours.** Each kind of trunq has one colour and one tint.

| Trunq | Colour | Tint | Dark colour | Dark tint |
|---|---|---|---|---|
| Grow over years | #2F7A70 | #E3F1EE | #95B9B8 | #1B3032 |
| Keep safe | #4A6A9E | #E4EBF6 | #A1B2CC | #212C3C |
| Take a chance | #7A5A9E | #EEE7F6 | #B6ABCC | #2B293C |
| Regular income | #8A6D2F | #F4EDDC | #BEB39A | #2F2D24 |
| A goal | #2E6E8E | #E1EEF4 | #94B4C5 | #1A2D39 |

- **Grounds:** Dawn, Lilac, Aqua, Peach and Pink in light. The night ground in dark. Use one ground for each band. Put content on white cards.
- **Rules:** gold is a mark, never a fill, a background or body text. The primary button is ink with a white label. Green is only for money that went up. Agents are blue, never green. Do not use a trunq colour for a different purpose on the same screen.
- CMYK and Pantone values are not set. Get them from the printer proof before the first print job.

## 4. Typography

- **Sans: Figtree** (weights 400, 500, 600). Use it for the product, the interface, figures and labels. Fallback: `system-ui, sans-serif`.
- **Serif: Newsreader** (400, 400 italic, 500). Use it for editorial text: research notes, the Morning Pulse, long reads and campaign headlines. Do not use it in buttons, menus or tables. Fallback: `Georgia, serif`.

| Level | Typeface | Weight | Size | Notes |
|---|---|---|---|---|
| Display | Figtree | 500 | 40 to 76 px | Letter spacing -0.045em |
| Editorial display | Newsreader | 400 | 40 to 72 px | Italic for the second clause |
| Heading | Figtree | 500 | 24 to 32 px | Letter spacing -0.03em |
| Body | Figtree | 400 | 16 to 19 px | Line height 1.5 |
| Reading text | Newsreader | 400 | 18 to 20 px | Line height 1.5 |
| Label | Figtree | 600 | 12 to 13 px | Capitals, letter spacing 0.14em |

Figures are always in Figtree with tabular numerals.

## 5. Imagery

- **Mascot:** Elphas, the line-drawn elephant in ink strokes with one flat blue-grey shape. Do not redraw it in a different style.
- **Icons:** line icons, one stroke weight, Ink.
- **Do not use:** stock photographs of traders, charts as decoration, coins or notes in piles, rockets, bulls and bears.

## 6. Voice

- **Essence:** a steady colleague who tells you only what matters.
- Short sentences. Plain words. The numbers of the customer, not general statements.
- Say what changed, why, and if the customer must do something. "Nothing to do" is a correct message.
- No buy or sell instructions. No tips. No forecasts written as facts.
- Write "your yes" for approval. Write "your broker" for where the money is.

| Do | Do not |
|---|---|
| "Crude up 1.8% overnight. Your Reliance should open higher. Nothing to do." | "Markets are buzzing! Here is what smart investors do next." |
| "Most you can lose: ₹6,200. Place it?" | "Buy this hedge now." |

## 7. Motion and splash

- **Logo reveal (2.4 seconds):** each letter draws itself along its own curve, stem first, then the curve. The letters start 120 ms apart, left to right. Then the trunk unrolls, alone and slower. Then the coin falls onto the trunk. The coin is always last.
- **One motion:** all parts draw. No part slides, fades up, bounces, spins or changes size.
- **Easing:** letters use `cubic-bezier(.2, .7, .2, 1)`, the curve that the website uses. The trunk uses `ease-in-out` for approximately one second.
- **Frequency:** play the reveal one time, on a cold start. Do not loop it in the product.
- **Loader:** only the coin moves, in a 1.6-second loop. The trunk does not move.
- **Reduced motion:** show the finished logo with no movement. The SVG files do this automatically.
- **Splash screen:** Dawn ground in light, night ground in dark, wordmark in the centre, tagline below. On Android 12 and later, use `android12-splash-icon` on an Ink (#10122A) background.

## 8. Files

- `logo/`: wordmark and symbol, SVG and PNG, in Ink, White, dark-ui and one-colour versions.
- `icon/`: app icon (1024, 512, 192), apple-touch-icon (180), favicon (SVG, ICO, 48, 32, 16).
- `social/`: avatar (800) and link preview image (1200 × 630).
- `tokens/`: colours, washes and fonts as CSS variables and JSON.
- `splash/`: splash images for iOS (1290 × 2796) and Android (1080 × 2400), light and dark, and the Android 12 splash icon.
- `motion/`: logo reveal as MP4 (square light, square dark, 9:16), GIF and animated SVG. Loader as animated SVG.

The letters of the logo start from the Outfit typeface (SIL Open Font License) and are redrawn. Speak to your trademark lawyer before you file the logo.
