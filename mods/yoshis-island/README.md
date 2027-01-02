<h2 align="center"><picture><img src="../../assets/flags/usa.png" alt="USA" width="32"></picture> | <a href="LISEZMOI.md"><img src="../../assets/flags/fra.png" alt="FRA" width="32"></a><br><br><a href="../../README.md"><img src="../../assets/headers/en.png" alt="Aladore"></a></h2>

<p align="center"><a href="../../saves/README.md">Saves</a> | <a href="../README.md">Mods</a> | <a href="../../misc/README.md">Misc</a></p>

<h1 align="center">Super Mario World 2:<br>Yoshi's Island<br>Redux<br><br><picture><img src="../../assets/covers/yoshis-island.png" alt="Cover" width="300"></picture><br></h1>

<h2 align="center" id="info">Info</h2>

Global Support, pick the version that fits your ROM:

- USA rev 0, USA rev 1, EUR rev 0, EUR rev 1, JAP rev 0, JAP rev 1, JAP rev 2.

No further adjustments planned unless bugs found.

If you find a bug, please report it.

Do not update from previous versions, apply from scratch.

---

FastROM:

- the main CPU runs the game from fast ROM (Super FX and gameplay unchanged)

Fixes:

- EUR only: lives capped to 255 (the second byte for lives is also used by language selection),
- lives are kept between sessions instead of resetting to 3,
- World 1 Extra (Poochy) goal roulette is no longer rigged,
- intro/artwork colors: different boot colors, and a darker Brown Yoshi,
- swap Red and Pink in-level to match the on-worldmap order,
- Baby Mario's hat on-worldmap fixed to red (from vanilla's brown).

Changes:

- USA only: Japan/PAL button colors,
- Dark Blue restored to 6-1 (mirroring the game's exception that gives Level 6-8 to Green),
- Baby Mario no longer cries (updated graphics),
- Improved SFX: harshest sound effects replaced.

Additions:

- Black Yoshi on Extra Levels,
- White Yoshi on Bonus Levels,
- Cycle through colors on button X press.

Cheats (from Pause screen):

- L+R = finish level (100 points)
- L+A = use highlighted item without using it up
- L+Up/Down = change highlighted item
- L+Right = copy highlighted item to next slot (or add +10 stars if empty)
- L+Left = delete highlighted item

---

Installation:

- **Apply 0-0-redux first**. This is required: it contains the whole hack.
- **Optional**: to restore Baby Mario's crying, apply **0-1-crying-restored <ins>on top of</ins>** the patched ROM from step 1.

**0-1-crying-restored** does not work on its own: it only turns a few bytes back to vanilla, so it must always be applied after 0-0-redux.

---

FastROM notes:

- This is not the same code as [Kandowontu's FastROM](https://www.patreon.com/Kandowontu/posts/yoshis-island-0-79715848) which has issues mainly because it points the Super FX chip at ROM banks that don't exist and also misses some sites. The FastROM for this Redux version has been built from scratch.

---

Credits:

- [Yoshi Color Fix](https://www.romhacking.net/hacks/279/) by [Mattrizzle](https://www.romhacking.net/community/873/) (same concept and color data, new code)
- [Life Saver](https://www.romhacking.net/hacks/6981/) by [racknae](https://www.romhacking.net/community/7556/) (same unused feature finding, new code)
- [No Crying and Improved SFX](https://www.romhacking.net/hacks/3945/) by [Trisma](https://www.romhacking.net/community/4305/) (same code, cleaned up and ported)
- [Japan/PAL Button Colours](https://www.romhacking.net/hacks/7740/) by [Shane](https://www.romhacking.net/community/8063/) (same code)

---

Support:

- Open an Issue on my main [GitHub](https://github.com/aladore384/aladore384/issues) page,
- Join my [Discord](https://aladore.fr/discord) server,
- Send me an Email at contact<span>@</span>aladore.fr but unsure if I will see it,
- Leave a Review on the [RHDN page](https://www.romhacking.net/hacks/9980/) but unsure how to reply to them.

<p align="center"><img src="screenshot-1.png" alt="Black Yoshi" title="Black Yoshi" width="270"> <img src="screenshot-2.png" alt="White Yoshi" title="White Yoshi" width="270"> <img src="screenshot-3.png" alt="Dark Blue Yoshi" title="Dark Blue Yoshi" width="270"></p>

<h2 align="center" id="downloads">Downloads</h2>

<div align="center">
<table>
<tr><th align="center" width="120">Platform</th><th align="center" width="110">Region</th><th align="center" width="90">File</th></tr>
<tr><td align="center"><picture><img src="../../assets/platforms/snes.png" alt="Super Nintendo" title="Super Nintendo" width="32"></picture></td><td align="center"><picture><img src="../../assets/icons/globe.png" alt="WLD" width="32"></picture></td><td align="center"><a href="yoshis-island-redux-mod.zip?raw=true"><img src="../../assets/icons/floppy.png" alt="Link" width="32"></a></td></tr>
</table>
</div>
