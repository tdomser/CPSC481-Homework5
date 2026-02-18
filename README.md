# Dataset Description
The dataset contains financial market data related to options and futures activity around the S&P 500 and E-mini S&P. Each row shows a snapshot of market conditions at a percise time.

There is Time-series data
- Timestamps (down to fractions of a second)
- Shows rapid market changes during trading

Market microstructure data
- Bid/Ask information
- Order book activity
- MBO depth levels (Market by order)

Options analytics
- Strike prices for SPX options
- Time till expiration

Underlying asset prices
- Current ES futures price
- SPX index price

The datashows market liquidty dynamics, options positioning relative to the index, microstructure behavior near specific strikes and potential signals of market pressure.

I may choose to visualize the data using time-series dashboards, heatmaps, and scatterplots.
Time-series dashboards may include price vs time, delta vs time or liquidity metrics over time.
Heatmaps may include strike price vs time showing activity and order book depth across different levels.
Scatter plots may include a relationship between liquidity signals and price movement and then options like Greeks vs price changes.

The project will support interactive exploration like zooming and planning through time ranges.
It may also include filtering by strike price, optioin type or liquidity levels.
Hover tooltips to inspect precise values.
Selectable metrics to compare different indicators.
Playback controls to observe the market evolution over time.