<!-- Profile README for github.com/underscore42
     Repo named "underscore42", file README.md.
     Title card: "So Not Kansai - Card.png" lives in the ROOT of this repo.
       It's PORTRAIT. It sits in the intro table's right cell with NO width
       attributes — the left cell is width="60%", so the card takes the
       remaining 40% and GitHub's max-width:100% scales it to fit.
       To resize it, change the LEFT cell percentage, not the image.
       Card art is Steven's own Kiyomizu-dera photo — credited under it.
       Filename has spaces — the raw URL must use %20. If you rename it to
       so-not-kansai-card.png, update the <img src> below.
       NOTE: cell contents are HTML, not Markdown — GitHub does not render
       *italics* or `backticks` inside a <td>. Use <em>/<code>/<br>.
       The real-hardware shots are a NESTED table inside the left cell,
       dropped to 180px so left+card stays under the README render width.
     Per category: a 4-wide HTML table, one cell per game: a GIF (the game's
       own, or cards/<repo>.gif in this repo, cycling its screenshots), the
       name, the live star badge. Name and GIF both link to the repo.
       No blurbs, except Zork, which keeps its own section.
       To add a game: make cards/<repo>.gif (160x152, about 1.4 s a frame)
       and add a <td> to its category's table, 4 to a row.
     Status markers: ✅ released · 🧪 proof of concept · 🚧 work in progress.
     Branches: qix and airhockey are on master; everything else is main.
     Christmas 2026 repos (qix, ngpc-kns, ngpc-rally, kns-gpr,
       ski-plane-flight-sim) must be PUBLIC before this goes up, or their
       raw.githubusercontent images show as broken links.
     GIF banners stay as centered single images.
     GIFs (anim.gif colour gameplay, bwanim.gif b/w Trilogy title) live in
     ngpc-rtype-trilogy/screenshots/{animated,bw}/. The ?v=2 on each URL
     busts GitHub's image-proxy cache; bump it if a GIF is replaced.
     WHEN THE DOMAIN IS LIVE, enable:
       🌐 [sonotkansai.com](https://www.sonotkansai.com) · ✉️ steven@sonotkansai.com
-->

# So Not Kansai — Neo Geo Pocket homebrew

<table>
<tr>
<td valign="top" width="60%">

Embedded engineer by day (kernel security, IoT → edge). Into the Neo Geo Pocket Color <em>way</em> too much by night.
<br><br>
Built with the Toshiba TLCS-900H toolchain on the ameliandev NGPC framework, tested in Mednafen and on real hardware, flash-cart ready. If not obvious, I'm leveraging modern tools.
<br><br>
<em>Steven MacDonald · <code>underscore42</code> · Bucklands Beach, NZ (UTC+12)</em>
<br>
📝 <a href="https://underscore42.github.io">Studio site &amp; blog</a> · cart shop — <em>coming soon.</em>
<br>
✉️ steven@sonotkansai.com

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/underscore42/ngpc-asteroids-neo/main/media/asteroids-real-hardware.png" alt="Asteroids Neo on silicon" width="180"></td>
    <td><img src="https://raw.githubusercontent.com/underscore42/ngpc-asteroids-neo/main/media/asteroids-real-carts.png" alt="Asteroids Neo carts" width="180"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub><b>Actual silicon, actual carts. Shockingly, it really works.</b> — Asteroids Neo running on real NGPC hardware.</sub></td>
  </tr>
</table>

</td>
<td valign="top" align="center">
<img src="https://raw.githubusercontent.com/underscore42/underscore42/main/So%20Not%20Kansai%20-%20Card.png" alt="Studio So Not Kansai card — cherry tree at Kiyomizu-dera, Kyoto">
<br>
<sub><em>Kiyomizu-dera, Kyoto — my own photo transformed to ink sketch with paint dot net. Yes, I know that I took it in Kansai</em></sub>
</td>
</tr>
</table>

---

## 🥊 Boxing Day 2026 release

**[Generic Polygon Boxing](https://github.com/underscore42/generic-polygon-boxing)** — a Boxing Day release, cue'd up early. Pre-rendered polygon boxers, side on, four opponents and a belt. Jab, hook, uppercut, block, duck. Pick your weight class.

---

## The games

✅ released · 🧪 proof of concept · 🚧 work in progress

| Genre | Games |
|---|---|
| [Arcade](#arcade) | [Asteroids Neo](https://github.com/underscore42/ngpc-asteroids-neo) · [Q*bert](https://github.com/underscore42/ngpc-qbert) · [Frogger](https://github.com/underscore42/ngpc-frogger-neo) · [BLUE PRINT](https://github.com/underscore42/ngpc-blueprint) · [QIX](https://github.com/underscore42/qix) ·  [Demolition](https://github.com/underscore42/demolition) |
| [Blockers](#blockers) | [Tutankham](https://github.com/underscore42/ngpc-tutankham) · [Pengu](https://github.com/underscore42/pengu) · [Pengu 2](https://github.com/underscore42/pengu2-okinawa-yume) |
| [Shoot'em Ups](#shootem-ups) | [R-Type Pocket Trilogy](https://github.com/underscore42/ngpc-rtype-trilogy) · [Last Resort Neo](https://github.com/underscore42/ngpc-last-resort) · [REDXEHT](https://github.com/underscore42/redxeht) 🧪 · [DEEHPLIS](https://github.com/underscore42/deehplis) 🧪 |
| [Puzzle](#puzzle) | [Super Puzzle Fighter II Turbo](https://github.com/underscore42/ngpc-super-puzzle-fighter-turbo-II-snk-vs-capcom) |
| [Sports](#sports) | [Air Hockey](https://github.com/underscore42/airhockey) · [Generic Polygon Boxing](https://github.com/underscore42/generic-polygon-boxing) 🥊 |
| [Racing](#racing) | [WipeOut Pocket](https://github.com/underscore42/ngpc-wipeout) · [KNS Racing](https://github.com/underscore42/ngpc-kns) · [Southern Cross Rally](https://github.com/underscore42/ngpc-rally) · [KNS : GPR](https://github.com/underscore42/kns-gpr)🧪 |
| [What was I thinking](#what-was-i-thinking) | [Zork I](#zork-i) · [SKI PLANE](https://github.com/underscore42/ski-plane-flight-sim)🧪 |
| [Coming Soon](#coming-soon) | La Catrina · Sidewinder |

---

## Arcade

<table>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/ngpc-asteroids-neo"><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/cards/ngpc-asteroids-neo.gif" width="160" alt="Asteroids Neo"></a><br><a href="https://github.com/underscore42/ngpc-asteroids-neo"><b>Asteroids Neo</b></a><br><img src="https://img.shields.io/github/stars/underscore42/ngpc-asteroids-neo?style=social" alt="stars"></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/ngpc-qbert"><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/cards/ngpc-qbert.gif" width="160" alt="Q*bert"></a><br><a href="https://github.com/underscore42/ngpc-qbert"><b>Q*bert</b></a><br><img src="https://img.shields.io/github/stars/underscore42/ngpc-qbert?style=social" alt="stars"></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/ngpc-frogger-neo"><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/cards/ngpc-frogger-neo.gif" width="160" alt="Frogger"></a><br><a href="https://github.com/underscore42/ngpc-frogger-neo"><b>Frogger</b></a><br><img src="https://img.shields.io/github/stars/underscore42/ngpc-frogger-neo?style=social" alt="stars"></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/ngpc-blueprint"><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/cards/ngpc-blueprint.gif" width="160" alt="BLUE PRINT"></a><br><a href="https://github.com/underscore42/ngpc-blueprint"><b>BLUE PRINT</b></a><br><img src="https://img.shields.io/github/stars/underscore42/ngpc-blueprint?style=social" alt="stars"></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/qix"><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/cards/qix.gif" width="160" alt="QIX"></a><br><a href="https://github.com/underscore42/qix"><b>QIX</b></a><br><img src="https://img.shields.io/github/stars/underscore42/qix?style=social" alt="stars"></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/demolition"><img src="https://github.com/underscore42/demolition/blob/main/screenshots/play.gif?raw=true" width="160" alt="Demolition"></a><br><a href="https://github.com/underscore42/demolition"><b>Demolition</b></a><br><img src="https://img.shields.io/github/stars/underscore42/demolition?style=social" alt="stars"></td><td width="25%"></td><td width="25%"></td></tr>
</table>

---

## Blockers

<table>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/ngpc-tutankham"><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/cards/ngpc-tutankham.gif" width="160" alt="Tutankham"></a><br><a href="https://github.com/underscore42/ngpc-tutankham"><b>Tutankham</b></a><br><img src="https://img.shields.io/github/stars/underscore42/ngpc-tutankham?style=social" alt="stars"></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/pengu"><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/cards/pengu.gif" width="160" alt="ペング / Pengu"></a><br><a href="https://github.com/underscore42/pengu"><b>ペング / Pengu</b></a><br><img src="https://img.shields.io/github/stars/underscore42/pengu?style=social" alt="stars"></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/pengu2-okinawa-yume"><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/cards/pengu2-okinawa-yume.gif" width="160" alt="ペング2 / Pengu 2"></a><br><a href="https://github.com/underscore42/pengu2-okinawa-yume"><b>ペング2 / Pengu 2</b></a> 🚧<br><img src="https://img.shields.io/github/stars/underscore42/pengu2-okinawa-yume?style=social" alt="stars"></td>
<td width="25%"></td></tr>
</table>

---

## Shoot'em Ups

<table>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/ngpc-rtype-trilogy"><img src="https://raw.githubusercontent.com/underscore42/ngpc-rtype-trilogy/main/screenshots/animated/anim.gif?v=3" width="160" alt="R-Type Pocket Trilogy"></a><br><a href="https://github.com/underscore42/ngpc-rtype-trilogy"><b>R-Type Pocket Trilogy</b></a><br><img src="https://img.shields.io/github/stars/underscore42/ngpc-rtype-trilogy?style=social" alt="stars"></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/ngpc-last-resort"><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/cards/ngpc-last-resort.gif" width="160" alt="Last Resort Neo"></a><br><a href="https://github.com/underscore42/ngpc-last-resort"><b>Last Resort Neo</b></a><br><img src="https://img.shields.io/github/stars/underscore42/ngpc-last-resort?style=social" alt="stars"></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/redxeht"><img src="https://raw.githubusercontent.com/underscore42/redxeht/main/screenshots/cave1.gif" width="160" alt="REDXEHT"></a><br><a href="https://github.com/underscore42/redxeht"><b>REDXEHT</b></a> 🧪<br><img src="https://img.shields.io/github/stars/underscore42/redxeht?style=social" alt="stars"></td><td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/deehplis"><img src="https://raw.githubusercontent.com/underscore42/deehplis/main/screenshots/play.gif" width="160" alt="DEEHPLIS"></a><br><a href="https://github.com/underscore42/deehplis"><b>DEEHPLIS</b></a> 🧪<br><img src="https://img.shields.io/github/stars/underscore42/deehplis?style=social" alt="stars"></td></tr>
</table>

---

<sub>Single chapters: <a href="https://github.com/underscore42/ngpc-r-type-ch1-star-rise">1: Star Rise</a> · <a href="https://github.com/underscore42/ngpc-r-type-ch2-bydo-incursion">2: Bydo Incursion</a> · <a href="https://github.com/underscore42/ngpc-r-type-ch3-star-fall">3: Star Fall</a></sub>

---

## Puzzle

<table>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/ngpc-super-puzzle-fighter-turbo-II-snk-vs-capcom"><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/cards/ngpc-super-puzzle-fighter-turbo-II-snk-vs-capcom.gif" width="160" alt="Super Puzzle Fighter II Turbo"></a><br><a href="https://github.com/underscore42/ngpc-super-puzzle-fighter-turbo-II-snk-vs-capcom"><b>Super Puzzle Fighter II Turbo</b></a><br><img src="https://img.shields.io/github/stars/underscore42/ngpc-super-puzzle-fighter-turbo-II-snk-vs-capcom?style=social" alt="stars"></td>
<td width="25%"></td><td width="25%"></td><td width="25%"></td></tr>
</table>

---

## Sports

<table>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/airhockey"><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/cards/airhockey.gif" width="160" alt="Air Hockey"></a><br><a href="https://github.com/underscore42/airhockey"><b>Air Hockey</b></a><br><img src="https://img.shields.io/github/stars/underscore42/airhockey?style=social" alt="stars"></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/generic-polygon-boxing"><img src="https://raw.githubusercontent.com/underscore42/generic-polygon-boxing/main/screenshots/gpb.gif" width="160" alt="Generic Polygon Boxing"></a><br><a href="https://github.com/underscore42/generic-polygon-boxing"><b>Generic Polygon Boxing</b></a> 🥊<br><img src="https://img.shields.io/github/stars/underscore42/generic-polygon-boxing?style=social" alt="stars"></td><td width="25%"></td><td width="25%"></td></tr>
</table>

---

## Racing

<table>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/ngpc-wipeout"><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/cards/ngpc-wipeout.gif" width="160" alt="WipeOut Pocket"></a><br><a href="https://github.com/underscore42/ngpc-wipeout"><b>WipeOut Pocket</b></a><br><img src="https://img.shields.io/github/stars/underscore42/ngpc-wipeout?style=social" alt="stars"></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/ngpc-kns"><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/cards/ngpc-kns.gif" width="160" alt="KNS Racing"></a><br><a href="https://github.com/underscore42/ngpc-kns"><b>KNS Racing</b></a><br><img src="https://img.shields.io/github/stars/underscore42/ngpc-kns?style=social" alt="stars"></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/ngpc-rally"><img src="https://raw.githubusercontent.com/underscore42/ngpc-rally/main/screenshots/sim-outback-hairpin.gif" width="160" alt="Southern Cross Rally"></a><br><a href="https://github.com/underscore42/ngpc-rally"><b>Southern Cross Rally</b></a><br><img src="https://img.shields.io/github/stars/underscore42/ngpc-rally?style=social" alt="stars"></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/kns-gpr"><img src="https://raw.githubusercontent.com/underscore42/kns-gpr/main/screenshots/kns-gpr.gif" width="160" alt="KNS : GPR"></a><br><a href="https://github.com/underscore42/kns-gpr"><b>KNS : GPR</b></a> 🧪<br><img src="https://img.shields.io/github/stars/underscore42/kns-gpr?style=social" alt="stars"></td>
</tr>
</table>

---

## What was I thinking

### [Zork I](https://github.com/underscore42/ngpc-zork-one)
✅ <img src="https://img.shields.io/github/stars/underscore42/ngpc-zork-one?style=social" alt="stars" align="absmiddle"> · The text-adventure classic, parser and all, on a handheld. This was the second stupidest idea I came up with.
<table>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-zork-one/main/screenshots/title.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-zork-one/main/screenshots/gameplay.png" width="150"></td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-zork-one/main/screenshots/zork-0007.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-zork-one/main/media/cartidge_mockup.png" width="150"></td>
</tr>
</table>

<table>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/underscore42/ski-plane-flight-sim"><img src="https://raw.githubusercontent.com/underscore42/ski-plane-flight-sim/main/screenshots/ski-plane.gif" width="160" alt="SKI PLANE"></a><br><a href="https://github.com/underscore42/ski-plane-flight-sim"><b>SKI PLANE</b></a> 🚧<br><img src="https://img.shields.io/github/stars/underscore42/ski-plane-flight-sim?style=social" alt="stars"></td>
<td width="25%"></td><td width="25%"></td><td width="25%"></td></tr>
</table>
<sub>KNS : GPR and SKI PLANE GIFs are from the PC simulator, not real hardware.</sub>

---

## Updates, or whatever

> **Update, November 2026.** Sorry for the radio silence, and thanks for the check-ins. I’m all good. Had some troubles, but I’m back at it: everyone’s healthy again, we moved unexpectedly, and I had to rebuild a laptop.

> **Update, December 2026.** New SSD on the laptop, build tree restored, Air Hockey as a "proof of life". Then a Christmas drop: QIX, three racers and a flight sim.

**Cross fingers but I might make my own late ~~October~~ New Year’s target...**

**La Catrina** ... pinball, physics are going well in that. So much respect for those designers of pinball playfields in the 70's, it's a challenge to keep the ball flowing. Going well, should make my ~~October~~ New Year’s release and as physical cartridge.
<br><br>**Sidewinder** also in the pipe, also original IP. A classic but fun take on the shooters of the early 80s. Honestly, just play testing... 128 levels... got make sure it's solid before the 50 cart order production.
<table>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/lacatrina-0020.png" width="80"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/lacatrina-0018.png" width="80"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/lacatrina-0019.png" width="80"></td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/sidewinder-0000.png" width="80"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/sidewinder-0005.png" width="80"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/underscore42/main/sidewinder-0008.png" width="80"></td>
</tr>
</table>

---

<sub>The homages are non-commercial fan works — free ROMs, no carts sold,
built as a what-could-have-been. La Catrina, Sidewinder, Air Hockey, Generic Polygon Boxing, KNS Racing,
Southern Cross Rally, KNS : GPR and SKI PLANE are original IP.</sub>

<p align="center"><sub>🍔🍟🥤🧸 No tip jar — but if one gave you more fun than a Happy Meal would've, maybe send a bit where it might actually do some good:</sub></p>

<p align="center"><sub><a href="https://www.psp.org/ways-to-give">CurePSP</a> · <a href="https://victoriahospice.org/donate">Victoria Hospice</a> · <a href="https://www.hospicesouthland.org.nz/about-us/donation/">Hospice Southland</a></sub></p>
