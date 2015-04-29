# REST API

## Assets

Assets (for the moment we consider only stocks) are uniquely identified by the following data: 
- **MIC** -- Market Identification Code like XHEL, XSTO etc. 
- **CCY** -- Currency used to price the asset like EUR, DKK etc.
- **ISIN** -- International Securities Identification Number like AU0000XVGZA3

Also it is convenient to show to the user ticker symbol like NOVO A or NOK1V

Request GET /assets returns a JSON of the following form: 

    {
      "MIC1": {
        "CCY0": {
          "ISIN0": {
            "ticker": "Ticker_0",
            "availableDates": ["05-27", "05-07", "05-12"]
          }
        }
      },
      "MIC0": {
        "CCY1": {
          "ISIN1": {
            "ticker": "Ticker_1",
            "availableDates": ["05-27", "05-07", "05-12"]
          }
        }
      },
    ....

It tells that for market `MIC1` there are following assets priced in currency `CCY0`: `ISIN0` which have ticker `Ticker_0`. For this asset historical data is available for following dates: `05-27`, `05-07` and `05-12`. 

In the Web interface it would be reasonable to have four list boxes: 
1. A list of available markets: `MIC0`, `MIC1` etc
2. When a market is chosen the second list contains a list of available currencies for it like `CCY1`
3. When a market and a currency for it are chosen, the user may choose an asset where a strategy is to backtested. It is better to render there ticker symbols like `Ticker_0`.
4. When an asset is completely defined, the forth list contains dates with available historical data



