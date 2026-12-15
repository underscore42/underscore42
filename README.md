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
     Per game: 4 shots at 150px in a 2x2 HTML TABLE.
       Tables force 2-per-row on mobile (inline <p> images collapse to a
       single column on narrow phones); fixed 150px keeps pixel art crisp.
       GitHub adds faint cell borders + 2nd-row shading — can't be removed.
     GIF banners stay as centered single images.
     Ch3 screenshot filenames are GUESSES (Ch2 pattern) — verify.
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

## Classic Arcade

### [Asteroids Neo](https://github.com/underscore42/ngpc-asteroids-neo) ⭐4
Rock-blaster rebuilt for NGPC — drift physics, waves, Old-School mode, Konami-code retro palette. First carts hand-flashed (5 so far); box / cart / sticker art in [`/media`](https://github.com/underscore42/ngpc-asteroids-neo/tree/main/media).
<table>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-asteroids-neo/main/media/asteroids_neo_cover.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-asteroids-neo/main/screenshots/asteroids-01.png" width="150"></td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-asteroids-neo/main/screenshots/asteroids-02.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-asteroids-neo/main/screenshots/asteroids-03.png" width="150"></td>
</tr>
</table>

### [Q*bert](https://github.com/underscore42/ngpc-qbert) ⭐1
Q*Bert with Coily on your tail.
<table>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-qbert/main/screenshots/title.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-qbert/main/screenshots/gameplay.png" width="150"></td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-qbert/main/screenshots/qbert-0004.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-qbert/main/screenshots/qbert-0005.png" width="150"></td>
</tr>
</table>

### [Frogger Neo or Arcade or Coleco VFD](https://github.com/underscore42/ngpc-frogger-neo)
Okay, it's FROGGER, just I couldn't make a decision. There are three ROMs in the release folder. Your choice, Classic Arcade, NGPC layout and Coleco VFD inspired Atomic play. Yes, it's the Multi-verse of Frogger.
<table>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-frogger-neo/main/screenshots/title.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-frogger-neo/main/screenshots/frogger-neo.png" width="150"></td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-frogger-neo/main/screenshots/frogger-arcade.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-frogger-neo/main/screenshots/frogger-vfd.png" width="150"></td>
</tr>
</table>

### [BLUE PRINT](https://github.com/underscore42/ngpc-blueprint)
I grew up in a pool hall, which didn't have a lot of games to choose from, I use to play BLUE PRINT all the time.
<table>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-blueprint/main/screenshots/blueprint-0000.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-blueprint/main/screenshots/blueprint-0001.png" width="150"></td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-blueprint/main/screenshots/blueprint-0002.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-blueprint/main/screenshots/blueprint-0003.png" width="150"></td>
</tr>
</table>

## Blockers

### [Tutankham](https://github.com/underscore42/ngpc-tutankham) ⭐2
I couldn't get Brendan Fraser to cameo, sorry.
<table>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-tutankham/main/screenshots/tutankham-0000.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-tutankham/main/screenshots/tutankham-0002.png" width="150"></td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-tutankham/main/screenshots/tutankham-0003.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-tutankham/main/screenshots/tutankham-0004.png" width="150"></td>
</tr>
</table>

### [ペング / Pengu](https://github.com/underscore42/pengu)
氷のブロックを押して、スノービーを潰す。南極の名作へのオマージュ。
ゲーム内は全部カタカナ。四つのフィールド、倒し方は三通り —
ブロックで潰す、タマゴのうちに砕く、壁に押しつけて凍らせて踏む。

<sub>Push ice blocks, squash the Sno-Bees. Four fields, three ways to kill.
Menus and HUD entirely in katakana — it seemed right.</sub>
<table>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/pengu/main/screenshots/pengu-0000.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/pengu/main/screenshots/pengu-0001.png" width="150"></td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/pengu/main/screenshots/pengu-0002.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/pengu/main/screenshots/pengu-0006.png" width="150"></td>
</tr>
</table>

### [ペング2 / Pengu 2: オキナワのゆめ](https://github.com/underscore42/pengu2)
砂のブロックを押して、赤いカニを潰す。ヤシの葉かげにカニが隠れる。
カニは海からやってくる。パイナップルを取ると葉が舞い上がる。

<sub><b>Beta.</b> Not a reskin — palm trunks you can't move, and fronds on the
second scroll plane drawn <em>over</em> the sprites, so crabs hide under the
canopy. Every palm has its own canopy shape. Crabs come in from the sea, and
a pineapple blows the leaves clear for a moment. Same penguin, wrong hemisphere.</sub>
<table>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/pengu2-okinawa-yume/main/screenshots/pengu2-0000.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/pengu2-okinawa-yume/main/screenshots/pengu2-0001.png" width="150"></td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/pengu2-okinawa-yume/main/screenshots/pengu2-0004.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/pengu2-okinawa-yume/main/screenshots/pengu2-0005.png" width="150"></td>
</tr>
</table>

---

## Shoot'em Ups

<p align="center">
  <img src="https://raw.githubusercontent.com/underscore42/ngpc-rtype-trilogy/main/screenshots/animated/anim.gif?v=2" alt="R-Type Neo gameplay" width="160">
</p>

### [R-Type - Pocket Trilogy](https://github.com/underscore42/ngpc-rtype-trilogy) ⭐1
Side-scrolling shooter. The completed **Pocket Trilogy**. Includes all three chapters and the Epilogue, 35 zones total. 
<table>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-rtype-trilogy/main/screenshots/trilogy.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-rtype-trilogy/main/screenshots/animated/anim.gif?v=3" width="150"></td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-rtype-trilogy/main/screenshots/bw/bwanim.gif?v=3" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-r-type-ch2-bydo-incursion/main/screenshots/gameplay.png" width="150"></td></tr>
</table>

> Or if you prefer individual chapters <br>
>     [R-Type Neo — Chapter 1: Star Rise](https://github.com/underscore42/ngpc-r-type-ch1-star-rise) <br>
>     [R-Type Neo — Chapter 2: Bydo Incursion](https://github.com/underscore42/ngpc-r-type-ch2-bydo-incursion) <br>
>     [R-Type Neo — Chapter 3: Star Fall](https://github.com/underscore42/ngpc-r-type-ch3-star-fall) <br>

### [Last Resort Neo](https://github.com/underscore42/ngpc-last-resort) ⭐1
Side-scrolling shooter: engage ground and air units. Multiple weapon types, pulse and rapid fire, orbiting battle pod just like the arcade.
<table>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-last-resort/main/screenshots/lastresort-0021.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-last-resort/main/screenshots/lastresort-0040.png" width="150"></td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-last-resort/main/screenshots/lastresort-0029.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-last-resort/main/screenshots/lastresort-0000.png" width="150"></td>
</tr>
</table>

---

## Puzzle

### [Super Puzzle Fighter II Turbo: SNK vs CAPCOM](https://github.com/underscore42/ngpc-super-puzzle-fighter-turbo-II-snk-vs-capcom) ⭐4
Gem-matching puzzle battler — 11-fighter roster, story + endless modes. Work to figure out the devkit.
<table>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-super-puzzle-fighter-turbo-II-snk-vs-capcom/main/snaps/cotton_n_silk-0001.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-super-puzzle-fighter-turbo-II-snk-vs-capcom/main/snaps/cotton_n_silk-0004.png" width="150"></td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-super-puzzle-fighter-turbo-II-snk-vs-capcom/main/snaps/cotton_n_silk-0003.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/ngpc-super-puzzle-fighter-turbo-II-snk-vs-capcom/main/snaps/cotton_n_silk-0002.png" width="150"></td>
</tr>
</table>

---

## Sports

### [Air Hockey](https://github.com/underscore42/airhockey)
Original. Top-down air hockey, you against the CPU, first to 3. Roll the D-pad in circles to wind up a shot. Every match starts with the ice resurfacer doing its laps. Physics borrowed from La Catrina's pinball engine. Consider it a "hey, I'm back" release.
<table>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/airhockey/master/screenshots/airhockey-0002.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/airhockey/master/screenshots/airhockey-0003.png" width="150"></td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/underscore42/airhockey/master/screenshots/airhockey-0000.png" width="150"></td>
<td><img src="https://raw.githubusercontent.com/underscore42/airhockey/master/screenshots/airhockey-0001.png" width="150"></td>
</tr>
</table>

---

## Racing
### [WipeOut Pocket](https://github.com/underscore42/ngpc-wipeout)

Anti-gravity racing, still leveraging those physic. A raster road at 60 fps, 3 ships, 3 tracks (Hakone Pass, Osaka Bay Night, Sakurajima Ash), speed pads, and CPU ships that bump you, mine your lane and drop back behind you to line up a rocket. Stack up to three items, barrel roll out of trouble. Will need to tune a bit on hardware, still have some CPU cycles to spare. Hmmm... how to make head-to-head next?

<table> <tr> <td><img src="https://raw.githubusercontent.com/underscore42/ngpc-wipeout/main/screenshots/wipeout-0000.png" width="150"></td> <td><img src="https://raw.githubusercontent.com/underscore42/ngpc-wipeout/main/screenshots/wipeout-0007.png" width="150"></td> </tr> <tr> <td><img src="https://raw.githubusercontent.com/underscore42/ngpc-wipeout/main/screenshots/wipeout-0016.png" width="150"></td> <td><img src="https://raw.githubusercontent.com/underscore42/ngpc-wipeout/main/screenshots/wipeout-0018.png" width="150"></td> </tr> </table>

---

## What was I thinking

### [Zork I](https://github.com/underscore42/ngpc-zork-one) ⭐1
The text-adventure classic, parser and all, on a handheld. This was the second stupidest idea I came up with.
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

---

## Coming Soon

<p align="center">
  <img src="https://raw.githubusercontent.com/underscore42/ngpc-rtype-trilogy/main/screenshots/bw/bwanim.gif?v=2" alt="R-Type Neo — Pocket Trilogy title screen" width="160">
</p>

> **Update, November 2026.** Sorry for the radio silence, and thanks for the check-ins. I’m all good. Had some troubles, but I’m back at it: everyone’s healthy again, we moved unexpectedly, and I had to rebuild a laptop.

> **Update, December 2026.** New SSD on the laptop, build tree restored, Air Hockey as a "proof of life".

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
built as a what-could-have-been. La Catrina, Sidewinder and Air Hockey are original IP.</sub>

<p align="center"><sub>🍔🍟🥤🧸 No tip jar — but if one gave you more fun than a Happy Meal would've, maybe send a bit where it might actually do some good:</sub></p>

<p align="center"><sub><a href="https://www.psp.org/ways-to-give">CurePSP</a> · <a href="https://victoriahospice.org/donate">Victoria Hospice</a> · <a href="https://www.hospicesouthland.org.nz/about-us/donation/">Hospice Southland</a></sub></p>
