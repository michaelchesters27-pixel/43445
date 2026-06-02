# XAUUSD Smart Entry Finder V1.5 — Gold Build

This build keeps the existing XAUUSD Smart Money Machine scanner and adds a low-noise Smart Entry Finder execution layer on top of it.

## Included

### New in V1.5

- Smart Entry Finder card at the top of the dashboard
- Uses the existing Smart Money Machine data from Supabase
- Produces one clear trade idea or NO TRADE
- Targets liquidity levels plotted by the Smart Money Machine
- Uses locked supply/demand zones plus CHoCH/BOS retest levels for entry logic
- Shows Entry / Stop / TP / RR / status
- Trade idea card flashes while an idea is live
- Alarm sound can be enabled in-browser and continues until the idea triggers, expires, is cancelled, becomes invalid, or passes

## Existing machine data

- M1 / M5 / M15 / M30 / H1 / H4 multi-timeframe agreement
- M5 trader verdict
- Closed-candle decision logic
- Locked M5 Trading Zones To Plot
- Live Smart Money Zone Book
- Liquidity sweep detection
- BOS / CHoCH structure read
- Institutional confidence score
- Tradable Smart Money Target logic
- M5 decision price and live reference price separation
- Historical zone performance tracking
- Server-side Netlify scanning so it works with the laptop closed

## Gold-specific tuning

The BTC version used BTC-sized dollar floors. This XAUUSD build uses smaller gold-specific defaults:

- `XAU_SYMBOL` default: `XAU/USD`
- `XAU_MIN_TARGET_ROOM` default: `3`
- `XAU_ZONE_BUFFER` default: `1.5`
- `XAU_ZONE_ATR_FLOOR` default: `2.5`
- `XAU_ZONE_BUCKET` default: `5`

You can adjust these in Netlify environment variables later.

## Deploy

Netlify build settings:

Build command:
`npm run build`

Publish directory:
`.`

Functions directory:
`netlify/functions`

Environment variables needed:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`
- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `TWELVE_DATA_API_KEY`

Optional:

- `XAU_SYMBOL` — default is `XAU/USD`
- `XAU_MIN_TARGET_ROOM` — default is `3`
- `XAU_ZONE_BUFFER` — default is `1.5`

## Supabase

Run:

`supabase/schema.sql`

This creates separate XAUUSD tables:

- `xau_smart_money_scans`
- `xau_smart_money_zones`
- `xau_smart_money_zone_performance`
- `xau_smart_money_trading_zones`

So it will not mix with the BTC machine tables.
