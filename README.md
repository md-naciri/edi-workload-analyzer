# EDI workload analyzer

I wrote this while working on EDI integration projects. We tracked the hours spent per person and per project in Excel, and every month someone had to compare that with how much the project *should* have cost given its type and phase. This script does that comparison.

## What it does

1. Reads the time-tracking export (resource, project, hours submitted)
2. Converts hours to man-days and groups them per resource and project
3. Looks up the expected workload from rules based on the connection type (full EDI connection, semi connection, ...) and the project phase (specs, development, UAT, production, ...)
4. Computes the gap between actual and expected, and writes a summary sheet back to Excel

The rules live in `config/rules.py`, so they can be adjusted without touching the code.

## Structure

```
config/rules.py        expected workload per connection type and phase
core/excel_handler.py  read Excel, pivot tables, write results
core/data_processor.py validation and calculations
main.py                entry point
```

## Stack

Python, pandas, openpyxl.

## Usage

```bash
pip install pandas openpyxl
python main.py
```
