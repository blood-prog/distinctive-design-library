<p align="center"><img src="assets/banner.jpg" alt="Five posts made with the Distinctive Design skill" width="100%"></p>

<h1 align="center">Distinctive Design Library</h1>

<p align="center"><b>A design skill for AI agents that commits to a point of view.</b><br>
With a growing library of styles for social media in Arabic, French and English.</p>

<p align="center"><a href="#test-results">Test results</a> · <a href="#how-it-works">How it works</a> · <a href="#install">Install</a> · <a href="#contributing">Contributing</a></p>

---

## Why

AI designs often look alike because the safest option wins at every step. This skill asks for a few strong decisions and keeps everything else quiet.

> **Evidence first, library second, chance third.**

## Test results

Posts generated with the skill during early testing.

### Different briefs, different looks

<table>
<tr>
<td width="33%" align="center" valign="top"><img src="assets/tests/aurora.jpg" alt="Aurora One headphone ad"><br><sub><b>Aurora gradient</b><br>Product ad, concept render</sub></td>
<td width="33%" align="center" valign="top"><img src="assets/tests/grunge.jpg" alt="Noise Night open mic poster"><br><sub><b>Grunge</b><br>Event poster</sub></td>
<td width="33%" align="center" valign="top"><img src="assets/tests/nouveau.jpg" alt="Keats quote with a blue iris"><br><sub><b>Art Nouveau</b><br>Quote post</sub></td>
</tr>
<tr>
<td width="33%" align="center" valign="top"><img src="assets/tests/sheglam.jpg" alt="Feel alive blush ad"><br><sub><b>Aurora gradient</b><br>Unofficial SHEGLAM concept ad</sub></td>
<td width="33%" align="center" valign="top"><img src="assets/tests/lila.jpg" alt="Lila Social Club party invitation"><br><sub><b>Time as layout</b><br>Party invitation</sub></td>
</tr>
</table>

### One chess club, five directions

<table>
<tr>
<td width="33%" align="center" valign="top"><img src="assets/tests/chess-blueprint.jpg" alt="Chessmates blueprint post"><br><sub><b>Blueprint</b></sub></td>
<td width="33%" align="center" valign="top"><img src="assets/tests/chess-label.jpg" alt="Chessmates wall label post"><br><sub><b>Wall label</b></sub></td>
<td width="33%" align="center" valign="top"><img src="assets/tests/chess-ticket.jpg" alt="Chessmates ticket and ledger post"><br><sub><b>Ticket and ledger</b></sub></td>
</tr>
<tr>
<td width="33%" align="center" valign="top"><img src="assets/tests/chess-weather.jpg" alt="Chessmates weather report post"><br><sub><b>Weather telegram</b></sub></td>
<td width="33%" align="center" valign="top"><img src="assets/tests/chess-recipe.jpg" alt="Chessmates tournament template"><br><sub><b>Recipe card</b><br>Tournament template</sub></td>
</tr>
</table>

## How it works

| Step | What happens |
|---|---|
| **Read** | If you give a logo, product photo or brand colors, the brand leads and no dice are rolled. |
| **Study** | It opens reference images for a style and writes down that style’s “DNA”, without copying any artwork. |
| **Roll** | With no brand, a seeded dice method picks what is still open: metaphor, hero, palette, layout and more. |
| **Enliven** | It adds a line of movement, a light source and other signs of life. |
| **Check** | Legibility, a clear entry point, correct facts and the right script never bend. |

## Install

The skill is one file: [`skills/distinctive-design/SKILL.md`](skills/distinctive-design/SKILL.md).

**Claude Code**

```bash
git clone https://github.com/blood-prog/distinctive-design-library.git
mkdir -p ~/.claude/skills
cp -r distinctive-design-library/skills/distinctive-design ~/.claude/skills/
```

**Claude app:** zip the `distinctive-design` folder and upload it from the Plugins page (Add → Upload plugin).

**Other agents:** copy the folder into your agent’s skills folder.

**Inspiration library:** the skill looks in Google Drive under `Design-skill > design inspiration styles`, one folder per style. Create your own with the same names. Without Drive access, it says so and works from general knowledge of the style.

Then ask, for example:

```
Design a 4:5 post announcing our open mic night on 15 January. Grunge style.
```

## Layout

```
skills/                  the skill
library/<style>/         style.md: what the style does, in words
docs/                    platform sizes and the example record
```

## Status

Early. The style notes in [`library/`](library) are still blank, and original Arabic, French and English examples are still to come. The tests above are in English.

## Contributing

One style or one fix per pull request. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE). Brand names and product imagery belong to their owners; the brand concept shown is not affiliated with or endorsed by them.
