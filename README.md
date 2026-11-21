<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=210&color=0:0d1117,100:F28C28&text=Calculator%20Programming&fontColor=ffffff&fontSize=46&fontAlignY=36&desc=RPN%20keystroke%20programs%20%C2%B7%20C%20applications%20%C2%B7%20TI-BASIC&descAlignY=56&descSize=17&animation=fadeIn" alt="Calculator Programming" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/jacober-calc">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=F28C28&center=true&vCenter=true&width=640&lines=RPN+programs+for+the+SwissMicros+DM32;An+HP-style+RPN+calculator+for+the+TI-84+Plus+CE;Turning+calculations+into+handheld+tools;Documented+methods%2C+inputs%2C+and+results" alt="Typing summary" />
  </a>
</p>

<p align="center">
  <a href="https://jacober-calc.github.io/"><img src="https://img.shields.io/badge/Website-jacober--calc.github.io-F28C28?style=flat-square&logo=githubpages&logoColor=white" alt="Website" /></a>
  <a href="https://github.com/jacober-calc?tab=followers"><img src="https://img.shields.io/github/followers/jacober-calc?style=flat-square&logo=github&label=Followers&color=4A90D9" alt="Followers" /></a>
  <img src="https://komarev.com/ghpvc/?username=jacober-calc&style=flat-square&color=F28C28&label=Profile+views" alt="Profile views" />
</p>

---

## About

I write programs for handheld calculators, with full documentation. Most of my work is RPN keystroke programs for the **SwissMicros DM32**, a C application for the **TI-84 Plus CE**, and a set of TI-BASIC tools. Each project starts with a real calculation and ends with a program you can run on a calculator, plus a README that explains the method, inputs, and results.

- 🧮 **Focus:** RPN keystroke programming, embedded C on the eZ80, and numerical methods sized to fit a calculator's memory
- 🔭 **Currently building:** [rpnCE](https://github.com/jacober-calc/rpnCE) 0.8.x and the design for [sheets47](https://github.com/jacober-calc/sheets47), a graphical spreadsheet for SwissMicros DMCP5 calculators
- 🧭 **Interests:** transit operations, marine and celestial navigation, orbital mechanics, probability, and chaos
- 📝 **Writing:** development notes and DM32 articles at [jacober-calc.github.io](https://jacober-calc.github.io/)

### Tools and platforms

<p>
  <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" alt="C" />
  <img src="https://img.shields.io/badge/TI--BASIC-CC0000?style=for-the-badge&logo=texasinstruments&logoColor=white" alt="TI-BASIC" />
  <img src="https://img.shields.io/badge/eZ80%20%2F%20Z80%20Assembly-5C5C5C?style=for-the-badge" alt="eZ80 / Z80 Assembly" />
  <img src="https://img.shields.io/badge/RPN%20Keystroke-F28C28?style=for-the-badge" alt="RPN keystroke programming" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white" alt="Markdown" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
</p>
<p>
  <img src="https://img.shields.io/badge/SwissMicros-DM32-1F1F1F?style=flat-square" alt="SwissMicros DM32" />
  <img src="https://img.shields.io/badge/SwissMicros-DMCP5-1F1F1F?style=flat-square" alt="SwissMicros DMCP5" />
  <img src="https://img.shields.io/badge/Texas%20Instruments-TI--84%20Plus%20CE-CC0000?style=flat-square" alt="TI-84 Plus CE" />
  <img src="https://img.shields.io/badge/Compatible-HP--32SII-4A90D9?style=flat-square" alt="HP-32SII compatible listings" />
</p>

### By the numbers

<p>
  <img src="https://img.shields.io/badge/DM32%20statefiles-14-F28C28?style=flat-square" alt="14 DM32 statefiles" />
  <img src="https://img.shields.io/badge/TI--BASIC%20programs-13-CC0000?style=flat-square" alt="13 TI-BASIC programs" />
  <img src="https://img.shields.io/github/v/release/jacober-calc/rpnCE?style=flat-square&label=rpnCE&color=00599C" alt="rpnCE latest release" />
  <img src="https://img.shields.io/badge/rpnCE%20unit%20conversions-169-4A90D9?style=flat-square" alt="169 unit conversions in rpnCE" />
  <img src="https://img.shields.io/badge/License-MIT-2EA043?style=flat-square" alt="MIT licensed projects" />
</p>

---

## Featured: rpnCE

<table>
<tr>
<td width="55%" valign="top">

[**rpnCE**](https://github.com/jacober-calc/rpnCE) is an HP-style RPN calculator for the TI-84 Plus CE, written in C. It has a dot-matrix LCD-style display and a full menu tree along the bottom of the screen.

- **HP RPN stack:** X, Y, Z, T with standard stack lift and LASTX, extendable to 12 levels
- **Registers:** A–Z, indirect (i), and up to 100 numbered registers with STO/RCL arithmetic
- **Complex numbers (new in 0.8.0):** rectangular and polar entry, mixed real/complex arithmetic
- **Functions:** scientific, statistics and curve fitting, TVM, 169 unit conversions, BASE (up to 44-bit words), and DATE/time zones
- **Persistent:** the stack, registers, statistics, and settings are restored at every launch
- **Themes:** LCD, LCD+, GRAY, INVERTED, AYU DARK, MONOKAI, PASTEL, COMMODORE, and TIOS

[User guide](https://github.com/jacober-calc/rpnCE/blob/main/docs/USER_GUIDE.md) · [Key reference](https://github.com/jacober-calc/rpnCE/blob/main/docs/KEYS.md) · [Install](https://github.com/jacober-calc/rpnCE#installing) · [Releases](https://github.com/jacober-calc/rpnCE/releases)

<img src="https://img.shields.io/github/v/release/jacober-calc/rpnCE?style=flat-square&color=F28C28" alt="Release" />
<img src="https://img.shields.io/github/last-commit/jacober-calc/rpnCE?style=flat-square&color=4A90D9" alt="Last commit" />
<img src="https://img.shields.io/github/languages/top/jacober-calc/rpnCE?style=flat-square&color=00599C" alt="Top language" />

</td>
<td width="45%" valign="top" align="center">

<img src="https://raw.githubusercontent.com/jacober-calc/rpnCE/main/assets/rpnCE-promo1.gif" alt="rpnCE 0.8.0 showing complex arithmetic, register recall, and polar display" width="100%" />

</td>
</tr>
</table>

> [!IMPORTANT]
> 0.8.0 changes the saved-data format. Saved stacks, registers, and statistics from 0.7.0 and earlier can't be imported, so write down any values you need before upgrading.

---

## SwissMicros DM32

Each project ships as a `.d32` statefile of RPN keystroke programs, using equations, SOLVE, Global registers, or calls between States where needed. Every README documents the program labels, register use, operating steps, and worked examples.

```mermaid
%%{init: {'theme':'base','themeVariables':{'pie1':'#F28C28','pie2':'#4A90D9','pie3':'#2EA043','pie4':'#CC0000','pie5':'#8B949E','pieTitleTextColor':'#8B949E','pieLegendTextColor':'#8B949E','pieSectionTextColor':'#FFFFFF','pieStrokeColor':'#0D1117','pieOuterStrokeColor':'#8B949E'}}}%%
pie showData title DM32 statefiles by subject
  "Finance, dates & conversions" : 4
  "Navigation & space" : 3
  "Mathematics & probability" : 3
  "Transit & planning" : 3
  "Chess" : 1
```

### 💱 Finance, dates, and conversions

| Project | What it does |
| --- | --- |
| [finance32](https://github.com/jacober-calc/finance32) | Time value of money: solve for the number of payments, interest rate, present value, payment, or future value. Also annuity future values and percent of total. |
| [datetime32](https://github.com/jacober-calc/datetime32) | HP-12C-style date functions, extended: date arithmetic, days between dates, day of the week, and elapsed time. |
| [conversion32](https://github.com/jacober-calc/conversion32) | One-key imperial, nautical, and astronomical length conversions, plus currency conversion from a stored exchange rate. |
| [sportsbook32](https://github.com/jacober-calc/sportsbook32) | American and decimal odds, wager profit, and the fair probability of each side once the bookmaker's margin is removed. |

### 🧭 Navigation and space

| Project | What it does |
| --- | --- |
| [navigation32](https://github.com/jacober-calc/navigation32) | Sunrise, sunset, and solar position; closest point of approach from a radar observation; great-circle distance and initial course. |
| [geodetics32](https://github.com/jacober-calc/geodetics32) | WGS 84 calculations: Earth's radius, circumference of a parallel, rotational speed at any latitude, and distance to the horizon. |
| [orbitcalc32](https://github.com/jacober-calc/orbitcalc32) | Circular orbits: from any one known value (height, velocity, circumference, period, or revolutions per sidereal day), solve the rest. Includes stored constants for the Sun, the planets, and the Moon. |

### 📈 Mathematics and probability

| Project | What it does |
| --- | --- |
| [gaussian32](https://github.com/jacober-calc/gaussian32) | Normal-distribution probabilities, error functions, and related conversions, adapted from the HP-15C Advanced Functions Handbook. |
| [logistic32](https://github.com/jacober-calc/logistic32) | Logistic-map iteration and Lyapunov exponents, for telling stable cycles apart from chaos. |
| [collatz32](https://github.com/jacober-calc/collatz32) | Collatz (3n + 1) sequences: step counts and peak values, with options to show or pause on each term. |

### 🚌 Transit and planning

| Project | What it does |
| --- | --- |
| [safedrive32](https://github.com/jacober-calc/safedrive32) | Braking and stopping-distance models, rear-overhang kickout, route fleet requirements, and passenger-load weight. |
| [layover32](https://github.com/jacober-calc/layover32) | Layover scoring by length and position in the shift, plus a Monte Carlo simulation using recorded lateness data to estimate the break an operator actually gets. |
| [clearance32](https://github.com/jacober-calc/clearance32) | An educational mine-clearance probability model: passes needed for a target confidence, expected encounters, and residual risk. |

### ♟️ Chess

| Project | What it does |
| --- | --- |
| [freechess32](https://github.com/jacober-calc/freechess32) | Chess960 (Freestyle Chess) starting positions: random, chosen by Scharnagl number (0–959), or from a sequence seeded by both players. |

### Loading a DM32 project

1. Open the project's repository and read its installation and operating instructions.
2. Download the `.d32` file and copy it to the calculator's `/STATE` folder over USB.
3. Load the State on the calculator, then complete the project's setup steps before running its programs.

Some projects need initialization, particular settings, or other statefiles. **navigation32** depends on two other statefiles, which must keep their original filenames:

```mermaid
flowchart LR
  DT["datetime32<br/>DATETIME"] --> NAV["navigation32<br/>NAVIGATION"]
  CV["conversion32<br/>CONVERSION"] --> NAV
  style NAV fill:#F28C28,stroke:#F28C28,color:#ffffff
  style DT fill:#4A90D9,stroke:#4A90D9,color:#ffffff
  style CV fill:#4A90D9,stroke:#4A90D9,color:#ffffff
```

Load NAVIGATION from the Available States list and accept the dependency prompt, as described in its README.

> [!TIP]
> Many program listings can also be keyed in by hand on an HP-32SII. Each project documents its compatibility and memory requirements. The `.d32` files themselves are for the DM32 only.

---

## Texas Instruments TI-84 Plus CE

### basicCE

[basicCE](https://github.com/jacober-calc/basicCE) is an archive of 13 of my TI-BASIC programs. It keeps the original calculator files alongside documentation, screenshots, and a usage guide for each program.

<details>
<summary><b>Show all 13 programs</b></summary>
<br />

| Program | What it does |
| --- | --- |
| [GDist CE](https://github.com/jacober-calc/basicCE/tree/main/programs/gdist) | Deceleration, stopping time, and g-force from speed and stopping distance. |
| [GForce CE](https://github.com/jacober-calc/basicCE/tree/main/programs/gforce) | Deceleration, stopping distance, and stopping time from speed and g-force. |
| [GTime CE](https://github.com/jacober-calc/basicCE/tree/main/programs/gtime) | Deceleration, stopping distance, and g-force from speed and stopping time. |
| [Stopping Distance CE](https://github.com/jacober-calc/basicCE/tree/main/programs/stopping-distance) | Reaction, braking, and total stopping distances from speed and road conditions. |
| [BusPlan CE](https://github.com/jacober-calc/basicCE/tree/main/programs/busplan) | Route fleet requirements from round-trip time, layover percentage, and headway. |
| [Overhang CE](https://github.com/jacober-calc/basicCE/tree/main/programs/overhang) | Net lateral rear-overhang kickout during a turn. |
| [CPA CE](https://github.com/jacober-calc/basicCE/tree/main/programs/cpa) | Closest point of approach between vessels on constant courses at constant speeds. |
| [Hull Speed CE](https://github.com/jacober-calc/basicCE/tree/main/programs/hull-speed) | Theoretical hull speed from vessel length in feet or metres. |
| [Delta-V CE](https://github.com/jacober-calc/basicCE/tree/main/programs/delta-v) | The ideal rocket equation from initial mass, final mass, and exhaust velocity. |
| [Orbit CE](https://github.com/jacober-calc/basicCE/tree/main/programs/orbit) | Circular orbits around preset or custom celestial bodies. |
| [HAMRadio CE](https://github.com/jacober-calc/basicCE/tree/main/programs/hamradio) | Frequency, wavelength, photon energy, and radio-band classification. |
| [Hours CE](https://github.com/jacober-calc/basicCE/tree/main/programs/hours) | Hours worked and pay from start and end times. |
| [SornaOS CE](https://github.com/jacober-calc/basicCE/tree/main/programs/sornaos) | A fictional field-terminal simulation with menus, messages, and dinosaur data. |

</details>

Check each program's guide for units, calculator settings, and assumptions. Transfer the `.8xp` file with TI Connect CE, then run it from the calculator's PRGM menu. The archive's README records the preservation work and testing status.

### rpn84pce

[rpn84pce](https://github.com/jacober-calc/rpn84pce) is an independently maintained TI-84 Plus CE port of [bxparks/rpn83p](https://github.com/bxparks/rpn83p), an HP-42S-inspired RPN app written in Z80 assembly. The original application and design are the work of bxparks. See the port's repository for documentation and compatibility details.

---

## In development

| Project | Status | Summary |
| --- | --- | --- |
| [sheets47](https://github.com/jacober-calc/sheets47) | ![Design phase](https://img.shields.io/badge/status-design%20%26%20feasibility-F28C28?style=flat-square) | A graphical spreadsheet for SwissMicros **DMCP5** calculators (DM32 and DM42n hardware, including C47/R47 setups), with a visible cell grid, range selection, formula editing, and softkeys. Engine selection and architecture research are on the `dev` branch. |
| [jacober-calc.github.io](https://github.com/jacober-calc/jacober-calc.github.io) | ![Live](https://img.shields.io/badge/status-live-2EA043?style=flat-square) | A personal calculator website built with Zensical, for DM32 and DMCP5 articles and development notes. |

---

## GitHub activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=jacober-calc&show_icons=true&include_all_commits=true&hide_border=true&custom_title=GitHub%20Stats&bg_color=0d1117&title_color=F28C28&icon_color=F28C28&text_color=c9d1d9&ring_color=F28C28" />
    <img height="170" src="https://github-readme-stats.vercel.app/api?username=jacober-calc&show_icons=true&include_all_commits=true&hide_border=true&custom_title=GitHub%20Stats&bg_color=ffffff&title_color=D9730D&icon_color=D9730D&text_color=24292f&ring_color=D9730D" alt="GitHub stats" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=jacober-calc&layout=compact&hide_border=true&hide=rich%20text%20format,html,css,makefile,shell&custom_title=Languages&bg_color=0d1117&title_color=F28C28&text_color=c9d1d9" />
    <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=jacober-calc&layout=compact&hide_border=true&hide=rich%20text%20format,html,css,makefile,shell&custom_title=Languages&bg_color=ffffff&title_color=D9730D&text_color=24292f" alt="Top languages" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=jacober-calc&hide_border=true&background=0D1117&ring=F28C28&fire=F28C28&currStreakLabel=F28C28&currStreakNum=C9D1D9&sideNums=C9D1D9&sideLabels=8B949E&dates=8B949E&stroke=30363D" />
    <img src="https://streak-stats.demolab.com?user=jacober-calc&hide_border=true&background=FFFFFF&ring=D9730D&fire=D9730D&currStreakLabel=D9730D&currStreakNum=24292F&sideNums=24292F&sideLabels=57606A&dates=57606A&stroke=D0D7DE" alt="Contribution streak" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=jacober-calc&custom_title=Contribution%20activity&bg_color=0d1117&color=c9d1d9&title_color=F28C28&line=F28C28&point=4A90D9&area=true&area_color=F28C28&hide_border=true" />
    <img src="https://github-readme-activity-graph.vercel.app/graph?username=jacober-calc&custom_title=Contribution%20activity&bg_color=ffffff&color=24292f&title_color=D9730D&line=D9730D&point=4A90D9&area=true&area_color=D9730D&hide_border=true" alt="Contribution activity graph" width="100%" />
  </picture>
</p>

---

## Questions and feedback

Open an issue in the relevant project's repository for bugs, unclear instructions, or suggestions.

- **Calculation problems:** include the inputs, units, expected result, actual result, and calculator model.
- **Installation or execution problems:** also include the program version and the calculator's OS or firmware version.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=110&section=footer&color=0:F28C28,100:0d1117" alt="" width="100%" />
</p>
