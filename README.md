# SentinelOps: Cybersecurity Incident Monitoring Dashboard

A 3-page Power BI dashboard that analyses cybersecurity incidents: which attacks happen most, which cost the most, and how fast the team responds.

> **Note:** The data is synthetic and was created for learning. It does not describe real incidents.

## Dashboard pages

| Page | What it shows |
|---|---|
| Command Center | Total incidents, block rate, critical incidents, loss, monthly trend, severity, attack types and source countries |
| Threat Analysis | Weekday and hour heatmap, loss breakdown, attack categories by month, cost against frequency |
| Response & SLA | Detection time, resolution time, SLA achievement and analyst performance |

## Key findings

- Ransomware caused about 44% of total loss, although it was the least frequent attack.
- Total loss was ₹25.08 crore across 6,000 incidents.
- Detection at night (10 pm to 6 am) was about 2.5 times slower.
- October had the most incidents.
- SLA achievement was 75.9% against a 90% target.

## Recommendations

- Add night-shift alerting to reduce detection time.
- Prioritise ransomware protection and backups.
- Run phishing awareness training before October.

## Data model

A star schema with `FactIncidents` linked to `DimDate`, `DimAttack`, `DimAsset` and `DimAnalyst`.

## Tools and skills

Power BI Desktop, Power Query, DAX, data modelling, conditional formatting, decomposition tree and page navigation.

## Files

| File | Purpose |
|---|---|
| `SentinelOps_Cyber_Data.xlsx` | Dataset |
| `SentinelOps_Theme.json` | Dashboard theme |
| `Background_*.png` | Page backgrounds |
| `SentinelOps.pbix` | Power BI report |

## How to open

1. Download the repository.
2. Open `SentinelOps.pbix` in Power BI Desktop.
3. If the data does not refresh, go to **Transform data > Data source settings** and select the Excel file from your folder.
