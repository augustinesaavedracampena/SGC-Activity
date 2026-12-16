# Sintang Grains Cooperative (SGC) Prototype

## How to run
Open `index.html` in any modern browser (double-click it). No install, no server, no backend.

Login (demo only): username or email `admin` (or `admin@sgc.coop`), password `admin123`.

## Screens
1. **Records Clerk**: type a farmer name or ID (arrow keys + Enter to pick), grain, kg; delivery history search, and **Undo last delivery** to fix a wrong entry (blocked if the grain is already reserved by a confirmed order).
2. **Manager Dashboard**: KPIs, 7-day deliveries chart, stock share, stock per grain, search by farmer or buyer name, Monthly Report, top farmers, latest deliveries, confirmed buyer orders.
3. **Buyer Orders**: stock check, blocks overbooking, printable receipt, order history.

## Printing
Open `index.html` in a normal browser tab. **Print Receipt** (Buyer Orders) and **Print Report** (Manager Dashboard) open the print dialog, where you can also save as PDF.

## Data
No database server. Data is kept in the browser's `localStorage` (keys `sgc7_d`, `sgc7_o`, `sgc7_f`) and starts with sample data: 1,000 farmers (F0001 to F1000), 60 deliveries, 6 orders.
Stock = total deliveries minus confirmed orders. To reset, clear the site's localStorage.

## Files
- `index.html`: the whole app (HTML, CSS, and JavaScript in one file).

https://github.com/augustinesaavedracampena/SGC_Prototype.git
