![The DCA Compass — preview](assets/preview.png)

![Vintage banner](assets/banner.jpg)

# The DCA Compass

**Live:** https://thebullbrew.github.io/crypto-dca-compass/

*Blockchain buying, timed honestly — dollar-cost averaging against a lump sum across the road the price actually took, with a fee charged on every single buy.*

## What it does

A compass for anyone drip-buying a blockchain asset. Enter the total budget, the DCA period, the start and end prices, the shape of the road between them (steady, crash-and-recover, bull-then-bust, or sideways chop), and the exchange fees. The tool runs both roads on the same dollars, charges the percentage and fixed fee on every monthly buy, and stamps one of its seals: **DCA WINS**, **LUMP WINS**, **DEAD HEAT**, or **FEES DECIDE IT**. Four sample windows shaped like real historical patterns are built in.

On the sample defaults — $12,000 over 12 months into a crash-and-recover road from $60,000 down to $36,000 — DCA averages $30,321 a unit against the lump sum's $60,367, and finishes ahead by $7,091, even after paying $11 more in fees for splitting the buys.

## The method

- Both roads spend the same budget. The lump sum buys once at the first price; DCA buys in equal monthly slices along a price path bent by the road you chose, exact at both endpoints.
- Every buy — monthly or single — pays the percentage fee plus the fixed fee, so the true cost of splitting the buys is priced, not waved away.
- Both piles are valued at the same finishing price. A sensitivity table re-runs the finish at half to triple the end price, and the break-even reading shows the end price above which a DCA unit edge actually covers its extra fees — or states plainly when no finish rescues it.

## Fine print

Demo calculator. Sample and user-entered figures only — no wallet connects, no keys, no funds, no asset is endorsed or rated, and nothing here is a price prediction. The sample windows are illustrative paths, not live prices or a chart of any specific coin. Not financial advice.

## Run it

Open `docs/index.html` in any browser, or serve the `docs/` folder with any static host. Installable as a PWA; works offline after the first visit.
