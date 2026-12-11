# B2B Sales and Lead MIS Dashboard

An Excel-based MIS project designed for a B2B sales and operations environment.

## Project objective

This dashboard converts daily lead data into a clear MIS report for tracking sales pipeline, follow-ups, team performance, targets, and data quality.

## Dashboard preview

![B2B MIS Dashboard](screenshots/dashboard-preview.png)

## Key features

- Automated KPI dashboard
- Total leads, won deals, win rate, pipeline value, and won value
- Monthly lead and sales performance reporting
- Lead stage-wise pipeline analysis
- Team target versus actual performance
- Follow-up due tracking
- Data-quality checks for missing mandatory information
- Excel dropdown controls for Lead Source, Owner, Industry, and Stage
- Formula-driven charts and reports

## Workbook structure

### Dashboard

The main reporting sheet. It shows KPIs, monthly performance, stage-wise pipeline value, team performance, and charts.

### Lead Data

The raw lead register. Yellow cells are editable input fields. Formula-based columns identify pending activity and missing information.

### Team Targets

Tracks individual team lead targets, actual leads, won deals, win rate, pipeline value, and target status.

### Data Quality

Checks the dataset before reporting, including missing mandatory fields, duplicate Lead IDs, overdue follow-ups, and old activities.

## Excel skills demonstrated

- `COUNTIF` and `COUNTIFS`
- `SUMIF` and `SUMIFS`
- `IF` and `IFERROR`
- Data validation dropdowns
- Conditional formatting
- Chart creation
- Dashboard reporting
- Data cleaning and accuracy checks

## How to use

1. Open the `Lead Data` sheet.
2. Update or add lead records in the yellow input cells.
3. Use dropdowns to select valid values.
4. Check the `Data Quality` sheet for errors or missing entries.
5. View the refreshed KPIs, reports, and charts in the `Dashboard` sheet.

## Note

All records in this project are sample data created for portfolio and interview demonstration purposes. No real company data is included.
