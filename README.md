<div align="center">

<pre>
 ___      _ _ ___  ___ _____                 _
/ __|_  _| (_) _ \/ __|_   _|_ __ _____ __ _| |_____ _ _
\__ \ || | | |  _/ (__  | | \ V  V / -_) _` | / / -_) '_|
|___/\_,_|_|_|_|  \___| |_|  \_/\_/\___\__,_|_\_\___|_|
</pre>

# SuliPCTweaker

**Diáktól diákoknak. Mert az egérsebességhez ne kelljen megidézni a rendszergazdát.**

![Windows 10 és 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4)
![Python 3.10 vagy újabb](https://img.shields.io/badge/Python-3.10%2B-3776AB)

[Letöltés](./SuliPCTweaker.cmd) · [Indítás](#indítás) · [Funkciók](#funkciók) · [Billentyűk](#billentyűk)

</div>

## Mi ez?

A sulis gépen az egér úgy vánszorog, mintha hetedik órája lenne, a Gépházhoz meg alig férsz hozzá? Erre készült a **SuliPCTweaker**.

A program egy billentyűzetes menübe gyűjti a diákfiókból is módosítható Windows-beállításokat. Így akkor is beállíthatod például az egér sebességét vagy a sötét témát, ha a Gépházhoz korlátozott a hozzáférésed. A menü a saját fiókod jogosultságaival fut, az iskolai házirend keretein belül.

## Indítás

1. Kell egy **Windows 10 vagy 11** gép és **Python 3.10 vagy újabb**. Ha még nincs Python a gépen, itt találod. [Python letöltése](https://www.python.org/downloads/windows/)
2. Nyisd meg a [SuliPCTweaker.cmd](./SuliPCTweaker.cmd) fájlt a GitHubon, és kattints a **Download raw file** gombra.
3. Kattints duplán a letöltött `SuliPCTweaker.cmd` fájlra.

Egy `.cmd` fájl, dupla kattintás, kész. Külön telepítő, rendszergazdai jog és pip-csomag nem kell. Sulis gépen a futtatáshoz elérhető Pythonra és a futtatást engedő iskolai házirendre van szükség. Egyes funkciók a géptől és a Windows-verziótól is függenek.

Ha már csöngetnek, az indítóanimációt átugorhatod. Nyiss Parancssort a letöltött fájl mappájában, és futtasd ezt.

```bat
SuliPCTweaker.cmd --no-intro
```

## Funkciók

| Fül | Mire jó? |
| --- | --- |
| **Display** | Felbontás, képfrissítés, képernyőforgatás, szoftveres fényerő és éjszakai árnyalat. Megnézheted, mit tud a monitor, mielőtt 144 Hz-et kérsz tőle. |
| **Appearance** | Világos és sötét téma, kiemelőszínek, átlátszóság és háttérkép. A géptermi neon mellé legalább a Windows lehet sötét. |
| **Taskbar** | Tálca, kereső, Intéző és vizuális effektek. A fájlkiterjesztéseket is megjelenítheted, ha már volt dolgod `beadando.docx.docx`-szal. |
| **Input** | Egérsebesség, egérgyorsítás, görgetés, kurzor, billentyűismétlés és Játék mód. |
| **Presets** | Gaming, Clean Dark, Night Study és Defaults profil, plusz hangerő, energiaséma, vágólaptörlés és mentés. |

## Billentyűk

| Gomb | Művelet |
| --- | --- |
| `A`–`E` | Váltás a fülek között |
| `↑` / `↓`, majd `Enter` | Művelet kiválasztása és futtatása |
| `1`–`9` | A fül egyik műveletének közvetlen indítása |
| `L` | Napló megnyitása |
| `F` | Aktuális beállítások frissítése |
| `O` | Váltás a Windows 10 és 11 profil között |
| `R` | A Windows Intéző újraindítása |
| `X` | Vészhelyzeti visszaállítás |
| `Q` | Kilépés |

## Ha a monitor megsértődik

Ha kijelzőmód-váltás után megjelenik a megerősítés, **10 másodperced van** `Y`-nal megtartani az új módot. `N`, `Esc` vagy a visszaszámlálás vége visszahozza az előzőt.

A **Presets → Save backup snapshot** elmenti a kijelzőmódot, néhány egér- és billentyűzetbeállítást, valamint a vizuális effekteket. A **Restore saved backup** visszaállítja ezeket. Ha gyorsan kell a mentőöv, nyomj `X`-et.

<div align="center">

**Made By Kodi ❤️**

</div>
