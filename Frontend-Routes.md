## General Structure
```
Root
    App
        NavBar
            SearchBar
        << main content >>
```

## Main Content
Renders after `NavBar`

`/`
```
PortfolioSummary
News
Sidebar
    PortfolioStockIndex
        StockDetail
    WatchlistStockIndex
        StockDetail
```

`/stocks/:stockId`
```
StockSummary
News
Sidebar
    StockBuyForm
    StockSellForm
```
`/login`
```
SessionForm
```

`/signup`
```
SignupForm
FinePrint
FeaturesCarousel
```