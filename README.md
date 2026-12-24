# Solar Sales & Lead Operations MIS (Excel)

## Business problem
A rooftop-solar sales team needs a simple MIS to understand lead conversion, source quality, sales-rep performance and follow-up ageing.

## Dataset and transparency
- 1,500 synthetic lead records, created for this portfolio case study.
- This is NOT employer data and must not be represented as actual Kampa Infra results.
- Period: 1 Jan 2025–31 Dec 2025.
- Fields include lead source, state, sales rep, system size, lead stage, follow-up count, days since last contact and booked value.

## Results from this simulated dataset
- Leads: **1,500**
- Converted leads: **370**
- Conversion rate: **24.7%**
- Booked value: **₹82,105,862**
- Average system size on converted leads: **4.62 kW**
- Open leads: **784**
- Stale open leads (>14 days since contact): **527**

These figures are reproducible from the included CSV. They are simulated practice results, not real business performance.

## Excel work performed
- Structured the raw data as an Excel table with filters.
- Built KPI summary and source, monthly and sales-rep summaries.
- Added a lead-age bucket to support follow-up prioritisation.
- Added a source-volume chart.

## Business recommendations to test
1. Review source-level conversion rate and shift effort only after checking lead volume and cost per lead.
2. Create a daily stale-lead queue for open leads with more than 14 days since last contact.
3. Compare rep conversion rates alongside lead allocation and lead source mix; avoid ranking reps without adjusting for mix.
4. Track conversion rate and booked kW together so volume and system-size mix are both visible.

## Interview explanation
"I built a simulated rooftop-solar lead MIS to practise the kind of reporting used in sales operations. I started with lead-level data, defined conversion and stale-lead rules, created KPI and trend summaries in Excel, and translated the results into follow-up actions. The dataset is synthetic, so I clearly label the numbers as practice findings."

## Files
- `Solar_Lead_Operations_MIS.xlsx` — workbook with KPI summary, source analysis, monthly trend, rep performance and raw data.
- `solar_leads_synthetic.csv` — source data used in the workbook.
