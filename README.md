# Retail Trader Performance Insights (Power BI)

A custom, professional-grade Power BI dashboard built to solve a specific problem for active market speculators and retail investors: tracking strategy performance and sector exposure without getting lost in disorganized spreadsheets. 

Instead of relying on basic, cluttered charts, this tracking engine uses an optimized, high-fidelity dark theme built specifically for long tracking hours. It handles key retail analytics like multi-asset metrics, conditional performance alerting, and strategy win-rate evaluation.

---

## 📊 Dashboard Breakdowns & Features

### 1. Capital Evolution & Strategy Tracking

This view isolates how capital grows over time alongside strict strategy metrics, making it easy to see which trading styles are actually making money.

* **Core Performance Engine:** Centralizes multi-date metrics to surface an overall Net Trading Performance of **$77.39K** and a cumulative Strategic Market Win Rate of **61.67%**.
* **Capital Growth Matrix:** A responsive time-series area/line plot tracking equity curve behavior and drawdown cycles over a continuous timeline.
* **Setup Win-Rate Analytics:** Features a clear operational matrix breakdown analyzing performance by specific strategy types:
  * **Breakout Setups** and **Support/Resistance** models are mapped to reveal highly profitable positive returns.
  * **Moving Average** setups are explicitly isolated with a distinct red conditional format, flashing an immediate alert that this specific strategy is currently running at an operational net loss.

---

### 2. Sector Allocation & Investment Weights

To protect margins and manage risk, this view breaks down active market exposure across structural industry sectors.

* **Sector Weighting Donut Engine:** Displays a high-level percentage split of capital across active positions (including **33.41%**, **26.74%**, **24.62%**, and **15.23%** allocations) to ensure a single sector doesn't over-leverage the portfolio.
* **Multi-Sector Concentration Tree:** A visual matrix categorization mapping exact deployment footprints across major industries:
  * **Defense**
  * **Banking**
  * **Energy**
  * **Metals**

---

## 🛠️ Data Architecture & Toolkit

* **BI Platform:** Power BI Desktop
* **Data Modeling:** Modeled using clean star schema architecture to maintain responsive filtering across strategy datasets.
* **Design & Layout:** Custom UI/UX canvas switches, localized currency formatting (supporting both $ metrics and ₹ strategy values), and integrated navigation buttons for frictionless page swapping.

---

## 🚀 How to Interact with the Project

1. **Visual Review:** Scroll through the embedded page layouts above to review the application design and user interface layout.
2. **Deep Dive:** Download the provided `.pbix` project file from this repository and open it locally in Power BI Desktop to inspect the underlying relational metrics, filters, and conditional formatting rules.
