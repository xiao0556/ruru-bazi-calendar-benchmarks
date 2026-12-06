# RURU BaZi Calendar & True Solar Time Benchmarks

Open reference dataset of **10 reproducible astronomical & calendar boundary test cases** for **Chinese Four Pillars of Destiny (BaZi / 八字)** calculators.

Most discrepancies between online BaZi calculators have nothing to do with interpretation—they come from **4 concrete calendar-engineering switches**:
1. **True Solar Time (`真太阳时`)**: Adjusting standard civil clock time by birthplace longitude (`(longitude - standardMeridian) × 4 min/deg`) plus the **Equation of Time (`均时差`)**.
2. **Exact Astronomical Solar Terms (`节气交节`)**: Flipping the **Year Pillar** strictly at *Li Chun* (`立春`, 315° solar longitude—usually Feb 3–5, **never** Jan 1 or Lunar New Year) and the **Month Pillar** at the exact minute of the 12 *Jie* solar terms (`立春、惊蛰、清明、立夏、芒种、小暑、立秋、白露、寒露、立冬、大雪、小寒`).
3. **Historical Daylight Saving Time (`历史夏令时`)**: Accounting for historical DST windows—such as mainland China’s 1986–1991 summer DST or US/EU overseas DST—before applying longitude offsets.
4. **Midnight / Late Rat Hour (`早子时 / 晚子时`, 23:00–00:59)**: Documenting transparently whether the Day Pillar transitions at `00:00` (Late Rat keeps current day stem + next day's Rat Hour stem) or `23:00`, rather than switching silently.

---

## Why This Benchmark Exists

When users test the same birth date across five different BaZi sites and get three different Day Masters or Hour Pillars, trust breaks immediately. This lightweight public benchmark collects the **10 edge cases that break naive calculators most often**, so developers, researchers, and curious learners can verify calendar rules openly.

- **Free BaZi Calculator (No Sign-Up, True Solar Time Built In)**: [https://imruru.com/en/](https://imruru.com/en/)
- **Free BaZi Chart Online (Four Pillars, Day Master & Hidden Stems)**: [https://imruru.com/en/bazi-chart](https://imruru.com/en/bazi-chart)
- **Full Calendar Methodology & Transparency Notes**: [https://imruru.com/en/methodology](https://imruru.com/en/methodology)
- **True Solar Time Deep Dive**: [https://imruru.com/en/learn/true-solar-time](https://imruru.com/en/learn/true-solar-time)
- **Historical DST & Overseas Births**: [https://imruru.com/en/learn/daylight-saving-and-overseas-birth](https://imruru.com/en/learn/daylight-saving-and-overseas-birth)
- **2027 Li Chun vs. Lunar New Year Boundary Guide**: [https://imruru.com/en/learn/2027-lichun-vs-lunar-new-year](https://imruru.com/en/learn/2027-lichun-vs-lunar-new-year)

---

## Summary of the 10 Boundary Cases

See [`benchmarks.json`](./benchmarks.json) for full machine-readable inputs, astronomical rationale, and expected checks.

| ID | Boundary Category | Scenario | Key Pitfall Caught | Reference Guide |
| :--- | :--- | :--- | :--- | :--- |
| `CASE-01` | Solar Term Cutoff | Before vs. after **2027 Li Chun** (`2027-02-04 05:46 UTC+8`) | Naive calculators flip Year Pillar on Jan 1 or Lunar New Year instead of 315° solar longitude | [2027 Li Chun vs. Lunar New Year](https://imruru.com/en/learn/2027-lichun-vs-lunar-new-year) |
| `CASE-02` | Li Chun vs. Lunar New Year Window | **2027-02-05** (after Li Chun, before Feb 6 Lunar New Year) | Year Pillar is already `Ding Wei (丁未)` even though Lunar New Year starts Feb 6 | [2027 Ding Wei Fire Goat BaZi](https://imruru.com/en/learn/2027-ding-wei-fire-goat-bazi) |
| `CASE-03` | Extreme Longitude Offset | **Urumqi (`87.6°E`, UTC+8)** born at `23:30` civil clock | Mean solar offset alone is `-129.6 min` (~`21:20` solar time), preventing false midnight Day Pillar rollover | [True Solar Time](https://imruru.com/en/learn/true-solar-time) |
| `CASE-04` | Historical China DST (1986–1991) | **Beijing, 1988-07-15 11:20** wall clock during China DST | Must subtract 1 hour DST (`10:20` UTC+8) before solar correction—shifts `Wu (午)` Hour back to `Si (巳)` Hour | [DST & Overseas Birth](https://imruru.com/en/learn/daylight-saving-and-overseas-birth) |
| `CASE-05` | Overseas Birth DST | **New York (`74.0°W`, EDT UTC-4)** summer birth | Applying standard EST (`UTC-5`) blindly shifts solar time by a full hour | [DST & Overseas Birth](https://imruru.com/en/learn/daylight-saving-and-overseas-birth) |
| `CASE-06` | Late Rat Hour (`23:00–23:59`) | Local solar time **`23:30`** | Calculators must declare Early vs. Late Rat rule explicitly; silent switching flips Day Masters | [Why BaZi Charts Differ](https://imruru.com/en/learn/why-bazi-charts-differ) |
| `CASE-07` | Unknown Birth Time | Birth date known, birth hour unknown | Accurate engines calculate Year, Month & Day Pillars and leave Hour Pillar blank—never fabricate a default hour | [Unknown Birth Time](https://imruru.com/en/learn/unknown-birth-time) |
| `CASE-08` | 60 Jiazi Polarity & 12 Life Stages | **Yin Stem reverse order (`阳顺阴逆`)** on `Ding Wei`, `Yi Hai`, `Ding Hai` | `Yi Hai` sits on `Death (死)` (quiet inward stillness—never literal doom); `Ding Wei` sits on `Crown (冠带)` | [60 Day Pillars Guide](https://imruru.com/en/learn/day-pillars) |
| `CASE-09` | 2027 Branch Interaction Myths | `Wei–Wei` vs. `Chou–Xu–Wei` in 2027 (`Ding Wei`) | `Wei–Wei` is **Fu Yin (`伏吟`, mirror/repetition)**, NOT a Self-Penalty; Three Earth Penalties requires **all three** (`Chou + Xu + Wei`) | [2027 Clashes & Harms](https://imruru.com/en/learn/2027-fire-goat-clashes-harms) |
| `CASE-10` | Lunar New Year Astronomical Rule | Definition of Chinese Lunar New Year | Always the **second new moon after the Winter Solstice** (or the **third** when an intercalary leap lunar month intervenes)—never "first new moon" | [2027 Li Chun vs. Lunar New Year](https://imruru.com/en/learn/2027-lichun-vs-lunar-new-year) |

---

## Contributing & Verification

Spotted another subtle historical timezone, leap-month, or astronomical solar-longitude edge case? Feel free to open an issue or pull request with reproducible inputs and astronomical citations.

- **English Portal**: [https://imruru.com/en/](https://imruru.com/en/)
- **Chinese Portal (中文排盘与读懂自己)**: [https://imruru.com/zh/](https://imruru.com/zh/)

## License

MIT License — free to reference, fork, and verify.
