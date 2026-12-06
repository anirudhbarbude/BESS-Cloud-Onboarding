# BESS-Cloud-Onboarding


rid-Scale Battery (BESS) Cloud Onboarding, Digital Twin and Data Cleaning Pipelines

This repository contains two hands-on data engineering and analytics notebooks built around real-world Battery Energy Storage System (BESS) workflows:

01_bess_digital_twin_onboarding.ipynb - Simulates connecting a new 10 MWh German battery storage park to a cloud analytics platform, running automated sensor quality checks, building a relational Digital Twin (Site -> Inverter -> Rack), and detecting early cell voltage imbalance.

02_bess_multi_vendor_data_cleaning.ipynb - Harmonizes messy operational exports from two different battery vendors (mixed kW/MW and Fahrenheit/Celsius units, European vs. UTC timestamps, duplicate rows, text error codes, and sensor dropouts) onto a clean, unified 15-minute timeline.

KEY BATTERY AND ENERGY TERMS USED IN THIS PROJECT

Before diving into the code, here is what the domain terms in these notebooks mean in practice:

BESS (Battery Energy Storage System): A large, container-sized rechargeable battery connected to the electrical grid to store excess solar or wind power and discharge it when demand is high.

BMS (Battery Management System): The onboard controller inside every battery rack that monitors cell voltages, currents, and temperatures every few seconds to keep the system safe.

PCS (Power Conversion System / Inverter): The hardware that converts Direct Current (DC) electricity stored inside the battery racks into Alternating Current (AC) electricity for the power grid (and vice versa).

Asset Hierarchy (Site -> PCS -> Rack -> Cell): The physical family tree of a battery park. Cells sit inside modules, modules stack into racks, racks connect to an inverter (PCS), and multiple inverters make up a site.

Digital Twin: A virtual software model of a physical battery site that links live sensor measurements with the battery's hardware specifications (chemistry, rated capacity, number of cells).

SoC (State of Charge): How full the battery is right now (0% = empty, 100% = completely charged).

SoH (State of Health): How much capacity the battery still holds compared to when it was brand new (100% = new, 80% = standard end-of-life threshold).

C-Rate: How fast a battery is charged or discharged relative to its rated capacity (1.0C empties the entire battery in 1 hour; 0.5C takes 2 hours).

Cell Voltage Spread (Delta V): The difference (in millivolts) between the highest-voltage cell and lowest-voltage cell in a rack. A growing spread is an early warning sign of a weak, aging, or overheating cell.

Telemetry: Automated sensor measurements streamed continuously from a battery site in the field to the cloud.

HOW PROJECT 1 WORKS: BESS DIGITAL TWIN ONBOARDING AND DATA QUALITY

When a new battery storage site goes online, raw sensor feeds cannot go straight into analytics models because hardware glitches and inconsistent vendor tags will cause false alarms. This notebook walks through the four-stage onboarding workflow:

Step 1: Raw Cloud Telemetry Ingestion

Simulates 7 days of 5-minute operational packets arriving from a 4-rack LFP battery site (ALFELD_SITE1) in Germany.

Injects four realistic field sensor defects into the raw stream to test the pipeline:

Packet Dropouts (RACK_01): 12 missing timestamps caused by a temporary network drop.

Frozen Sensor (RACK_02): A stuck temperature sensor repeating 24.15 C for 2.5 hours straight.

CAN-Bus Bit Spike: A communication glitch sending 65,535 mV for a single cell.

Out-of-Bounds SoC: Corrupted battery percentage readings (-15% and 145%).

Step 2: Automated Data Quality (DQ) Gatekeeper

Runs rule-based validation checks before any data enters the database:

Physical Range Check: Flags cell voltages outside 2000 to 4200 mV, SoC outside 0 to 100%, and temperatures outside -20 C to 75 C.

Stuck Sensor Detection: Computes a 30-minute rolling standard deviation on rack temperature to flag sensors with zero variance.

Time Continuity Check: Calculates timestamp deltas to detect missing 5-minute intervals.

Outputs a Rack-Level Data Quality Scorecard showing completeness percentage and exact defect counts per rack.

Step 3: Building the Relational Digital Twin (SQLite)

Filters out quarantined sensor errors and loads the clean data into a two-table relational schema:

dim_bess_digital_twin: Stores the physical hierarchy (Site -> PCS_01/PCS_02 -> RACK_01..04) and nameplate specs (LFP_280Ah, 240 cells in series, 2.5 MWh per rack).

fact_clean_telemetry: Standardizes raw vendor tags (kW to MW, mV to V) and calculates derived metrics including C-rate and Cell Voltage Spread (v_cell_spread_mv).

Step 4: Safety Diagnostics and Visual Report

Runs a SQL diagnostic query joining the asset hierarchy with clean telemetry.

Key Finding: Automatically isolates a developing cell imbalance warning on RACK_03 (under PCS_02), where cell voltage spread repeatedly breaches the 60 mV balancing threshold while the other three racks remain healthy (12 to 28 mV).

HOW PROJECT 2 WORKS: MULTI-VENDOR TELEMETRY HARMONIZATION

Energy operators frequently manage sites built by different hardware manufacturers, each exporting logs in incompatible formats. This notebook demonstrates how to clean and merge two conflicting vendor datasets into one standardized fleet table:

Step 1: Ingesting Conflicting Raw Vendor Exports

Vendor A (Germany): Logs every 5 minutes, uses European timestamps (DD.MM.YYYY HH:MM), power in kW, decimal SoC (0.0 to 1.0), messy site strings ("  de_munich_01 "), duplicate rows, and a 999,999 kW power spike.

Vendor B (Texas, USA): Logs every 10 minutes, uses ISO UTC timestamps, power in MW, percentage SoC (0 to 100%), temperature in Fahrenheit, and text error strings ("SENSOR_ERR") mixed inside numeric columns.

Step 2: Cleaning, Unit Conversion and Time-Series Alignment (Pandas)

Schema and String Standardization: Maps vendor-specific column names to a unified schema (timestamp, site_id, power_mw, soc_pct, temp_c) and cleans whitespace and casing.

Type Coercion and Outlier Removal: Converts "SENSOR_ERR" strings to NaN, strips physical power spikes (> 10 MW), and removes duplicate timestamps.

Unit Standardization: Converts kW to MW, decimal SoC to %, and Fahrenheit to Celsius.

Resampling and Interpolation: Aligns both the 5-minute and 10-minute streams onto a uniform 15-minute grid and fills sensor gaps using linear interpolation.

Step 3: Unified Fleet Aggregation and Comparison

Merges both cleaned sites and generates an operational summary table alongside aligned active power and cell temperature plots.

TECH STACK AND HOW TO RUN

Language: Python 3

Libraries: pandas, numpy, sqlite3, matplotlib

Environment: Runs cleanly in Jupyter Notebook, JupyterLite (Pyodide), Google Colab, or Kaggle with zero external database setup required.
