README - Oil Market & Event Analysis Dashboard

Overview
This project combines financial market data from Yahoo Finance with oil-related news events extracted from Event Registry to analyze how geopolitical and market events coincide with oil prices and major energy company stock performance.
Data Sources
- Yahoo Finance: Daily prices for Brent (BZ=F), WTI (CL=F), BP, Chevron (CVX), Shell (SHEL), TotalEnergies (TTE), and Exxon Mobil (XOM).
- Event Registry: Oil-related news articles categorized into event types.

Transformations
1. Pivoted Yahoo Finance long-format data into one row per trading date with separate close-price columns for each asset.
2. Carried forward daily percentage returns from Yahoo Finance into asset-specific return columns.
3. Aggregated Event Registry records by date and primary event category.
4. Counted daily events per category and calculated total_events.
5. Left-joined daily event counts with market data using the date field.
6. Filled missing event-category counts with 0 for days without matching events.
7. Renamed event category "Sanctions & Trade Restrictions" to "Sanctions" in the final dataset.

Calculated Fields
- *_close: Daily closing price.
- *_return: Daily percentage return.
- Event category columns: Daily count of articles in each category.
- total_events: Sum of all categorized events for each day.
Final Dataset Columns
date, BP_close, Brent_close, WTI_close, CVX_close, SHEL_close, TTE_close, XOM_close, BP_return, Brent_return, WTI_return, CVX_return, SHEL_return, TTE_return, XOM_return, Market Fundamentals, Military Conflict, OPEC Policy, Price Movement, Sanctions, Shipping Disruption, total_events
