# 🔍 Lookalike Company Finder (Slack + Clay)

AI-powered system to discover and enrich **lookalike companies directly from Slack**, reducing manual prospect research by 90%.

---

## 📊 Workflow Overview

![Workflow](https://raw.githubusercontent.com/parvez-revops/lookalike-company-finder/main/lookalike-workflow.png.png)

---

## ⚙️ How It Works

1. **Slack Trigger**

   * SDR/AE enters a company domain in Slack

2. **Formatter (Zapier)**

   * Cleans and structures the domain input

3. **Clay Lookup**

   * Checks if the company already exists

4. **Conditional Logic (Paths)**

**🟢 Path A — Record Found**

* Fetches 10 similar companies from Clay
* Sends results directly via Slack DM

**🟠 Path B — Record Not Found**

* Creates a new record in Clay
* Enriches company using Ocean.io
* Returns lookalike companies via Slack DM

---

## 🤖 Key Capabilities

* Instant lookalike company discovery
* AI-powered enrichment via Clay + Ocean.io
* Smart duplicate detection logic
* Private Slack delivery (no channel clutter)
* End-to-end automation with zero manual effort

---

## 📈 Impact

* ⚡ 90% reduction in research time
* 🎯 High-quality prospect targeting
* 🔁 Real-time enrichment and validation
* ✅ Error-free data handling

---

## 🛠 Tech Stack

Slack · Clay · Zapier (Formatter, Paths, Delay) · Ocean.io API

---
