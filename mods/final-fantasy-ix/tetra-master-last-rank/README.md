<h2 align="center"><picture><img src="../../../assets/flags/usa.png" alt="USA" width="32"></picture> | <a href="LISEZMOI.md"><img src="../../../assets/flags/fra.png" alt="FRA" width="32"></a><br><br><a href="../../../README.md"><img src="../../../assets/headers/en.png" alt="Aladore"></a></h2>

<p align="center"><a href="../../../saves/README.md">Saves</a> | <a href="../../README.md">Mods</a> | <a href="../../../misc/README.md">Misc</a></p>

<h1 align="center">Final Fantasy IX<br>The Collector<br><br><a href="../README.md"><picture><img src="../../../assets/covers/final-fantasy-ix.png" alt="Cover" width="300"></picture></a><br></h1>

<h2 align="center" id="info">Info</h2>

Fixes the highest **Tetra Master** rank: **The Collector**.

At 1,700 points, the best score possible, the card menu should show this rank. Because of a bug in the original game, it shows another text instead: the question asking if you want to discard a card.

<p align="center"><img src="screenshot-1-usa.png" alt="The Collector" width="600"></p>

The 32 ranks are numbered from 0 to 31. The game starts from rank 32, which does not exist, then replaces it with the right one if you are below one of the score limits. At 1,700 points you are below none of them, so it stays at 32 and shows the text stored just after the ranks: the discard question.

The patch makes the game start from rank 31, the last one. Only 1 byte changes on each disc, and no text is modified.

<h2 align="center" id="installation">Installation</h2>

1. Start from your own disc images in `.bin` format.
2. Apply each patch to its disc with a PPF patcher: `CD1` on disc 1, `CD2` on disc 2, and so on. Each disc has its own copy of the data, so patch all four.
3. Use the folder of your discs, `v1.0` or `v1.1`. If your patcher says that the disc is wrong, try the other one.

The patches check that the disc is the right one, and can be undone if your patcher supports it.

<h2 align="center" id="credits">Credits</h2>

**[Tirlititi](https://forums.qhimm.com/index.php?topic=14315.msg214543#msg214543)** found where the problem comes from, and made the first fix.

<h2 align="center" id="downloads">Downloads</h2>

<div align="center">
<table>
<tr><th align="center" width="120">Platform</th><th align="center" width="110">Region</th><th align="center" width="90">File</th></tr>
<tr><td align="center"><picture><img src="../../../assets/platforms/ps1.png" alt="PlayStation" title="PlayStation" width="32"></picture></td><td align="center"><a href="LISEZMOI.md#telechargements"><img src="../../../assets/flags/usa.png" alt="USA" width="32"></a></td><td align="center"><a href="final-fantasy-ix-The-Collector-fix-usa.zip?raw=true"><img src="../../../assets/icons/floppy.png" alt="Link" width="32"></a></td></tr>
</table>
</div>
