WAN Circuit Dashboard

This project is a simple dashboard built from the circuit snapshot that I exported from my automation project.
The goal was to take the cleaned dataset and create a basic view of circuit status, vendor distribution, and monthly cost.

What I Included

1. Expiration Buckets
I calculated how many days each circuit has until expiration and grouped them into ranges (0–30, 31–60, 61–90, 90+).
Then I built a bar chart to show how many circuits fall into each range.

2. Vendor Distribution
I summarized how many circuits belong to each vendor and created a pie chart that shows the percentage split.

3. Monthly Recurring Cost (MRC) by Vendor
I added sample MRC values and used a SUMIF formula to calculate total monthly cost per vendor.
I then built a pie chart to show vendor spend.

Tools Used

Google Sheets

Basic formulas (COUNTIF, SUMIF, IFERROR)

Bar and pie charts

Purpose

The dashboard gives a quick view of circuit health, vendor mix, and spending.
It’s meant to represent the type of reporting a network analyst or automation engineer would build to support WAN operations.