# Collection Analysis: Collection & Financial Risk Intelligence Dashboard

A Power BI project for Morshedy Group, a real estate developer that sells units through installment plans. It turns eight raw project sheets into one reconciled view of sales, invoices, collections and bank exposure, delivered as **two versions of the same report**: a full 35-page report and a 7-page "Short Story" report.

Graduation project, Route Data Analysis track.

---

## 1. Business problem

Collections data lived in eight separate project workbooks with Arabic labels, mixed text-and-amount installment cells and summary rows inside the data. Finance could not compare delinquency, bank exposure and project risk side by side.

The question: how much was invoiced, how much was collected, and who still owes it?

## 2. Mission and objectives

- Reconcile every project to its control totals.
- Classify each installment as PAID, DUE - NOT PAID or NOT DUE.
- Measure issued, collected and outstanding invoices, and the collection rate.
- Compare OLD vs NEW collections around a selected cutoff date.
- Show cash vs bank exposure, by project and by bank.
- Let users drill from portfolio KPIs down to a single project.

## 3. Two versions of the same report

Both versions use the same data model, the same measures and the same numbers. They differ in design and depth.

| | Full report | Short Story |
|---|---|---|
| Pages | 35 | 7 |
| Built for | Analysts who want to drill down | Fast answers to "where is the money stuck?" |
| Visuals | Native Power BI visuals | HTML Content visual with DAX-generated HTML, SVG and CSS |
| Navigation | Buttons and page navigation | Buttons and bookmarks |
| Look | Dark navy and gold, page background images | Animated welcome page, isometric project scenes |

## 4. Data

| Item | Detail |
|---|---|
| Projects | 8 |
| Customer contracts | 3,088 |
| Installment records | 21,616 (3,088 contracts x 7 installments) |
| Adopted units | 73,943 |
| Total invoiced | 13.88bn |

The dataset was provided as part of the training program. Customer names and ID numbers in it are fictional.

## 5. Ingestion and transformation (Power Query)

1. Append the 8 project sheets (21 columns each) and promote headers.
2. Split the 3 control rows per sheet (Summary Total, Paid Installments, Remaining Installments) into a Control_Totals table (24 rows).
3. Unpivot Installments 1 to 7 into Fact_Installments.
4. Parse each installment cell into a state and an amount.
5. Map Arabic bank names to standard English names through a Bank_Map table, and separate Cash from financing banks.
6. Add Dim_Project (with project photos) and Dim_Date.

## 6. Data model

Dim_Project to Customers to Fact_Installments, plus Dim_Project to Control_Totals and Dim_Date to Customers. A disconnected DateSlicer table drives the OLD / NEW cutoff.

## 7. Key DAX measures

| Measure | Definition |
|---|---|
| # Sold | Distinct customer rows, control rows excluded |
| Sold % | Sold divided by fixed project units |
| Project Completion % | Average POC |
| Issued Invoices | Installments that are PAID or DUE - NOT PAID |
| Collected Invoices | Installments that are PAID |
| Outstanding Invoices | Issued minus Collected |
| Collection Rate | Collected divided by Issued invoices (count-based) |
| Outstanding % | Outstanding divided by Issued invoices |
| Invoiced Amount | Collected Amount plus Outstanding Amount |
| OLD / NEW | Records before the selected start date vs inside the selected range |

## 8. Report structure

### Full report (35 pages)

| Pages | Content |
|---|---|
| Home (1) | Central menu to the global views and all eight projects |
| Global Summary (1) | One row per project, with bank and cash outstanding |
| Collection By Date (1) | Period slicer, OLD vs NEW comparison |
| Project pages (32) | 8 projects x 4 pages: Overall, Cash, Bank, Bank-wise |

Every analytical page has a Home button, a Project Completion % indicator and a No of Units card. Project pages share one template with a dynamic project identity panel (photo, name, units, sold %, completion %, totals).

### Short Story report (7 pages)

| Page | Content |
|---|---|
| Welcome | Animated construction-site scene (HTML and CSS) with a button into the report |
| Projects | All 8 projects as isometric scenes that fill with each project's sold % |
| Global Summary | Completion, sold, collected, outstanding, and bank vs cash outstanding |
| Collection By Date | Period slicer, OLD vs NEW collected and outstanding |
| Overall / Cash / Bank | One project page, switched by a project selector, with an "installment journey": collection rate and open balance at each of the 7 installments |

How it is built:

- Each page is one HTML Content visual fed by a DAX measure that returns HTML and SVG, so every ring, bar and scene is live and reacts to filters.
- Animation uses CSS keyframes and SVG animation. No images and no JavaScript.
- Project selection uses bookmarks. The Cash and Bank pages are the Overall page with a Customers[BankType] page filter.

## 9. Key insights

- 89.9% of 13,622 issued invoices are collected; 791.0M is still outstanding (10.1% of invoices).
- P4 holds the largest open balance (175.3M). P6 has the lowest rate among mature installments (86.2%). P7 is only 2.1% collected on 628 invoices.
- Skyline Katamya carries the biggest balance (198.0M, 25% of the portfolio). Lake Front 6 (73.9%) and Zahra North Coast (69.3%) have the lowest collection rates.
- Cash customers are about 22% of customers but 34% of the outstanding balance.
- Banque Misr and National Bank of Egypt hold 58% of bank-financed outstanding.
- Only 4.2% of adopted units are sold.

## 10. Recommendations

1. Focus collection calls on P4 and P6.
2. Prioritize Skyline's cash book (122.9M, 46% of cash exposure).
3. Agree payment calendars with Banque Misr and NBE.
4. Review Lake Front 6 and Zahra delinquency.
5. Read P7 by invoice age before calling it delinquent.
6. Close the sales gap in Zahra (0.08% sold) and Degla Palms (1.2%).

## Tools

Power BI, Power Query (M), DAX, HTML Content visual, SVG and CSS.

## Author

Rahma Osama
