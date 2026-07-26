# 📊 AI-Powered Telecom Competitive Intelligence Platform

> An end-to-end AI automation workflow that transforms telecom news into executive-level business intelligence reports using **n8n**, **GPT-5-mini**, and **Google News RSS**.

---

# Overview

Telecom operators operate in a highly competitive environment where strategic decisions depend on timely information about competitors, market trends, regulatory changes, cybersecurity incidents, emerging technologies, and customer behavior.

Monitoring these signals manually is time-consuming and often results in fragmented information.

This project automates the entire competitive intelligence process—from collecting market news to delivering an executive-ready management report directly by email.

The workflow demonstrates how Large Language Models (LLMs) can be integrated into business intelligence processes to support faster and more informed decision-making.

---

# Business Problem

Market intelligence teams typically spend significant time:

* Searching multiple news sources
* Filtering irrelevant information
* Separating rumors from official announcements
* Assessing business impact
* Preparing management reports
* Emailing decision makers

The process is repetitive and difficult to scale.

---

# Solution

This project automates the complete workflow.

Instead of manually preparing reports every day, the workflow:

* Collects news automatically
* Cleans and classifies articles
* Performs AI-powered competitive analysis
* Identifies business risks and opportunities
* Generates a structured executive report
* Sends the report automatically by email

---

# Key Features

## Automated News Collection

Collects live news from Google News RSS feeds covering:

* Irancell
* Hamrah-e Aval (MCI)
* Rightel
* Iranian Telecom Market

---

## Intelligent Classification

Each article is automatically classified as:

* Official Announcement
* Market Signal

This improves report reliability before AI analysis begins.

---

## AI Competitive Intelligence

GPT-5-mini acts as a Senior Competitive Intelligence Analyst and evaluates:

* Executive Summary
* Business Impact
* Risk Assessment
* Market Signals
* Revenue Opportunities
* Technology Opportunities
* Customer Opportunities
* Competitor Analysis
* Recommended Actions

---

## Executive HTML Report

The workflow generates a clean HTML management report containing:

* Executive Summary
* Risk Matrix
* Key News
* Market Signals
* Business Opportunities
* Competitor Analysis
* Immediate Actions
* Mid-term Recommendations

The report is delivered automatically through Gmail.

---

# System Architecture

```
                 User Request
                       │
                       ▼
                n8n Form Trigger
                       │
                       ▼
         Google News RSS Collection
     ┌──────────┬──────────┬──────────┐
     │          │          │          │
 Irancell     MCI      Rightel   Market News
     └──────────┴──────────┴──────────┘
                       │
                       ▼
               Merge News Sources
                       │
                       ▼
      JavaScript Data Cleaning & Classification
                       │
                       ▼
          GPT-5-mini Competitive Analysis
                       │
                       ▼
           Executive HTML Report Generator
                       │
                       ▼
                 Gmail Email Delivery
```

---

# Workflow

images/workflow.png
images/n8n_workflow_diagram.png

```
images/workflow.png
```

---

# Sample Report

images/report1.png
images/report2.png
images/report3.png
images/report4.png
images/report5.png

```
images/report.png
```

---

# Technologies

| Area                | Technology      |
| ------------------- | --------------- |
| Workflow Automation | n8n             |
| AI                  | GPT-5-mini      |
| LLM Framework       | LangChain       |
| Programming         | JavaScript      |
| News Source         | Google News RSS |
| Email               | Gmail API       |
| HTML                | Custom Template |

---

# Technical Highlights

* Multi-source RSS aggregation
* AI-powered market intelligence
* Automated risk assessment
* HTML report generation
* Gmail API integration
* Prompt engineering
* JavaScript preprocessing
* Business-oriented output

---

# Potential Business Applications

Although this project is demonstrated using the Iranian telecom market, the architecture can be adapted for:

* Banking
* Insurance
* Retail
* Healthcare
* Manufacturing
* Energy
* Financial Markets
* Cybersecurity Intelligence

Only the RSS sources and prompts need to change.

---

# Future Improvements

* Slack Integration
* Microsoft Teams Integration
* Telegram Bot
* Power BI Dashboard
* Historical Trend Analysis
* PostgreSQL Storage
* Vector Database
* RAG Integration
* Sentiment Analysis
* Confidence Score per News Article
* AI Agent Memory
* Scheduled Daily Reports

---

# Skills Demonstrated

* AI Automation
* Business Intelligence
* Competitive Intelligence
* Workflow Automation
* Prompt Engineering
* LLM Integration
* JavaScript
* n8n
* LangChain
* HTML Reporting
* API Integration
* Decision Support Systems

---

# Repository Structure

```
├── workflow/
│   └── telecom-intelligence-workflow.json
│
├── images/
│   ├── architecture.png
│   ├── workflow.png
│   └── report.png
│
├── README.md
│
└── LICENSE
```

---

# Disclaimer

This project is intended for educational and portfolio purposes.

The generated reports are based on publicly available news sources and AI analysis.

News classified as "Market Signals" should be independently verified before being used for business or operational decisions.

---

# Author

**Behnam Shayan**

Data Analyst | AI Automation | Business Intelligence

LinkedIn:
https://www.linkedin.com/in/behnam-shayan-49b2612ba/

GitHub:
https://github.com/pybehnamshayan
