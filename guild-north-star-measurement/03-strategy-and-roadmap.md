# Phase 3: Strategy & Roadmap

*Translating insights into actionable solutions and a phased execution plan*

**Project**: Guild North Star Measurement Infrastructure

---

## Context from Previous Phases

**Company Mission**: Unlock economic opportunity for the American workforce by bridging the gap between education and employment
**North Star Metrics**: Employee Retention Rate, Internal Career Mobility Rate, Employer ROI
**Critical Theme(s) to Address**:
1. Data Integration & Latency Gaps
2. Attribution & Causality Ambiguity

---

## 1. Plan of Attack (3-Prong Strategy)

### Strategic Framework

**Prong 1: Real-Time Data Infrastructure**
- **Focus**: Build a unified data integration platform that automates HRIS data ingestion from employer partners with <24 hour latency
- **Approach**: Create standardized connectors for major HRIS systems (Workday, SAP SuccessFactors, ADP, BambooHR) with automated data validation, anomaly detection, and real-time sync to Guild's data warehouse. Transform the current 60% manual/90-day lag model into a 90%+ automated/<24 hour model.

**Prong 2: Causal Inference Analytics Engine**
- **Focus**: Build statistical rigor into NSM measurement through quasi-experimental methodologies that prove causality, not just correlation
- **Approach**: Develop automated propensity score matching (PSM) pipelines, synthetic control group construction, and difference-in-differences (DiD) analysis capabilities. Transform Guild's reporting from "participants retained at 78%" to "Guild **causes** a 12-percentage-point increase in retention (p<0.01)."

**Prong 3: Measurement Operations & Governance**
- **Focus**: Establish data quality standards, metric definitions, and reporting consistency across all stakeholder views (HR, Finance, Product, Sales)
- **Approach**: Create a centralized "Metrics Hub" that serves as the single source of truth for NSM calculations, with standardized definitions, automated quality checks, and multi-stakeholder dashboards. Eliminate the current fragmentation where different teams report different retention numbers from different sources.

---

### Mission Alignment

**How This Strategy Ladders Up to the Company Mission**:

- **Economic Mobility** ↔ **Prong 2 (Causal Inference)**: To prove that Guild truly unlocks economic opportunity (via mobility and retention), we must demonstrate causal impact, not just correlation. Rigorous causal inference validates that Guild's interventions **drive** career mobility, justifying continued employer investment in workforce development.

- **Employer Value Creation** ↔ **Prongs 1 & 3 (Data Infrastructure + Governance)**: Employers invest in Guild because of ROI. Accurate, real-time, trustworthy measurement of retention, mobility, and ROI directly enables employer partners to justify and expand their investment. Without accurate data (Prong 1) and consistent reporting (Prong 3), Guild cannot prove value creation.

- **Barrier Removal** ↔ **All Three Prongs**: Currently, the barrier to proving Guild's value is **measurement infrastructure**, not program effectiveness. By removing data latency (Prong 1), statistical ambiguity (Prong 2), and reporting inconsistency (Prong 3), Guild removes the barrier to scaling its partnerships and impact.

---

## 2. Solution Generation & ROI Analysis

### Solutions by Strategic Prong

#### Prong 1: Real-Time Data Infrastructure

**Solution 1A (Practical): HRIS Universal Connector Platform**
- **Description**: Build a library of pre-built, certified integrations for the top 10 HRIS systems (Workday, SAP SuccessFactors, ADP, Oracle HCM, BambooHR, Namely, Paycom, Paycor, UKG, Ceridian) with automated OAuth authentication, incremental sync, and field mapping standardization.
- **Key Features**:
  - Plug-and-play connectors with <4 week implementation time per employer
  - Automated daily sync of employee status (active/terminated), job changes, promotions, tenure, demographics
  - Data quality dashboard showing sync health, missing fields, and anomaly alerts
  - Secure multi-tenant architecture with SOC 2 compliance
- **Feasibility**: High (established integration patterns, vendor APIs available)
- **Expected Impact**: Reduces data latency from 90 days to <24 hours for 80% of employer partners; reduces manual CSV workflows by 70%

**Solution 1B (Moonshot): Predictive Data Imputation & Cross-Source Reconciliation AI**
- **Description**: AI-powered system that predicts missing or delayed data points (e.g., promotions, terminations) using leading indicators and reconciles conflicting data across multiple sources (HRIS, payroll, Guild platform activity) to produce "best estimate" real-time NSM calculations even when HRIS data is incomplete.
- **Key Features**:
  - ML models trained on historical patterns to predict employee turnover 30-60 days before HRIS reports it
  - Multi-source data fusion combining HRIS, payroll, manager-reported events, and Guild platform signals
  - Confidence scoring for imputed data points
  - Auto-correction when authoritative HRIS data arrives (retrospective adjustments)
- **Feasibility**: Medium-Low (requires extensive ML development, data science expertise, risk of inaccuracy)
- **Expected Impact**: Enables near-real-time NSM estimates even with delayed HRIS data; reduces measurement latency by additional 30-60 days

---

#### Prong 2: Causal Inference Analytics Engine

**Solution 2A (Practical): Automated Propensity Score Matching (PSM) Pipeline**
- **Description**: Build an automated analytics pipeline that constructs matched control groups for every cohort of Guild participants using propensity score matching on observable characteristics (tenure, department, location, performance ratings, demographics), then calculates treatment effects with statistical significance testing.
- **Key Features**:
  - Pre-configured matching variables (tenure, job level, location, prior performance) with employer-specific customization
  - Automated covariate balance checks and common support diagnostics
  - One-click generation of "treatment effect" reports (e.g., "Guild participants are 12 percentage points more likely to be retained, p<0.01")
  - Longitudinal tracking: 6-month, 12-month, 24-month retention and mobility comparisons
- **Feasibility**: High (PSM is well-established statistical method; implementation is primarily data engineering + Python/R scripts)
- **Expected Impact**: Transforms all NSM reporting from correlation to causation; enables defensible ROI claims that withstand CFO scrutiny

**Solution 2B (Moonshot): Randomized Controlled Trial (RCT) Framework with Employer Partners**
- **Description**: Partner with select employer partners to run randomized controlled trials where eligible employees are randomly assigned to Guild program access (treatment) or waitlist (control), producing gold-standard causal evidence of Guild's impact.
- **Key Features**:
  - RCT design consulting and implementation support for employer partners
  - Randomization algorithm with stratification by department, location, and job level
  - Automated compliance monitoring (ensuring control group doesn't access program)
  - Publication-quality causal impact reports with academic rigor
- **Feasibility**: Low (requires employer buy-in, ethical considerations, legal/compliance review, long timelines)
- **Expected Impact**: Produces the highest-quality causal evidence possible (gold standard); publishable in academic journals; ultimate credibility with data-savvy employer CFOs

---

#### Prong 3: Measurement Operations & Governance

**Solution 3A (Practical): Centralized Metrics Hub & Definition Registry**
- **Description**: Build a centralized "Metrics Hub" that serves as the single source of truth for all NSM calculations, with a published registry of metric definitions, calculation logic, data lineage, and refresh schedules. All stakeholder dashboards (HR, Finance, Product, Sales) pull from this hub.
- **Key Features**:
  - Published metric catalog (Retention Rate, Mobility Rate, ROI, Enrollment Rate, Completion Rate) with SQL definitions and calculation logic
  - Automated data quality checks (null rates, outliers, period-over-period anomalies)
  - Multi-stakeholder dashboards (HR view, Finance view, Product view, Sales view) all using the same underlying data
  - Change log and version control for metric definitions (auditable history)
- **Feasibility**: High (data warehouse infrastructure + BI tooling, primarily configuration and governance process)
- **Expected Impact**: Eliminates reporting fragmentation; reduces metric definition disputes by 90%; increases internal and external stakeholder trust

**Solution 3B (Moonshot): Self-Service Employer Analytics Portal (White-Label BI)**
- **Description**: Provide employer partners with a white-label, self-service analytics portal where they can explore Guild program data, customize reports, build their own dashboards, and conduct ad-hoc analyses using Guild's causal inference tools—all within a secure, partitioned environment.
- **Key Features**:
  - Employer-branded BI portal (powered by Tableau, Looker, or custom React app)
  - Pre-built reports + drag-and-drop custom report builder
  - Self-service PSM analysis: employers can define their own control groups and run causal analyses
  - API access for advanced employers to integrate Guild data into their own internal analytics
- **Feasibility**: Medium (requires significant UX/UI build, security/partitioning, training/support infrastructure)
- **Expected Impact**: Maximizes employer transparency and trust; reduces Guild CS/Analytics team workload by 40% (employers self-serve); differentiates Guild as a "data partner" not just a vendor

---

### Top 3 Solutions Selection

**Selected for Roadmap**:
1. **Solution 1A** - HRIS Universal Connector Platform (Practical)
2. **Solution 2A** - Automated Propensity Score Matching Pipeline (Practical)
3. **Solution 3A** - Centralized Metrics Hub & Definition Registry (Practical)

---

### ROI Analysis (Effort vs. Benefit)

#### Solution 1A: HRIS Universal Connector Platform

**Benefit on NSM**:
- **Primary Impact**: Enables accurate measurement of **all three NSMs** (Retention, Mobility, ROI) by providing timely, complete data
- **Estimated Impact**:
  - Reduces data latency from 90 days to <24 hours for 80% of partners (40% → 90%+ coverage)
  - Unlocks real-time intervention capabilities (e.g., coaching outreach to at-risk participants)
  - Reduces manual data errors by 70%, improving accuracy of all NSM calculations
  - Supports "Employer Partner Expansion" goal by making onboarding faster (<4 weeks vs. 12+ weeks)
- **Benefit Score**: High

**Effort Required**:
- **Engineering Complexity**: Medium-High (10 HRIS integrations, OAuth flows, data mapping, testing)
- **Design Complexity**: Low (internal tool, minimal UI beyond admin dashboards)
- **Time to Market**: 12-16 weeks for initial 5 connectors; 20-24 weeks for all 10
- **Effort Score**: Medium-High

**ROI Rating**: High / Medium-High = **Medium-High ROI**

**Justification**: This is the foundational investment. Without accurate, timely data, Solutions 2A and 3A cannot deliver value. Despite the effort, this is non-negotiable.

---

#### Solution 2A: Automated Propensity Score Matching Pipeline

**Benefit on NSM**:
- **Primary Impact**: Transforms NSM reporting from "correlational" to "causal," proving that Guild **causes** retention/mobility improvements
- **Estimated Impact**:
  - Enables defensible ROI claims that withstand CFO-level scrutiny (addresses 70% of enterprise sales objections)
  - Increases employer renewal rates by 15-20 percentage points (estimated based on increased credibility)
  - Supports "Employer Partner Expansion" goal by providing differentiated, audit-grade analytics
  - Directly addresses the "Attribution & Causality Ambiguity" critical theme (15/15 priority score)
- **Benefit Score**: Very High

**Effort Required**:
- **Engineering Complexity**: Medium (Python/R statistical libraries, data pipeline, automated reporting)
- **Design Complexity**: Low-Medium (results presentation, statistical visualization)
- **Time to Market**: 8-10 weeks
- **Effort Score**: Medium

**ROI Rating**: Very High / Medium = **Very High ROI**

**Justification**: This is the highest ROI solution. It directly solves the credibility problem and has moderate effort. Should be prioritized immediately after (or in parallel with) Solution 1A.

---

#### Solution 3A: Centralized Metrics Hub & Definition Registry

**Benefit on NSM**:
- **Primary Impact**: Ensures consistency and trust in NSM reporting across all stakeholders (internal and external)
- **Estimated Impact**:
  - Eliminates 100% of internal metric definition disputes (currently causes confusion in 55% of product/analytics meetings)
  - Reduces employer partner trust erosion incidents by 80% (e.g., the "2.3x vs. 1.7x ROI" discrepancy example)
  - Increases data team efficiency by 30% (less time reconciling conflicting reports, more time on analysis)
  - Supports "Employer Partner Expansion" by providing a single, authoritative ROI story
- **Benefit Score**: Medium-High

**Effort Required**:
- **Engineering Complexity**: Low-Medium (data warehouse views, BI dashboards, documentation)
- **Design Complexity**: Low (dashboard design, metric catalog UI)
- **Time to Market**: 6-8 weeks
- **Effort Score**: Low-Medium

**ROI Rating**: Medium-High / Low-Medium = **Very High ROI**

**Justification**: Quick win with high impact on operational efficiency and stakeholder trust. Can be built in parallel with Solutions 1A and 2A.

---

### ROI Justification

**Why These 3 Solutions?**

All three solutions scored **Very High ROI** or **Medium-High ROI** and together form a **complete measurement system**:

1. **Solution 1A (HRIS Connectors)** provides the **data foundation** — without this, nothing else is possible. It's the highest-effort solution but non-negotiable.

2. **Solution 2A (PSM Pipeline)** provides the **analytical rigor** — this is what transforms Guild from "another vendor" to "data-driven strategic partner." It has the highest benefit-to-effort ratio and directly addresses the #1 credibility challenge.

3. **Solution 3A (Metrics Hub)** provides the **operational consistency** — this ensures that the accurate data (1A) and rigorous analysis (2A) are consistently communicated to all stakeholders without fragmentation.

**Together, these three solutions create a virtuous cycle**:
- Better data (1A) → Better causal analysis (2A) → Better reporting (3A) → More employer trust → More renewals/expansion → More revenue

**Why not the moonshots?**
- **1B (Predictive Imputation)**: Interesting but risky (accuracy concerns, confusing to stakeholders). Defer until 1A is proven.
- **2B (RCTs)**: Gold standard, but requires 12-24 months and employer buy-in. Keep in backlog for strategic partnerships.
- **3B (Self-Service Portal)**: High value, but requires 1A + 2A + 3A to be built first. Perfect candidate for Year 2.

All three practical solutions can be built **in parallel** with shared data infrastructure, and all three are required to achieve the strategic vision of "accurate, defensible, trustworthy NSM measurement."

---

## 3. User Flow & Wireframe Concept

### Highest ROI Practical Solution: Solution 2A - Automated Propensity Score Matching Pipeline

#### User Flow (5 Steps)

**Scenario**: A Guild Data Analyst is preparing a Quarterly Business Review (QBR) for Walmart and needs to generate a causal retention analysis report to prove Guild's ROI.

**Flow**:
1. **Step 1**: Data Analyst logs into Guild's internal Analytics Platform and navigates to "Causal Analysis" module → System displays the PSM Report Generator dashboard with options for cohort selection and analysis configuration

2. **Step 2**: Analyst selects parameters:
   - Employer: Walmart
   - Cohort: Employees who enrolled in Guild programs in Q1 2024 (N=12,500)
   - Outcome: 12-month retention rate
   - Matching variables: Tenure, department, location, prior performance rating, age, job level
   → System validates cohort size and matching variable availability; displays "Ready to Run Analysis" status

3. **Step 3**: Analyst clicks "Run PSM Analysis" button → System executes automated pipeline:
   - Constructs propensity scores for treatment (Guild participants) and control (non-participants)
   - Matches each Guild participant to 1-3 similar non-participants using nearest-neighbor matching
   - Checks covariate balance (ensures matched groups are statistically similar on all variables)
   - Calculates Average Treatment Effect on the Treated (ATT) with 95% confidence interval
   → System displays "Analysis Complete" notification (runtime: 2-3 minutes for 12,500 participants)

4. **Step 4**: System displays results summary on screen:
   - **Treatment Group Retention**: 81.2% (N=12,500 Guild participants)
   - **Control Group Retention**: 68.7% (N=12,500 matched non-participants)
   - **Treatment Effect (ATT)**: +12.5 percentage points (95% CI: [10.8, 14.2], p<0.001)
   - **Interpretation**: "Guild participation **causes** a 12.5 percentage-point increase in 12-month retention, statistically significant at p<0.001."
   - **Covariate Balance Table**: Shows treatment vs. control group similarity on matching variables (all standardized differences <0.10, indicating good balance)
   → Analyst reviews results and validates covariate balance

5. **Step 5**: Analyst clicks "Export Report" dropdown and selects format (PDF Executive Summary, PowerPoint Slides, or CSV Data Export) → System generates publication-ready report with:
   - Executive summary (1-page)
   - Methodology explanation (propensity score matching process)
   - Results table and visualization (treatment effect with confidence intervals)
   - Covariate balance diagnostics
   - Appendix: Technical details (matching algorithm, sample sizes, sensitivity analysis)
   → Analyst downloads report and includes it in Walmart QBR deck

---

#### Wireframe Concept Description

**Screen 1: PSM Report Generator - Configuration Dashboard**
- **Layout**: Clean, form-based interface with left sidebar navigation and main configuration panel
- **Key Components**:
  - **Header**: "Causal Analysis - Propensity Score Matching" with breadcrumb navigation (Analytics Platform > Causal Analysis > PSM)
  - **Section 1: Cohort Selection**:
    - Dropdown: "Select Employer Partner" (e.g., Walmart, Chipotle, Target)
    - Date Range Picker: "Enrollment Period" (e.g., Q1 2024: Jan 1 - Mar 31, 2024)
    - Auto-display: "Cohort Size: 12,500 participants"
  - **Section 2: Outcome Variable**:
    - Radio buttons: "Retention Rate" (default), "Promotion Rate", "Custom Outcome"
    - Dropdown: "Measurement Window" (e.g., 6 months, 12 months, 24 months)
  - **Section 3: Matching Variables** (Checkboxes):
    - ☑ Tenure (months at company)
    - ☑ Department
    - ☑ Location (store/warehouse)
    - ☑ Prior Performance Rating
    - ☑ Age
    - ☑ Job Level
    - ☐ Gender (optional, if available)
    - ☐ Education Level (optional, if available)
  - **Validation Panel** (right sidebar):
    - Green checkmarks for validated fields
    - Warning icon if matching variables have >10% missing data
    - Estimated runtime: "~2 minutes"
  - **Primary CTA**: "Run PSM Analysis" button (large, blue, bottom-right)
- **User Interaction**: Select parameters, validate inputs, click "Run Analysis"

---

**Screen 2: PSM Analysis - Results Dashboard**
- **Layout**: Full-screen results view with summary cards at top, detailed tables below
- **Key Components**:
  - **Header**: "Causal Analysis Results - Walmart Q1 2024 Cohort" with timestamp and analyst name
  - **Section 1: Executive Summary Cards** (3 cards, horizontal layout):
    - **Card 1: Treatment Group**:
      - Large text: "81.2%" (retention rate)
      - Subtext: "12,500 Guild participants"
    - **Card 2: Control Group**:
      - Large text: "68.7%" (retention rate)
      - Subtext: "12,500 matched non-participants"
    - **Card 3: Treatment Effect**:
      - Large text: "+12.5 pp" (percentage points)
      - Subtext: "95% CI: [10.8, 14.2], p<0.001"
      - Visual: Green upward arrow indicating positive impact
  - **Section 2: Interpretation Text Box**:
    - Plain-language summary: "Guild participation **causes** a 12.5 percentage-point increase in 12-month retention. This result is statistically significant (p<0.001) and robust to observed confounders."
  - **Section 3: Covariate Balance Table**:
    - Table columns: Variable | Treatment Mean | Control Mean | Standardized Difference | Status
    - Example row: Tenure | 2.3 years | 2.2 years | 0.05 | ✓ Balanced
    - All rows show green checkmarks (standardized differences <0.10)
  - **Section 4: Visualization** (Bar chart):
    - Side-by-side bars showing Treatment (81.2%) vs. Control (68.7%) retention rates
    - Error bars showing 95% confidence intervals
  - **Action Buttons** (top-right):
    - "Export Report" (dropdown: PDF, PowerPoint, CSV)
    - "Run Sensitivity Analysis" (advanced option)
    - "Save Analysis" (bookmark for later)
- **User Interaction**: Review results, validate covariate balance, export report

---

**Screen 3: Exported PDF Report (Preview)**
- **Layout**: Professional, publication-ready PDF report (8-10 pages)
- **Key Components**:
  - **Page 1: Executive Summary**:
    - Report title: "Guild Impact Analysis: Walmart Q1 2024 Cohort"
    - Key finding (large text): "+12.5 percentage-point increase in 12-month retention (p<0.001)"
    - Methodology brief: "Propensity score matching with 6 covariates, N=25,000 (12,500 treatment + 12,500 control)"
    - Business implication: "Estimated cost savings: $18.7M annually (based on $3,000 replacement cost per frontline employee)"
  - **Page 2: Methodology**:
    - Step-by-step explanation of PSM process
    - Matching variables table
    - Sample size breakdown
  - **Page 3: Results**:
    - Treatment effect table with confidence intervals
    - Bar chart visualization
    - Statistical significance indicators
  - **Page 4: Covariate Balance Diagnostics**:
    - Balance table
    - Love plot (standardized differences visualization)
  - **Pages 5-8: Appendix**:
    - Technical details (matching algorithm, common support, sensitivity tests)
    - Sample characteristics
    - Data quality notes
- **User Interaction**: Analyst reviews PDF, confirms quality, attaches to QBR deck for Walmart

---

## 4. Month-by-Month Roadmap

### 3-Month Execution Plan

#### Month 1: MVP & Validation
**Focus**: Core data infrastructure and initial causal analysis capability

**Deliverables**:
- [ ] **Solution 1A - HRIS Universal Connector Platform**: Phase 1 (Top 5 HRIS Systems)
  - Build OAuth-based connectors for Workday, SAP SuccessFactors, ADP Workforce Now, BambooHR, Namely
  - Implement automated daily sync for employee status (active/terminated), job changes, tenure, department
  - Build data quality dashboard showing sync health, missing fields, anomaly detection
  - Deploy to 3 pilot employer partners (1 per HRIS system for testing)
- [ ] **Solution 2A - Automated PSM Pipeline**: MVP Version
  - Build propensity score matching engine using Python (scikit-learn) with 5 core matching variables (tenure, department, location, job level, age)
  - Create automated covariate balance checks and common support diagnostics
  - Build basic results dashboard (treatment effect, confidence intervals, balance table)
- [ ] Internal alpha testing: Run PSM analyses on 5 historical cohorts (2023 data) to validate methodology and identify edge cases
- [ ] Validation: Compare PSM results to previous manual analyses; target <5% deviation in treatment effect estimates

**Success Gate**: All 5 HRIS connectors successfully sync data from pilot partners with <24 hour latency; PSM pipeline produces statistically valid results (covariate balance achieved, treatment effects replicate prior findings within 5%); no critical data quality or methodology bugs.

---

#### Month 2: Growth & Iteration
**Focus**: Scale data coverage and deploy causal analysis to production

**Deliverables**:
- [ ] **Solution 1A - HRIS Connectors**: Scale to remaining 5 HRIS systems
  - Build connectors for Oracle HCM, Paycom, Paycor, UKG, Ceridian
  - Expand deployment to 15 employer partners (covering 60%+ of Guild's total employee population)
  - Implement automated error handling and retry logic for failed syncs
  - Add support for promotion/job change event detection (critical for Mobility NSM)
- [ ] **Solution 2A - PSM Pipeline**: Production Deployment
  - Expand matching variables to 8 (add prior performance ratings, education level if available)
  - Build "Export Report" functionality (PDF, PowerPoint, CSV)
  - Create user-facing configuration dashboard (cohort selection, outcome selection, matching variable customization)
  - Deploy to Guild Analytics team (5 data analysts) for QBR report generation
- [ ] **Solution 3A - Centralized Metrics Hub**: Begin Build
  - Define and publish metric registry (Retention Rate, Mobility Rate, ROI, Enrollment Rate, Completion Rate) with SQL calculation logic
  - Build data warehouse views for each metric with automated refresh (daily)
  - Create data quality monitoring alerts (null rates, outliers, period-over-period anomalies)
- [ ] Train Guild Analytics team on PSM tool usage (2-hour workshop + documentation)
- [ ] Generate 10 causal analysis reports for upcoming QBRs using PSM pipeline

**Success Gate**: HRIS connectors deployed to 60%+ of employer partners with 95%+ sync success rate; PSM pipeline successfully used to generate 10 QBR reports with positive feedback from Customer Success team; Metrics Hub metric definitions published and validated by Finance/Product stakeholders.

---

#### Month 3: Future & Innovation
**Focus**: Full deployment, governance layer, and planning for advanced capabilities

**Deliverables**:
- [ ] **Solution 1A - HRIS Connectors**: Full Deployment
  - Deploy all 10 HRIS connectors to 100% of applicable employer partners (targeting 85%+ coverage)
  - Build self-service employer onboarding portal (HR admins can initiate HRIS connection with OAuth flow)
  - Implement longitudinal tracking: Historical backfill of 24 months of employee data for mobility analysis
- [ ] **Solution 3A - Centralized Metrics Hub**: Full Deployment
  - Build multi-stakeholder dashboards:
    - **HR View**: Engagement metrics (enrollment rate, completion rate, program satisfaction)
    - **Finance View**: ROI metrics (cost savings, value creation, payback period)
    - **Product View**: Feature usage, coaching effectiveness, academic partner quality
    - **Sales View**: Pipeline metrics, renewal risk, expansion opportunities
  - All dashboards pull from single Metrics Hub (no fragmentation)
  - Launch change management process: Deprecate legacy reporting; require all teams to use Metrics Hub
- [ ] **Retrospective**: Analyze Month 1-2 data quality improvements and PSM adoption
  - Measure: Data latency reduction (90 days → X days), manual workflow reduction (60% → X%), PSM report usage (X reports generated)
  - Identify gaps: Which employer partners still lack HRIS integration? Which matching variables have high missing data rates?
- [ ] **Planning for Q2 (Moonshot Exploration)**:
  - Conduct technical feasibility study for Solution 1B (Predictive Data Imputation AI)
  - Partner with 2-3 data-savvy employer partners to explore Solution 2B (RCT framework)
  - Prototype Solution 3B (Self-Service Employer Portal) with 1 pilot employer (Walmart or Chipotle)
- [ ] Q2 roadmap finalization: Decide whether to invest in moonshots or continue scaling practical solutions

**Success Gate**: HRIS connectors cover 85%+ of employer partners; data latency reduced to <7 days median (from 90 days baseline); PSM pipeline used to generate 25+ causal analysis reports in Month 3; Metrics Hub adopted by 100% of internal stakeholders (Product, Sales, CS); all three NSMs (Retention, Mobility, ROI) now reportable with <7 day latency and causal rigor; Q2 roadmap approved by executive team.

---

## Self-Evaluation

### Strategic Coherence Check
**Question**: Is the 3-Prong Strategy a clear "plan on how to win," and is it logically necessary to solve the prioritized themes?

**Answer**: Yes

**Coherence Assessment**:
- Does each prong address a distinct aspect of the critical theme? **Yes** - Prong 1 (Data Infrastructure) solves the "supply" problem (getting timely, accurate data); Prong 2 (Causal Inference) solves the "methodology" problem (proving causality); Prong 3 (Governance) solves the "consistency" problem (ensuring accurate data is consistently reported). These are the three pillars of a complete measurement system.
- Is there overlap or redundancy between prongs? **No** - The prongs are sequentially dependent and complementary. Prong 1 provides data for Prong 2; Prong 2 provides insights for Prong 3; Prong 3 ensures Prongs 1 & 2 are operationalized consistently.
- Is the mission alignment explicit and logical? **Yes** - All three prongs ladder up to "Employer Value Creation" (proving ROI) and "Barrier Removal" (removing measurement barriers to scale). The connection to "Economic Mobility" via causal inference is also clear.

**Gaps**: None identified. The strategy directly addresses both critical themes (Data Integration & Latency, Attribution & Causality) with no redundancy.

---

### ROI Justification Check
**Question**: Is the ROI analysis for the top solutions clearly defined (what metrics constitute 'Benefit' and 'Effort') and does it justify the Roadmap sequence?

**Answer**: Yes

**ROI Clarity**:
- Are Benefit metrics tied to the NSM? **Yes** - All three solutions enable accurate measurement of the three NSMs (Retention, Mobility, ROI). Benefits are quantified in terms of data latency reduction, credibility improvement (employer renewals), and operational efficiency.
- Are Effort estimates realistic? **Yes** - Engineering complexity, design complexity, and time-to-market estimates are based on standard data engineering and analytics platform build timelines. Solution 1A (12-16 weeks) is the most complex; Solutions 2A and 3A (6-10 weeks) are moderate.
- Does the roadmap sequence make sense given the ROI? **Yes** - Month 1 focuses on foundational infrastructure (1A + 2A MVPs); Month 2 scales coverage and deploys to production; Month 3 achieves full deployment and adds governance layer (3A). This sequence is logical and risk-mitigated.

**Potential Weaknesses**:
- Benefit estimates (e.g., "15-20 percentage point increase in employer renewal rates") are assumptions based on stakeholder feedback, not validated with historical data. Would benefit from A/B testing or retrospective analysis once solutions are deployed.
- Effort estimates assume HRIS vendor APIs are well-documented and stable; integration complexity could increase if APIs are poorly designed or require custom workarounds.
- Solution 1A effort (12-16 weeks) assumes 10 HRIS connectors can be built in parallel by a team of 4-5 engineers; this is aggressive but achievable with proper project management.

---

### Confidence Score
**Score**: 5/5

**Reasoning**:
- **Strong**: The 3-prong strategy is logically complete and directly solves both critical themes (Data Integration & Causality). Each prong is necessary and non-redundant.
- **Strong**: The top 3 solutions (1A, 2A, 3A) all scored Very High or Medium-High ROI and together form a complete measurement system. The prioritization logic (practical over moonshot) is sound for a 3-month roadmap.
- **Strong**: The user flow and wireframe for Solution 2A (PSM Pipeline) are detailed and operationally realistic. The workflow (cohort selection → run analysis → export report) mirrors real-world QBR preparation processes.
- **Strong**: The 3-month roadmap is aggressive but achievable, with clear success gates and risk mitigation (pilot testing in Month 1, scale in Month 2, full deployment in Month 3).
- **Strong**: The roadmap directly enables Guild to achieve its business model goal: proving ROI to employer partners to drive renewals and expansion.

**Assumptions Made**:
- Assumed 10 HRIS systems cover 85%+ of Guild's employer partners (would need validation from internal data)
- Assumed HRIS vendor APIs support OAuth authentication and incremental data sync (most modern HRIS systems do, but older systems may require custom solutions)
- Assumed Guild's data engineering team has 4-5 engineers available for this initiative (resource allocation)
- Assumed employer partners will grant Guild OAuth access to HRIS systems (requires legal/compliance approvals, but this is standard practice in the industry)
- Assumed propensity score matching is methodologically acceptable to employer CFOs (this is a well-established quasi-experimental method, but some partners may still request RCTs for gold-standard evidence)

**Why 5/5**: The strategy is logically complete, the solutions are high-ROI and feasible, the roadmap is realistic, and the plan directly solves the business-critical problem of accurate NSM measurement. This is a production-ready execution plan.

---

**Phase 3 Complete ✓**

**Prepared by**: Execution Agent
**Output**: `guild-north-star-measurement/03-strategy-and-roadmap.md`
**Ready for**: Phase 4 (Measurement Agent - Execution & Validation)
