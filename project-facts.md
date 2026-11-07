# Project facts extracted from the attached files (step 3)

Source folder: `Website Creation /Projects` on Jacob's Mac. Every fact below is quoted or paraphrased from the named file; nothing here comes from memory. File paths are relative to `Projects/`.

Legend: **[kept]** = gets a card on the new site · **[read, not a project]** = read and set aside, with the reason.

---

## 1. VWAP execution algorithm — MGT435 Assignment 1 **[kept]**

- **Source files:** `ARIMA_Model_Report.pdf` (SHA-256 `03a9f0df…98ef`, byte-identical to `MGT435/Assignement 1/MGT435 Submission/MGT435 Assignment 1.pdf`); `MGT435/Assignement 1/MGT435 Submission/MGT435.docx` (same text); `MGT435/Assignement 1/Goal.docx` (assignment brief); `MGT435/Assignement 1/MGT435 Submission/vwap_repro_2024-11-04/README.md`; `…/performance_summary.csv`; `…/vwap_panel_lazy.py`.
- **Name on the file:** "Assignment 1: VWAP Implementation", course "MGT435 — Financial Market Trading", "Submitted By: Name: Jacob Hanna", "Date of Submission: Oct 10" (PDF created 2025-10-10).
- **Important:** the old site called this "Quantitative ARIMA high frequency trading model" and said it "Implemented ARIMA model to forecast stock prices". The PDF contains no ARIMA model; it is a VWAP execution algorithm. The old thumbnail (`Image1.jpg`) is a screenshot of this project's Streamlit dashboard ("VWAP Trade Summary — 1-Minute (Ex-Ante ↔ Dynamic) — Guarded & Exact"). The new card follows the PDF.
- **What it does (PDF, Design & Method / VWAP Execution):** "buy 50,000 shares for each of your 10 assigned tickers while staying close to that day's VWAP" (Goal.docx). "The execution strategy for the project was ultimately designed around a 1-minute trading interval between 9:31 to 16:00, excluding the first minute of the trading day to exclude auction pricing." "Trades are distributed using a largest-remainder method based on minute-level volume share. If rounding the shares causes an undershoot, a greedy top-up algorithm allocates remaining shares to the lowest-VWAP eligible … The VWAP guard ensures realised VWAP ≤ Day VWAP." "Instead of having the algorithm provide me with just a downloadable file, it was created with an interactive app. … It allows you to adjust the max volume, VWAP buffer, target shares, Max minute VWAP, and min volume."
- **Data (PDF, Data Handling / Goal.docx):** "TAQ trades, 20 training days (2024-09-30 … 2024-11-01) plus event day (2024-11-04)". "Only trade prints were used, and no quotes were included … Opening auction trades were excluded and any gaps with missing data were filled with 0 volume". "all trades with condition codes 'O' or 'Q' were excluded within the first minute". "excluding all prints that were + or – 10% of the mid-price".
- **Technologies (README.md / vwap_panel_lazy.py):** `pip install streamlit==1.37.1 pandas==2.2.2 numpy==1.26.4 altair==5.1.2` / `streamlit run vwap_panel_lazy.py`; imports `numpy`, `pandas`, `streamlit`. Python 3.11.
- **Role:** individual submission (single name on the cover).
- **Outcome (PDF p.5–7 and performance_summary.csv):** "the algorithm successfully met the 50,000-share target for each ticker and the realized VWAP being at or below the daily VWAP". "all tickers achieved negative slippage". performance_summary.csv: all 10 tickers (AAL, AMD, AMZN, CSCO, DJT, GOOG, HOOD, META, RIVN, SMCI) show Final Shares 50000 and negative slippage from −24.91 bps (AMZN) to −527.63 bps (DJT). Verification: "independent calculations of the VWAP using pandas and Numpy, which were compared to the model's output".
- **Link on site:** `files/VWAP_Execution_Report.pdf` (the same bytes as the old `ARIMA_Model_Report.pdf`, renamed to match its content).

## 2. A Statistical Study of Economic Growth and the Impacts of Corruption **[kept]**

- **Source file:** `Economics_Corruption.pdf` (SHA-256 `cc61abb4…348f`; identical to the old site's file). PDF metadata created 2025-10-24.
- **Name on the file:** "A Statistical Study of Economic Growth and The Impacts of Corruption — Jacob Hanna".
- **What it does (Introduction):** "By looking at the Corruption Perceptions Index (CPI) along with GDP, education, and healthcare data, we find interesting patterns. We explore how government spending on education and healthcare ties into CPI rankings".
- **Data and method (sections 1.1–1.4):** "the CPI data for 179 countries shows an average of 42.84 … The median is 39 … The standard deviation of 18.62". Variables named in the paper: CPI, GDP per capita (NYGDPPC), government education expenditure (SEXPD), primary completion (SEPRM), unemployment (SLUEN), health expenditure (SHXPD), life expectancy (SPDYN). "a variable named 'The Rank of xxx' has been made … as STATA would not convert the regular data". Correlation reported: "a really weak positive correlation between CPI and NYGDPPC of 0.1909".
- **Technologies:** Stata (named in the text; the old thumbnail `Image4.png` is Stata summary output for CPI). Nine original figures: "All visuals were made original by the authors of this paper".
- **Role:** title page names Jacob Hanna as author; the text uses "we" and the appendix says "authors". Treated as Jacob's paper, written in first person on the site.
- **Outcome (Conclusion):** "the analysis robustly supports that corruption significantly impedes economic growth by misallocating resources crucial for development. Data indicates a negative association between corruption and indicators like education and healthcare".
- **Link on site:** `files/Economics_Corruption.pdf`.

## 3. Kia valuation model — MGT341 group project **[kept]**

- **Source files:** `Kia_Valuation_Model.pdf` (SHA-256 `f8aaf92a…e48c`; identical to the old site's file); `MGT341/Project/MGT341 - Group Project.pdf` (same report with the group cover); `MGT341/Project/KIA_Valuation_Model.xlsx` (SHA-256 `81e11470…cb47`; identical to the old site's xlsx); `MGT341/Project/KIA_Valuation_Deck.pptx` (not opened; not needed).
- **Name/date on the file:** "Kia Valuation Model — Professor Jason Tome — November 26th, 2024"; group cover: "MGT341 - Group Project (Group 6) — Nayaz Khan, Aaryan Kale, Hiroosh Attanayake, Seif Al Azry, and Jacob Hanna". Course per assignment PDFs in `MGT341/Assignement/`: "MGT341 Financial Modeling and Data Analytics (Fall 2024)".
- **What it does (Problem/Solution):** "You are an investment banking associate at Evercore … Honda, is looking to make a fast-paced acquisition … Kia … two valuations. The first … from the perspective of the acquirer (Honda) … pessimistic. The second … from the perspective of the target (Kia) … optimistic." "Build a super user-friendly valuation model using the three valuation methods: Discounted Cash Flow (DCF) Analysis, Public Comparable Companies Analysis, and Precedent Transactions Analysis. Build the model in such a way, that you are able to value Kia without hardcoding any inputs."
- **Technologies (text and References):** Excel with data validation drop-downs and `IFERROR(INDEX(…MATCH…))` formulas; "All Precedents are From PitchBook"; "FactSet was used for DCF Inputs and Comps Analysis"; "an interactive Football Field analysis".
- **Role:** one of five group members (Group 6).
- **Outcome (Conclusion):** "A buyer will be looking to value Kia between $53.38 and $66.32 … while a seller will be looking to value Kia between $94.33 and $139.83". DCF share prices: buyer case "approximately $45.28 per share"; seller case "approximately $127.63". Shares outstanding used: "399 million".
- **Links on site:** `files/Kia_Valuation_Model.pdf`, `files/KIA_Valuation_Model.xlsx`.

## 4. Value + momentum portfolio backtest — MGT330 group project **[kept, new]**

- **Source file:** `MGT330/MGT330 Project-1.docx` (5.1 MB, 42 embedded Excel screenshots).
- **Name/date on the file:** "Group Project 13 Report — Department of Management, University of Toronto Mississauga — MGT330: Investment — Professor Jason Tome — March 22, 2025 — Jacob Hanna, Yixuan Tong, Ranxin Xiao".
- **What it does:** "This project explores an equity investment strategy that combines a value investment strategy and a momentum investment strategy." Screens: P/E vs industry average, P/B ≤ 2, dividend yield above industry average, 14-day RSI between 30 and 70, ≥ 5% annual earnings growth with no two consecutive quarterly declines, sector cap, equal weights, stop-loss at −10% and take-profit at +50%.
- **Data and tools:** "Using Bloomberg, one thousand stocks were imported into Excel"; filtered to "603" US-traded, then "59" after value screens, "38" after RSI, "23 stocks in total for backtesting". Data range "January 1, 2019, to March 12, 2025"; purchase date "March 12, 2023"; "$2mil investment with an equally weighted portfolio"; drop-down menus; "index and match with IF statements"; "We use a Macro to remove all columns with N/A".
- **Role:** group of three; the backtesting section is written in the first person by Jacob ("When performing the backtesting, I decided it would be best to try replicating realistic scenarios").
- **Outcome:** "the strategy, while initially performing well with earnings of approximately $692k"; year 2: "stop-losses prevented the investment from further degradation, resulting in a loss of approximately $36k, compared to a potential loss of roughly $160k without the stop-losses"; "18 of the 23 stocks outperformed the benchmark by 13.7%"; period-1 metrics: Sharpe "42%", Jensen's alpha "positive 30%", beta "0.015".
- **Thumbnail:** Figure 23 of the report (embedded `word/media/image23.png`, the $2,000,000 equal-weight portfolio table) → `images/mgt330_portfolio.png`.
- **Link on site:** none. The report cover carries two teammates' names and student numbers, so it is not published; you can add it later.

## 5. Campus Concierge — MGT495 team project (venture pitch + model) **[kept, new]**

- **Source files:** `MGT495/495 project/Campus Concierge.pdf` (17-slide deck, PDF author field "Sahar Himmati"); `MGT495/495 project/mgt495 project.xlsx` (sheets: DCF, Company Comparables, Revenue Build); `MGT495/495 project/MGT495_Note on the project_2026-02-02.pdf` (course brief); `MGT495/495 project/495 Project.docx` (planning draft; not used for facts).
- **Course/date:** "MGT495 Team Project 2026 … each team consisting of three students"; pitch "Monday, February 23 (Session 7)", deck due "Sunday, February 22". Course title per `MGT495/BulkWhiz_Case4_Answers.docx`: "MGT495 – Entrepreneurial Finance".
- **What it is (deck p.1–2):** "Campus Concierge — Student-run micro-task network for routine campus life, run by students, for students". "A pre-scheduled, batch-based campus grocery service and on-demand cleaning service provided BY on-campus students designed to reduce costs FOR on-campus students". Services: "Pre-Order Dorm Cleaning", "Pre-Order Grocery Delivery". Location: UTM / Mississauga, Canada.
- **Role (deck p.3):** "The Team - Equal Partners (33% each)": "JACOB HANNA — CEO & Co-Founder — Major: Finance Specialist & Economics Major".
- **Numbers (deck p.1, p.15, p.17):** "2,000+ On-Campus Housing Students"; "$36K Year 1 revenue potential at 1 campus"; "1.4M Canadian University Students"; revenue forecast 2026 $36,308 → 2030 $596,507; "Pre-Investment Company Value: $1,322,454"; "VC Funding Sought: $200,000"; "Equity Given Up: 13%"; valuation weighted "Exit Multiple 80% / Perpetuity Growth 20%"; "We used EV/Revenue to value the exit multiple".
- **Technologies:** Excel DCF and comparables model (`mgt495 project.xlsx`), slide deck.
- **Thumbnail:** deck page 15 ("Revenue Forecast") rendered from the PDF → `images/campus_concierge_revenue.png`.
- **Link on site:** none. The deck shows teammates' photos and names, so it is not published without their OK; you can add it later.

## 6. DeFi protocol analysis: EigenLayer — MGT444 Assignment 1 **[kept, new]**

- **Source file:** `MGT444/Assignement 1/MGT444 A1.pdf` (identical size to `MGT444 Draft.pdf`); drafts `MGT444 Updated.docx` etc. not used.
- **Name/date on the file:** "MGT444 — FinTech, Blockchain, & Decentralized Finance — Submitted By: Jacob Hanna — Assignment 1: DeFi Protocol Analysis — Date of Submission: November 7" (file dated Nov 2025).
- **What it is:** "As an analyst at a traditional finance firm assessing blockchain infrastructure threats, I examine EigenLayer is a protocol that lets decentralized apps rent Ethereum's security instead of rebuilding it." "Our firm faces three choices: ignore, integrate, or build on top of EigenLayer." "This report evaluates EigenLayer's technology, market positioning, risks, and potential impact on institutional finance."
- **Role:** individual.
- **Outcome (final paragraph):** "For institutions, the right move isn't avoidance but controlled engagement: build internal expertise, pilot small restaking exposure, and monitor AVS risk metrics."
- **Technologies:** research paper; no code.
- **Thumbnail:** opening paragraph of page 2, rendered from the PDF → `images/eigenlayer_paper.png`. (The diagram and table on page 2 carry EigenLayer branding and were not used.)
- **Link on site:** `files/EigenLayer_DeFi_Analysis.pdf` (copy of `MGT444 A1.pdf`). Note: like the VWAP PDF already on the old site, the cover shows your student number.

## 7. Forage virtual job simulations **[kept, new — one card]**

- **Source files:** `Bank of America/…completion_certificate.pdf`, `BCG/…completion_certificate.pdf`, `Goldman Sachs/…completion_certificate-2.pdf`; `FORAGE-FILES-README.md`.
- **Certificates (verbatim):**
  - "Jacob hanna — Investment Banking Job Simulation — Certificate of Completion — January 16th, 2025 — … completed practical tasks in: Understanding the Company: Historical Financial Performance & SWOT Analysis; Strategic Alternatives Available to the Company; Financial Modeling; Communicating Successfully; The Art of Building Long-Term Relationships" (Bank of America logo).
  - "Introduction to Strategy Consulting Job Simulation — January 16th, 2025 — … Challenge your Mental Models; Building New Boxes" (BCG).
  - "Operations Job Simulation — January 16th, 2025 — … Foundations of operations; Facilitating ultra-high net worth transactions" (Goldman Sachs).
- **Not counted:** the README also mentions JPMorgan and Citi simulations, but the folder holds no certificate for them, only Forage's "Model Answer" files (which are Forage's work, not yours). Only the three certified simulations go on the site.
- **Role:** individual.
- **Thumbnail:** Bank of America certificate page rendered from the PDF → `images/forage_certificate.png`.
- **Link on site:** none (certificates include verification codes; add them if you want).

---

## Read and set aside (not projects, or not your own work)

| File(s) | Why it is not a card |
|---|---|
| `MGT434/Cases/Merck and Pfizer Executive Summary - Group 7.docx`, `RBC & BMO Executive Summary.docx` | Weekly group case write-ups (1–2 pages); the other files in `MGT434/` are professor-distributed cases, lecture slides, readings and exam reviews |
| `MGT495/BulkWhiz_Case4_Answers.docx`, `MGT495/Cases/BulkWhiz_Series_A_Essay.docx`, `MGT495/Cases/Case 1–7` | Weekly case answers and professor-distributed case PDFs/screenshots; `MGT495_*Cheat_Sheet/Exam_Guide/Playbook` are study notes |
| `MGT341/Assignement/*` | Three course spreadsheet assignments (briefs are the professor's PDFs); routine coursework rather than a showcase project |
| `MGT330/MGT330 Midterm.docx`, `Speech Main Points.docx`, `MGT330/Solutions/Chapter_*.docx` | Exam, speech notes, textbook solutions |
| `MGT435/AI Transcripts/*`, `MGT444/AI Transcript*`, `MGT435/Cases/RIT*`, `MGT435/MGT435 Midterm/*`, `MGT442/Lecture Notes/*` | LLM audit transcripts required by the course, Rotman Interactive Trader case briefs, midterm prep, lecture notes |
| `Excel/*`, `Bank of America/Nintendo Profile Model Answer.pptx`, `BCG/Model Answer_*.pdf`, `BigTech - Excel Template.xlsx` | Forage "model answer" files written by Forage, not by you |
| `Assignment schedule.xlsx` | Personal schedule |
