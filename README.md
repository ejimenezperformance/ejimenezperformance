<div align="center">

# Emerson Jimenez

**Baseball player development analytics · Strength & Conditioning (15+ years) · SABR member**

I turn tracking, motion-capture and force-plate data into decisions a club can act on:<br>
what to expect, what to trust, and what to train.

[Website](https://ejimenezperformance.github.io) · [Portfolio](https://ejimenezperformance.github.io/portfolio/) · [LinkedIn](https://linkedin.com/in/emerson-jiménez-94637392) · [Instagram](https://instagram.com/emersonperformance) · emersonjp1975@hotmail.com

</div>

---

**Background:** Pittsburgh Pirates DR Academy, Acereros de Monclova (LMB), Cardenales de Lara (LVBP). 2026 MLB Pipeline Player Development & Analytics Cohort.

**Live app:** [EP Player Development Hub](https://ep-player-development.streamlit.app): diagnosis, next-start expectation and a 12-week offseason plan for any MLB hitter or pitcher.

## Featured work

| Project | Question | Result |
|:--|:--|:--|
| [**ep-projections**](https://github.com/ejimenezperformance/ep-projections) | Does Statcast improve a Marcel projection, and whom to trust when they disagree? | Out of sample (2021–2026), next-season error fell **5.7%** (hitters) and **7.2%** (pitchers); in the biggest disagreements Statcast was right **~2 of 3** times. Pre-registered, 2027 projections. |
| [**ep-bullpen-leverage**](https://github.com/ejimenezperformance/ep-bullpen-leverage) | Do managers use their best relievers in the biggest moments? | Clubs capture only **~25%** of the value of matching reliever quality to leverage (9,718 games, 2023–2026); best arms face 42% of batters in a 3-run 9th but 23% in tight 6th–8th spots. Pre-registered. |
| [**ep-pitcher-workload**](https://github.com/ejimenezperformance/ep-pitcher-workload) | When should a starter face the lineup a 3rd time, and what does reliever workload cost? | Only the **best third** of starters matches a typical reliever the 3rd time through, yet clubs let the worst third go a 3rd time almost as often (**89% vs 92%**; 2.86M pitches). Reliever back-to-back cost depends on **yesterday's pitch count**. Pre-registered. |
| [**ep-player-development-hub**](https://github.com/ejimenezperformance/ep-player-development-hub) | What should a club expect from a starter's next start? | Reacting to the last start is **worse than assuming league average** (tested on 3,680 2026 starts). Streamlit app. |
| [**ep-starter-hook-timing**](https://github.com/ejimenezperformance/ep-starter-hook-timing) | Which in-game fatigue signals are a starter's own? | Velocity fade repeats year to year (**r = 0.79**) and cuts prediction error **39%**; third-time-through splits do not repeat. |
| [**ep-pitcher-extension**](https://github.com/ejimenezperformance/ep-pitcher-extension) | Is fastball extension worth training? | **+0.3 ft came with +0.79 CSW points**, about the same as +1.4 mph, velocity held constant. |
| [**ep-mocap-pipeline**](https://github.com/ejimenezperformance/ep-mocap-pipeline) | Can raw C3D from different vendors become one trusted store? | **1,002 throws** from OptiTrack and Vicon: QA, filtering, events (ball release within **5 ms** of Vicon), Parquet/DuckDB/BigQuery, Airflow, CI. |
| [**ep-force-plate-reliability**](https://github.com/ejimenezperformance/ep-force-plate-reliability) | Which jump metrics can detect a real change in one athlete? | Output (velocity, force, power) is reliable from **3 jumps**; strategy metrics (braking RFD, phase timing) are not, even with 20. |
| [**ep-intl-signing-audit**](https://github.com/ejimenezperformance/ep-intl-signing-audit) | Is public international-signing data good enough to build on? | Yes, with three gaps. Team is **100%** reliable; bonus rounding moves tracked spend by at most **0.4%** of a pool. dbt tests + EN/ES explorer. |

## More work

**Front office & strategy**
- [ep-abs-challenge-strategy](https://github.com/ejimenezperformance/ep-abs-challenge-strategy): ABS challenges in 2026. Teams captured 3.6 of 11.2 available wins; the value is in the eyes, not the timing. d3.js calculator.
- [ep-new-pitch-effect](https://github.com/ejimenezperformance/ep-new-pitch-effect): the offseason "new pitch" bounce-back is mostly regression to the mean.
- [ep-stuff-plus](https://github.com/ejimenezperformance/ep-stuff-plus): XGBoost Stuff+ with a seam-shifted-wake proxy, tested against next-season results.
- [ep-prospect-board](https://github.com/ejimenezperformance/ep-prospect-board): combining several scout reports with measurables to rank international prospects and spend a bonus pool.
- [ep-aaa-to-mlb](https://github.com/ejimenezperformance/ep-aaa-to-mlb) · [ep-team-diagnosis](https://github.com/ejimenezperformance/ep-team-diagnosis) · [ep-aging-curve-explorer](https://github.com/ejimenezperformance/ep-aging-curve-explorer) (R/Shiny)

**Player development & training**
- [ep-pd-early-alarms](https://github.com/ejimenezperformance/ep-pd-early-alarms): which early-season skill alarms PD can trust. A 1-mph fastball drop by June stays down 78% of the time; a half-season xwOBA drop barely beats no alarm. Pre-registered.
- [ep-hitter-adaptability](https://github.com/ejimenezperformance/ep-hitter-adaptability): research note. Is adapting to pitch-to-pitch velocity changes a repeatable hitting skill? With Statcast, no (year-to-year r ≈ 0 vs 0.75 for whiff%), so the planned index was never built. Pre-set go/no-go.
- [ep-offseason-dev-plan](https://github.com/ejimenezperformance/ep-offseason-dev-plan) · [ep-pitcher-velo-plan](https://github.com/ejimenezperformance/ep-pitcher-velo-plan) · [ep-defender-athleticism-plan](https://github.com/ejimenezperformance/ep-defender-athleticism-plan): from a Statcast decline to a 12-week offseason plan, against a natural-recovery baseline.
- [ep-weekly-monitoring](https://github.com/ejimenezperformance/ep-weekly-monitoring) · [ep-hitter-time-budget](https://github.com/ejimenezperformance/ep-hitter-time-budget) · [ep-contact-point](https://github.com/ejimenezperformance/ep-contact-point) · [ep-swing-tracking](https://github.com/ejimenezperformance/ep-swing-tracking)

**Biomechanics & sports science**
- [ep-throwing-biomech-reliability](https://github.com/ejimenezperformance/ep-throwing-biomech-reliability) · [ep-pitcher-biomech-replication](https://github.com/ejimenezperformance/ep-pitcher-biomech-replication) · [ep-tryout-velocity-replication](https://github.com/ejimenezperformance/ep-tryout-velocity-replication)
- [ep-off-mound-throw-tracker](https://github.com/ejimenezperformance/ep-off-mound-throw-tracker): counting off-mound throws from video for workload.

**Data engineering & AI**
- [ep-sql-pipeline](https://github.com/ejimenezperformance/ep-sql-pipeline) (Bronze/Silver/Gold in DuckDB) · [ep-before-signing-agent](https://github.com/ejimenezperformance/ep-before-signing-agent) (Google ADK + Gemini)

## Stack

Python (pandas, NumPy, SciPy, scikit-learn, XGBoost) · SQL (DuckDB, BigQuery) · dbt · Airflow · Docker · GitHub Actions · R/Shiny · Streamlit · d3.js · C3D (ezc3d) · Statcast · force plates · Blast

## How I work

- **A decision question first**, then a test chosen before looking at the results.
- **Out-of-sample checks and confidence intervals** for every claim, labeled `CONFIRMED` or `INTERPRETATION`.
- **Null results and corrections are published**, in the same repo, with what changed.
- Reproducible code, EN/ES documentation, public or openly licensed data.

<div align="center">
<sub>Emerson Performance · Análisis para el desarrollo del jugador de béisbol</sub>
</div>
