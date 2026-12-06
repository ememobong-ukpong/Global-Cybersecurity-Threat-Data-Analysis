# Global Cybersecurity Threat Dataset Analysis (2015–2024)

<img width="2720" height="1536" alt="Canva - download" src="https://github.com/user-attachments/assets/0449f592-8001-4d47-a007-8f7127f4ab1b" />

**A Data Analysis with Excel Project**

An exploratory data analysis of 3,000 recorded incidents from a global cybersecurity dataset, examining attack trends, financial and user impact, geographic and industry exposure, security vulnerabilities, and incident resolution time.

**Project Status:** Excel analysis completed | Power BI dashboard completed

---

## Project Overview

This project was completed as part of a **Data Analysis with Excel** class. It applies fundamental data analysis techniques to a dataset containing global cybersecurity incident records from 2015 to 2024.

The project focuses on using data to identify patterns, examine relationships between variables, compare categories and communicate findings that support informed decision-making.

### Project Objectives

- Prepare and organise raw data for analysis.
- Perform exploratory data analysis to understand the dataset.
- Examine trends in cyberattack incidents over time.
- Analyse financial losses and affected-user records.
- Compare incidents across countries, attack types and industries.
- Examine security vulnerability patterns.
- Investigate the relationship between categorical variables and incident resolution time.
- Communicate findings through charts, summary tables and an interactive Power BI dashboard.

### Skills Demonstrated

- Data Cleaning and Preparation
- Exploratory Data Analysis (EDA)
- Data Manipulation and Transformation
- Excel Formulas and Functions
- PivotTables and PivotCharts
- Data Visualisation and Dashboard Design
- Categorical Data Encoding (One-Hot Encoding)
- Pearson Correlation Analysis
- Data Interpretation and Communication
- Business Insight Generation

### Tools and Techniques

**Primary tool**
- Microsoft Excel

**Additional tool**
- Microsoft Power BI

**Analysis techniques**
- Data preparation and cleaning
- Exploratory Data Analysis (EDA)
- Excel functions and formulas
- PivotTables and PivotCharts
- Data visualisation (Excel Dashboard and Power BI)
- Categorical data transformation (One-Hot Encoding)
- Pearson Correlation Analysis

---

## Dataset

**Dataset:** [Global Cybersecurity Threats Dataset – Kaggle](https://www.kaggle.com/datasets/abdulrahmankhalil1/global-cybersecurity-threats)

**Period:** 2015–2024

**Number of records:** 3,000

The dataset contains information about cyberattack incidents, including their recorded countries, years, attack types, target industries, financial losses, affected-user records, attack sources, security vulnerabilities, defence mechanisms and incident resolution times.

### Financial Data Preparation

The original financial-loss variable was expressed in millions of US dollars. An additional column, `Financial Loss`, was created by multiplying the original values by 1,000,000 to obtain actual monetary figures.

This additional column was used for the financial analysis.

---

## Business Questions

The analysis was guided by six business questions:

1. How did the number of cyberattack incidents change between 2015 and 2024?
2. How did financial losses and affected-user records change between 2015 and 2024?
3. Which countries and attack types recorded the highest numbers of cyberattacks and financial losses?
4. Which industries were most affected by cyberattacks and their financial consequences?
5. Which security vulnerabilities were most common and associated with the highest financial losses?
6. How do defence mechanisms and attack types relate to incident resolution time?

---

## Project Methodology

The project followed these stages:

1. **Data Preparation:** Organising the raw dataset, reviewing the variables and preparing the working dataset for analysis.
2. **Exploratory Data Analysis:** Examining distributions, trends, patterns and unusual observations relevant to the six business questions.
3. **Data Analysis:** Applying Excel formulas, summary calculations and PivotTables to investigate the selected business questions.
4. **Data Transformation:** Converting categorical variables into binary numerical indicators to support correlation analysis for Business Question 6.
5. **Data Visualisation:** Creating charts to communicate findings and comparisons.
6. **Dashboard Development:** Using both Microsoft Excel and Microsoft Power BI to create dashboards that present the analysis and communicate the findings.

---

## Analysis 

This section presents the exploratory data analysis tables and correlation matrix generated during the project. The tables summarise the findings across the six business questions, while the correlation matrix shows the relationships between the encoded categorical variables and incident resolution time.

### 1. Attack Count by Year

The table shows the annual distribution of recorded cyberattack incidents between 2015 and 2024.

| S/N | Year | Number of Incidents |
|---:|---:|---:|
| 1 | 2015 | 277 |
| 2 | 2016 | 285 |
| 3 | 2017 | 319 |
| 4 | 2018 | 310 |
| 5 | 2019 | 263 |
| 6 | 2020 | 315 |
| 7 | 2021 | 299 |
| 8 | 2022 | 318 |
| 9 | 2023 | 315 |
| 10 | 2024 | 299 |
| | **Grand Total** | **3,000** |

### 2. Annual Financial and User Impact

This table compares the total financial losses and affected-user records associated with cyberattacks across the ten-year period.

| S/N | Year | Total Financial Loss (US$) | Number of Affected Users |
|---:|---:|---:|---:|
| 1 | 2015 | 14,510,210,000 | 141,293,170 |
| 2 | 2016 | 13,947,260,000 | 144,034,584 |
| 3 | 2017 | 16,261,680,000 | 161,807,880 |
| 4 | 2018 | 14,720,480,000 | 151,774,954 |
| 5 | 2019 | 13,134,690,000 | 130,212,928 |
| 6 | 2020 | 15,767,950,000 | 159,036,761 |
| 7 | 2021 | 15,873,410,000 | 155,241,999 |
| 8 | 2022 | 15,870,860,000 | 163,263,160 |
| 9 | 2023 | 15,958,080,000 | 154,305,656 |
| 10 | 2024 | 15,434,290,000 | 153,081,317 |
| | **Grand Total** | **151,478,910,000** | **1,514,052,409** |

### 3. Attack Distribution by Country

The table compares the number of recorded incidents and associated financial losses across the ten countries.

| S/N | Country | Number of Incidents | Financial Loss (US$) |
|---:|---|---:|---:|
| 1 | China | 281 | 13,714,470,000 |
| 2 | India | 308 | 14,566,120,000 |
| 3 | Russia | 295 | 14,734,730,000 |
| 4 | USA | 287 | 14,812,120,000 |
| 5 | France | 305 | 14,972,280,000 |
| 6 | Japan | 305 | 15,197,340,000 |
| 7 | Australia | 297 | 15,403,000,000 |
| 8 | Brazil | 310 | 15,782,620,000 |
| 9 | Germany | 291 | 15,793,240,000 |
| 10 | UK | 321 | 16,502,990,000 |

### 4. Attack Distribution by Attack Type

The table compares the occurrence and financial impact of the six recorded attack types.

| S/N | Attack Type | Number of Incidents | Financial Loss (US$) |
|---:|---|---:|---:|
| 1 | DDoS | 531 | 27,630,920,000 |
| 2 | Phishing | 529 | 26,693,290,000 |
| 3 | SQL Injection | 503 | 25,156,560,000 |
| 4 | Ransomware | 493 | 24,479,320,000 |
| 5 | Malware | 485 | 23,967,950,000 |
| 6 | Man-in-the-Middle | 459 | 23,550,870,000 |

### 5. Industry Impact

The table examines cyberattack occurrences and associated financial losses across the seven target industries.

| S/N | Target Industry | Number of Incidents | Financial Impact (US$) |
|---:|---|---:|---:|
| 1 | Banking | 445 | 22,772,390,000 |
| 2 | Education | 419 | 20,071,430,000 |
| 3 | Government | 403 | 21,205,330,000 |
| 4 | Healthcare | 429 | 21,041,290,000 |
| 5 | IT | 478 | 24,809,830,000 |
| 6 | Retail | 423 | 21,119,550,000 |
| 7 | Telecommunications | 403 | 20,459,090,000 |

### 6. Security Vulnerability Analysis

The table presents the occurrence and financial impact associated with the four recorded security vulnerability categories.

| S/N | Vulnerability Type | Number of Occurrences | Financial Impact (US$) |
|---:|---|---:|---:|
| 1 | Social Engineering | 747 | 38,026,540,000 |
| 2 | Unpatched Software | 738 | 37,024,430,000 |
| 3 | Weak Passwords | 730 | 36,879,400,000 |
| 4 | Zero-Day | 785 | 39,548,540,000 |

### 7. Incident Resolution Time by Defence Mechanism

The table presents the total recorded incident resolution hours associated with each defence mechanism.

| S/N | Defence Mechanism | Total Resolution Time (Hours) |
|---:|---|---:|
| 1 | Antivirus | 22,968 |
| 2 | VPN | 22,561 |
| 3 | Encryption | 21,661 |
| 4 | AI-Based Detection | 21,345 |
| 5 | Firewall | 20,893 |

### 8. Incident Resolution Time by Attack Type

The table presents the total recorded incident resolution hours associated with each attack type.

| S/N | Attack Type | Total Resolution Time (Hours) |
|---:|---|---:|
| 1 | Man-in-the-Middle | 16,924 |
| 2 | Malware | 17,981 |
| 3 | Ransomware | 18,011 |
| 4 | SQL Injection | 18,564 |
| 5 | DDoS | 18,950 |
| 6 | Phishing | 18,998 |

**Note:** These two resolution-time tables show total hours, not average resolution time. Their totals should not be used alone to determine which defence mechanism or attack type is fastest to resolve.

### 9. Overall Dataset Summary

| Metric | Result |
|---|---:|
| Total Cyberattacks | 3,000 |
| Total Financial Loss | US$151,478,910,000 |
| Total Affected-User Records | 1,514,052,409 |
| Average Incident Resolution Time | 36.476 hours |

*Note: Affected-user figures represent the sum of recorded affected-user instances and do not necessarily represent unique individuals.*

### 10. Correlation Analysis

For Business Question 6, the categorical variables `Defense Mechanism Used` and `Attack Type` were transformed into binary numerical indicators (0 and 1) using One-Hot Encoding.

Pearson correlation analysis was then performed to examine the relationships between the encoded categories and `Incident Resolution Time (in Hours)`.

The resulting matrix is presented below. Values have been rounded to four decimal places. The matrix is symmetric; the upper-triangle values mirror the corresponding lower-triangle values.

| Variable | Resolution Time | AI Detection | Antivirus | Encryption | Firewall | VPN | DDoS | Malware | Man-in-the-Middle | Phishing | Ransomware | SQL Injection |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Resolution Time** | 1.0000 | 0.0033 | 0.0024 | 0.0027 | -0.0182 | 0.0096 | -0.0178 | 0.0128 | 0.0082 | -0.0127 | 0.0012 | 0.0094 |
| **AI Detection** | 0.0033 | 1.0000 | -0.2527 | -0.2435 | -0.2417 | -0.2486 | 0.0217 | 0.0177 | -0.0098 | -0.0239 | 0.0027 | -0.0085 |
| **Antivirus** | 0.0024 | -0.2527 | 1.0000 | -0.2551 | -0.2532 | -0.2605 | -0.0175 | 0.0211 | -0.0207 | 0.0006 | -0.0004 | 0.0169 |
| **Encryption** | 0.0027 | -0.2435 | -0.2551 | 1.0000 | -0.2440 | -0.2510 | -0.0281 | -0.0221 | 0.0103 | 0.0365 | -0.0142 | 0.0174 |
| **Firewall** | -0.0182 | -0.2417 | -0.2532 | -0.2440 | 1.0000 | -0.2492 | -0.0012 | 0.0101 | 0.0386 | -0.0224 | 0.0042 | -0.0272 |
| **VPN** | 0.0096 | -0.2486 | -0.2605 | -0.2510 | -0.2492 | 1.0000 | 0.0253 | -0.0268 | -0.0175 | 0.0089 | 0.0077 | 0.0009 |
| **DDoS** | -0.0178 | 0.0217 | -0.0175 | -0.0281 | -0.0012 | 0.0253 | 1.0000 | -0.2037 | -0.1971 | -0.2146 | -0.2057 | -0.2081 |
| **Malware** | 0.0128 | 0.0177 | 0.0211 | -0.0221 | 0.0101 | -0.0268 | -0.2037 | 1.0000 | -0.1866 | -0.2032 | -0.1947 | -0.1971 |
| **Man-in-the-Middle** | 0.0082 | -0.0098 | -0.0207 | 0.0103 | 0.0386 | -0.0175 | -0.1971 | -0.1866 | 1.0000 | -0.1967 | -0.1885 | -0.1908 |
| **Phishing** | -0.0127 | -0.0239 | 0.0006 | 0.0365 | -0.0224 | 0.0089 | -0.2146 | -0.2032 | -0.1967 | 1.0000 | -0.2052 | -0.2077 |
| **Ransomware** | 0.0012 | 0.0027 | -0.0004 | -0.0142 | 0.0042 | 0.0077 | -0.2057 | -0.1947 | -0.1885 | -0.2052 | 1.0000 | -0.1990 |
| **SQL Injection** | 0.0094 | -0.0085 | 0.0169 | 0.0174 | -0.0272 | 0.0009 | -0.2081 | -0.1971 | -0.1908 | -0.2077 | -0.1990 | 1.0000 |

#### Correlation Between Defence Mechanisms and Incident Resolution Time

| Defence Mechanism | Correlation (r) | Interpretation |
|---|---:|---|
| AI-based Detection | 0.0033 | Negligible positive relationship |
| Antivirus | 0.0024 | Negligible positive relationship |
| Encryption | 0.0027 | Negligible positive relationship |
| Firewall | -0.0182 | Negligible negative relationship |
| VPN | 0.0096 | Negligible positive relationship |

#### Correlation Between Attack Types and Incident Resolution Time

| Attack Type | Correlation (r) | Interpretation |
|---|---:|---|
| DDoS | -0.0178 | Negligible negative relationship |
| Malware | 0.0128 | Negligible positive relationship |
| Man-in-the-Middle | 0.0082 | Negligible positive relationship |
| Phishing | -0.0127 | Negligible negative relationship |
| Ransomware | 0.0012 | Negligible positive relationship |
| SQL Injection | 0.0094 | Negligible positive relationship |

**Correlation Analysis Observation:** All 11 correlations between the encoded categories and incident resolution time are extremely close to zero, indicating negligible linear relationships. This suggests that the defence mechanism used and attack type recorded have very weak individual associations with incident resolution time in the dataset.

*Note: Correlation indicates association and does not establish causation. The negative correlations between different binary category indicators reflect the mutually exclusive nature of the encoded categories.*

---

## Key Findings

The analysis identified variations in cyberattack frequency, financial losses and affected-user records throughout the ten-year period. It also identified differences in incident distribution across countries, attack types, industries and vulnerability categories.

Among the key findings:

- 2017 recorded the highest annual attack count, with 319 incidents.
- 2022 recorded the highest annual affected-user total, at approximately 163.26 million records.
- Total recorded financial losses amounted to approximately US$151.48 billion.
- The UK recorded the highest country-level incident count, with 321 incidents.
- DDoS was the most frequently recorded attack type, with 531 incidents.
- The IT industry recorded the highest number of incidents, with 478.
- Zero-day vulnerabilities recorded the highest occurrence, with 785 incidents.
- Correlation analysis revealed negligible relationships between the encoded defence mechanisms, attack types and incident resolution time.

---


## Project Limitations

- The findings represent the records contained in the selected dataset and may not represent all global cybersecurity incidents.
- Affected-user totals represent recorded instances, not necessarily unique individuals.
- Correlation indicates association and does not establish causation.
- The available variables may not capture every factor influencing financial losses or incident resolution time.

---

## Learning Outcomes

This project provided practical experience in:

- Preparing and organising datasets in Excel.
- Applying Excel formulas to solve analytical questions.
- Using PivotTables to summarise and compare data.
- Performing exploratory data analysis.
- Transforming categorical variables for statistical analysis.
- Interpreting correlation coefficients.
- Developing data visualisations.
- Communicating analytical findings in a structured manner.

---

## Author

**Mary Ememobong, Ukpong**

GitHub: [My GitHub Profile](https://github.com/ememobong-ukpong)

---

## Dataset Acknowledgement

The dataset used in this analysis was obtained from Kaggle:

[Global Cybersecurity Threats Dataset](https://www.kaggle.com/datasets/abdulrahmankhalil1/global-cybersecurity-threats)
