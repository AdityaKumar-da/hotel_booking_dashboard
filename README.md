[README (1).md](https://github.com/user-attachments/files/30784460/README.1.md)
# Hotel Booking Performance Dashboard

Rebuilt from the original `Dashboard.xlsx` / `hotel_booking_data.xlsx` / `pivot_tables.xlsx`
project. Dataset: the Kaggle "Hotel Booking Demand" dataset (119,390 bookings, 2015–2017).

## What's in `hotel_booking_dashboard.xlsx`

One workbook, three sheets:

- **Dashboard** — 5 KPI cards + 8 charts, all driven by live formulas (nothing hardcoded).
- **Summary** — `COUNTIFS` / `AVERAGEIFS` / `SUMPRODUCT` formulas over `RawData`, computing
  totals *and rates* for every breakdown (guest type, room status, hotel, deposit type,
  market segment, month, lead-time bucket).
- **RawData** — the full 119,390-row dataset, with `name`, `email`, `phone-number`, and
  `credit_card` columns removed, and the `room_staus` header typo fixed to `room_status`.

Everything on the Dashboard sheet recalculates automatically if you edit `RawData` — it's not
a static snapshot.

## What changed from the original

1. **Cancellation rate, not just raw counts.** The original charts showed totals like
   "104,473 vs 14,917 guests," which hides how different those groups' cancellation behavior
   actually is. Every breakdown now shows a `%` rate.
2. **PII removed.** The original `hotel_booking_data.xlsx` had a name, email, phone number,
   and partially-masked card number for every guest. None of that is in this file.
3. **New views the original didn't have:**
   - Cancellation rate by **deposit type** — the standout finding: non-refundable deposits
     cancel at **99.4%**, vs 28.4% for no-deposit bookings.
   - Cancellation rate by **booking lead time** (0–7 days up to 181+ days).
   - Cancellation rate by **market segment**.
   - **Average Daily Rate (ADR) by month** — a revenue view; the original had none.
   - Monthly **bookings vs. cancellations** trend line (side by side, not separate charts).
4. **KPI summary cards** at the top: Total Bookings, Overall Cancellation Rate, Avg Lead Time,
   Avg Daily Rate, Est. Revenue on completed stays.
5. **Consolidated files** — one workbook instead of three (`Dashboard.xlsx`,
   `hotel_booking_data.xlsx`, `pivot_tables.xlsx` all merged/superseded).
6. Fixed the dashboard title typo ("Cancelations" → the new title is
   "Hotel Booking Performance Dashboard," scoped to match what's actually shown).

## One trade-off, on purpose

The original used native Excel **PivotCharts + a slicer** (Arrival Year). This version uses
plain `COUNTIFS`/`AVERAGEIFS` formulas over the full data range instead. That's a deliberate
choice for portability and reliability — pivot caches don't rebuild cleanly outside of
Excel/LibreOffice round-trips, and openpyxl can't safely create new pivot tables. If you want
the slicer-style click-to-filter interactivity back, select the `RawData` range in Excel and
insert a PivotTable/PivotChart from it directly — the cleaned data is right there and ready
for that.

## Known data quality note

Two rows in `adr` are extreme outliers (one negative, one $5,400/night). They weren't removed
or capped — averages reported are on the full data as-is. Worth deciding explicitly whether to
exclude them if you take this further.
