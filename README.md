# README

Šablona pro závěrečné práce (BP/VÚ/DP) na KDAIZ FJFI ČVUT, k volnému použití.
Příklad výstupu viz [main.pdf](main.pdf)

Šablonu překládejte **LuaLaTeXem**, např. ``latexmk -lualatex main``
(nebo ručně ``lualatex main``, ``biber main`` a dvakrát ``lualatex main``).
XeLaTeX ani pdfLaTeX nepoužívejte: balíček ``luavlna``, který vkládá nezlomitelné mezery
za jednopísmenné předložky a spojky, funguje jen v LuaLaTeXu, a totéž platí
pro tagování PDF kvůli přístupnosti (PDF/UA).

Na Overleafu nastavte v ``Menu → Settings → Compiler`` hodnotu ``LuaLaTeX``.
Je též k dispozici [v projektu na Overleaf](https://www.overleaf.com/read/znrvrtjfkhbg#30e8b1), stačí si z projektu udělat přes ``File/Make a copy`` kopii.

Údaje o práci (název, autor, studijní program, specializace, rok, vedoucí…) se vyplňují
v ``main.tex``. Pro práci psanou anglicky přepněte ``\anglickytrue`` (viz komentáře v ``main.tex``).
Soubory ``zadani.pdf`` a ``prohlaseni.pdf`` nahraďte dokumenty staženými z KOS.

Upravená/doplněná šablona pro závěrečné práce v systému LaTeX, 
odvozená z původní vzoru na dřívějších stránkách KDAIZ.
