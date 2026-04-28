# 🏏 IPL Performance Analysis — Power BI Dashboard

<div align="center">

> ### **Data Analytics Internship @ Labmentix** · Sports Analytics Project

[![PowerBI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=flat&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![PowerQuery](https://img.shields.io/badge/Power%20Query-Data%20Cleaning-217346?style=flat)](https://learn.microsoft.com/en-us/power-query/)
[![DAX](https://img.shields.io/badge/DAX-Measures%20%26%20KPIs-0078D4?style=flat)](https://learn.microsoft.com/en-us/dax/)
[![Domain](https://img.shields.io/badge/Domain-Sports%20Analytics-CC0000?style=flat)]()
[![Internship](https://img.shields.io/badge/Internship-Labmentix-0A66C2?style=flat)](https://www.labmentix.in)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat)]()

</div>

---

## 🏢 About the Organisation

**[Labmentix](https://www.labmentix.in)** is an **ISO 9001:2015 certified** ed-tech and industry training organisation headquartered in **Bengaluru, Karnataka (560029)**. Founded by **Swaraj Phatangade**, Labmentix bridges the gap between academic theory and industry-ready data analytics practice by immersing interns in real-world, production-grade problem statements from day one.

  | Detail | Info |
  |---|---|
  | 🏙️ **Location** | Bengaluru, Karnataka 560029 |
  | 🌐 **Website** | [www.labmentix.in](https://www.labmentix.in) |
  | 🏅 **Certification** | ISO 9001:2015 |
  | 👤 **Founder & CEO** | Swaraj Phatangade |
  | 💼 **Internship Role** | Data Analytics Intern |
  | 📅 **Duration** | 15 Mar 2026 → 15 Jun 2026 (3 Months) |
  | 👩‍💻 **Intern** | Shruti Gupta |

---

## 📌 Project Overview

This project conducts a comprehensive **performance analysis of the Indian Premier League (IPL)** from its inaugural season in 2008 through 2017 using **Power BI as the sole analytical and visualisation platform**. The analysis extracts meaningful, data-driven insights about team performances, individual player contributions, fielding efficiencies, toss dynamics, and venue-level match trends across a decade of IPL cricket — all delivered through two fully interactive Power BI dashboards.

  | Attribute | Detail |
  |---|---|
  | 🏏 **Dataset** | IPL Matches & Deliveries Dataset (2008–2017) |
  | 📏 **Matches Covered** | 636 matches across 10 seasons |
  | 🎯 **Project Type** | Sports Analytics · Business Intelligence Dashboard |
  | 🤝 **Contribution** | Individual |
  | 🛠️ **Tool** | Power BI Desktop (end-to-end: cleaning → modelling → dashboards) |
  | 📊 **Dashboards** | IPL Overview Dashboard + Player Performance Analysis Dashboard |

---

## 🗂️ Repository Structure

```
IPL_Analysis/
│
├── 📊 Power_BI_Final.pbix                   # Final Power BI file with both dashboards
├── 🖼️ Overview_Dashboard.png               # IPL Overview Dashboard screenshot
├── 🖼️ Performance_Dashboard.png            # Player Performance Analysis screenshot
├── 📄 Report.docx                           # Full business analytics report
├── 📄 IPL_Analysis.docx                     # Project brief and problem statement
└── 📋 README.md                             # Project documentation (you are here!)
```

---

## ❓ Problem Statement

The IPL generates enormous volumes of match data each season. Without proper analysis and visualisation, this raw data remains underutilised. Franchise owners, coaches, selectors, broadcasters, and cricket analysts face the following core challenges:

  | # | Business Problem |
  |---|---|
  | 1️⃣ | **Player Consistency** — No clarity on which players perform well across multiple seasons, making player retention and auction decisions difficult. |
  | 2️⃣ | **All-Round Performance** — Difficulty identifying reliable all-rounders contributing in batting, bowling, and fielding simultaneously. |
  | 3️⃣ | **Toss Dynamics** — No structured view of toss decision patterns and their actual relationship to match outcomes. |
  | 4️⃣ | **Team Dominance** — Inability to compare team-level dominance or identify weaker franchises at a glance across seasons. |
  | 5️⃣ | **Venue Intelligence** — No consolidated view of hosting city patterns — critical for venue planning and broadcasting deals. |
  | 6️⃣ | **Fielding Impact** — Fielding contributions (catches and run-outs) are rarely quantified despite their direct influence on match results. |

**Business Objective:** To conduct a comprehensive, data-driven analysis of IPL (2008–2017) to identify the most successful teams, top-performing batsmen, most impactful bowlers, fielding excellence contributors, toss dynamics, and venue-level patterns — empowering IPL stakeholders to make informed, evidence-based decisions in player auctions, team strategy, commercial planning, and season scheduling.

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| 📊 **Primary BI Tool** | Power BI Desktop |
| 🔄 **Data Cleaning & Transformation** | Power Query Editor |
| 🧮 **Custom Measures & KPIs** | DAX (Data Analysis Expressions) |
| 🔗 **Data Modelling** | Relational Model — Fact & Dimension Tables |
| 📈 **Chart Types Used** | Bar Charts, Pie/Donut Charts, KPI Cards, Tables/Matrix, Slicers |
| 🔀 **Version Control** | Git, GitHub |

---

## 📦 Key Deliverables

| Deliverable | Description |
|---|---|
| 📊 **Power_BI_Final.pbix** | Fully interactive Power BI file with both dashboards, data model, DAX measures, and slicers |
| 🖼️ **Overview_Dashboard.png** | IPL Overview Dashboard — macro-level team wins, toss data, and venue stats |
| 🖼️ **Performance_Dashboard.png** | Player Performance Analysis Dashboard — batting, bowling, and fielding breakdown |
| 📄 **Report.docx** | Full 10-section business analytics report with insights and recommendations |

---

## 🔬 Project Pipeline

The project follows a structured **4-phase analytics pipeline** executed entirely within Power BI.

---

### Phase 1 · 📥 Data Collection

IPL match-level and player-level data for seasons 2008–2017 was collected and compiled into two structured CSV datasets.

**Matches Dataset** — 18 columns covering match results, toss decisions, venues, umpires, and win margins.

  | Column | Description |
  |---|---|
  | id | Unique match identifier |
  | season | IPL season year |
  | city | City where the match was played |
  | date | Match date |
  | team1 / team2 | Competing teams |
  | toss_winner | Team that won the toss |
  | toss_decision | Decision made — bat or field |
  | result | Match result type (normal, tie) |
  | dl_applied | Duckworth-Lewis method applied (1/0) |
  | winner | Match-winning team |
  | win_by_runs / win_by_wickets | Margin of victory |
  | player_of_match | Player of the Match awardee |
  | venue | Stadium name |
  | umpire1 / umpire2 / umpire3 | Umpire details |

**Deliveries Dataset** — 21 columns of ball-by-ball data covering every delivery bowled across all 636 matches.

  | Column | Description |
  |---|---|
  | match_id | Match identifier (links to Matches dataset) |
  | inning | Inning number (1 or 2) |
  | batting_team / bowling_team | Teams batting and bowling |
  | over / ball | Over and ball number |
  | batsman / non_striker / bowler | Player names per delivery |
  | batsman_runs / extra_runs / total_runs | Runs scored per delivery |
  | wide_runs / bye_runs / legbye_runs / noball_runs / penalty_runs | Extras breakdown |
  | player_dismissed | Dismissed player name (if any) |
  | dismissal_kind | Method of dismissal (caught, bowled, run-out, etc.) |
  | fielder | Fielder involved in dismissal |

---

### Phase 2 · 🔄 Data Cleaning & Transformation (Power Query Editor)

All cleaning and transformation was performed entirely within Power BI's Power Query Editor — no external tools were used.

1. **Duplicate & Null Removal** — Removed duplicate records and blank entries from both match and player datasets
2. **Name Standardisation** — Standardised player name formats and corrected team name spelling inconsistencies across seasons
3. **Derived Columns** — Created calculated columns for total boundary count (fours + sixes), win percentages, and toss-to-win ratios
4. **Table Merging** — Merged multiple source tables using Power Query's merge and append queries to create unified fact and dimension tables
5. **Data Type Validation** — Applied type conversions, trimmed whitespace, and validated categorical values for team names, cities, and player roles

---

### Phase 3 · 🔗 Data Modelling

A relational data model was designed within Power BI linking the Matches and Deliveries datasets. Relationships were established between match data, player data, venue data, and team data tables to enable seamless cross-filtering across all visuals. Custom DAX measures were written for KPIs including toss win percentage, player-level aggregations, and boundary totals.

---

### Phase 4 · 📊 Dashboard Development

Two fully interactive dashboards were built in Power BI Desktop with **Season**, **City**, and **Team** slicers enabling dynamic drill-down across all visuals.

---

## 📊 Dashboard Visuals

### Dashboard 1 · 🏆 IPL Overview Dashboard (2008–2017)

Provides a consolidated macro-level snapshot of the entire decade of IPL cricket — designed for franchise management, analysts, and broadcasters.

---

#### Chart 1 — KPI Summary Cards
**Type:** KPI Cards

Five cards at the top communicate the scale of IPL over the decade at a glance. A toss win percentage of just **51.10%** is a key strategic insight — confirming that winning the toss gives only a marginal statistical advantage, and that team quality and player execution matter far more than the coin flip.

  | **636** Total Matches | **194K** Total Runs | **7K** Total Wickets | **7K** Total Sixes | **51.10%** Toss Win % |
  |---|---|---|---|---|

---

#### Chart 2 — Most Successful IPL Teams
**Type:** Univariate · Categorical · Horizontal Bar Chart

Ranks all IPL franchises by total match wins from 2008 to 2017. **Mumbai Indians dominate with 92 wins**, followed by Chennai Super Kings (79) and Kolkata Knight Riders (77). A significant gap exists between established teams and newer or short-lived franchises — Kochi Tuskers managed only 6 wins while Rising Pune Supergiants recorded just 10. This directly answers the business question of team dominance and franchise investment value.

---

#### Chart 3 — Toss Wins by Each Team
**Type:** Bivariate · Categorical–Numerical · Horizontal Bar Chart

Mumbai Indians lead toss wins with 85, followed by Kolkata Knight Riders (78) and Delhi Daredevils (72). Cross-referencing with Chart 2 reveals that toss wins do not guarantee match victories — Delhi Daredevils won 72 tosses but only 62 matches, confirming that post-toss execution is the true differentiator between winning and losing.

---

#### Chart 4 — Toss Decision: Bat vs. Field
**Type:** Univariate · Categorical · Donut Chart

**57% of toss-winning captains opted to field first** while 43% chose to bat. This is a significant strategic insight — the majority of captains across the decade believed chasing was more advantageous than setting a target, fully aligned with the global evolution of T20 strategy where second-innings conditions and target clarity favour the chasing team.

---

#### Chart 5 — Matches Hosted by Each City
**Type:** Univariate · Categorical · Table Visual

**Mumbai hosted the most matches (85)**, followed by Bangalore (66), Kolkata (61), and Delhi (60). **Wankhede Stadium is identified as the Lucky Stadium** for Mumbai Indians. Cities like Jaipur (33 matches) and Chandigarh (46 matches) represent markets with significant scheduling growth potential. This data is critical for event management, stadium sponsorship deals, and regional fan engagement strategy.

---

### Dashboard 2 · 🧑‍🏏 Player Performance Analysis

Drills into individual player contributions across three dimensions — batting (runs and boundaries), bowling (wickets), and fielding (catches and run-outs).

---

#### Chart 6 — Top 8 Run Scorers in IPL
**Type:** Univariate · Numerical · Vertical Bar Chart

**Suresh Raina leads with 4,548 runs**, closely followed by Virat Kohli (4,423), Rohit Sharma (4,207), Gautam Gambhir (4,132), and David Warner (4,014). These five players are in a class of their own in terms of batting consistency and longevity — the safest retention investments in any IPL auction. RV Uthappa (3,778), CH Gayle (3,651), and S Dhawan (3,561) complete the top eight.

---

#### Chart 7 — Top 5 Sixes & Fours by Players
**Type:** Bivariate · Categorical–Numerical · Grouped Bar Chart

Compares the top five batsmen by boundary type. **Gautam Gambhir dominates in fours with 484 hits**, while **Suresh Raina leads in sixes with 402**. Chris Gayle shows the highest sixes-to-fours ratio (297 sixes / 266 fours) — confirming his explosive power-hitting style. Virat Kohli's high four count (384) alongside moderate sixes (160) reflects his technically correct, ground-based batting approach best suited to anchor roles.

---

#### Chart 8 — Top Wicket Takers in IPL
**Type:** Univariate · Numerical · Horizontal Bar Chart

**SL Malinga is the undisputed leader with 154 wickets** — a full 20 ahead of second-place Amit Mishra (134). Harbhajan Singh (127) and PP Chawla (126) follow closely, reinforcing the decisive value of experienced spinners in Indian conditions. DJ Bravo (122) represents the impact of quality overseas pace all-rounders. **Four spinners appear in the top 10**, making spin the primary wicket-taking weapon across IPL seasons.

---

#### Chart 9 — Top Fielders: Run-Outs
**Type:** Bivariate · Categorical–Numerical · Table Visual

**MS Dhoni tops the run-out table with 20** — leveraging his legendary wicket-keeping reflexes and match awareness. Ravindra Jadeja follows with 19, underlining his exceptional athleticism. Virat Kohli (14) and MK Pandey (14) also feature prominently — reinforcing that modern IPL teams treat fielding as a core match-winning skill directly affecting run rates and dismissals.

---

#### Chart 10 — Top Fielders: Catches
**Type:** Multivariate · Categorical–Numerical · Pie Chart

The top five fielders contributed almost equally in catches. **KD Karthik leads with 88 catches (22%)**, followed by RV Uthappa (83, 21%), SK Raina (81, 20%), AB de Villiers (76, 19%), and MS Dhoni (75, 19%). The near-equal distribution confirms all five are consistently elite in the field — highly relevant data for captains making fielding placements and team selection decisions.

---

## 💡 Insights & Business Recommendations

**Answers to the 6 key business problems:**

  | # | Business Problem | Finding |
  |---|---|---|
  | 1️⃣ | Most consistent performers | SK Raina (4,548 runs) and V Kohli (4,423 runs) are the standout multi-season batting investments across the decade. |
  | 2️⃣ | Best all-round performers | MS Dhoni excels in both run-outs (20) and catches (75) — the most complete fielder-captain in the dataset. |
  | 3️⃣ | Toss influence on results | Toss win rate of 51.10% confirms toss has minimal impact; team quality and execution drive outcomes. |
  | 4️⃣ | Team dominance | Mumbai Indians (92 wins) are the dominant franchise — sustained by superior management, retention, and coaching infrastructure. |
  | 5️⃣ | Venue intelligence | Mumbai (85 matches) and Bangalore (66) are the premier venues; Jaipur and Hyderabad are high-growth scheduling markets. |
  | 6️⃣ | Fielding impact | Top fielders (Dhoni, Jadeja, Gambhir) demonstrably affect match outcomes through catches and run-outs — a critical but undervalued metric. |

**Strategic Recommendations:**

- Retain **SK Raina and V Kohli** as core batting assets — both have demonstrated consistent run-scoring across multiple seasons, making them the most reliable batting investments
- Prioritise **death-over specialists** like Malinga (154 wickets) — the final overs are the most decisive phase in T20 cricket and his profile directly influences match outcomes
- Build **spinner depth** in every squad — four spinners in the top 10 wicket takers confirm that spin is the primary IPL wicket-taking weapon
- Train teams specifically for **chasing line-ups** — 57% of toss winners field first, making second-innings batting the structural norm
- Invest in **fielding drills** focused on run-outs; Dhoni and Jadeja's numbers show athleticism in the field directly saves critical runs and changes match results
- Target **Mumbai and Bangalore** for high-value fixtures including playoffs; expand scheduling to **Jaipur and Hyderabad** to grow regional fan bases and sponsorship markets

---

*© 2026 Shruti Gupta · Labmentix Internship Portfolio · All Rights Reserved*