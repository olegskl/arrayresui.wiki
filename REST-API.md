# REST API

## Assets

Assets (for the moment we consider only stocks) are uniquely identified by the following data: 
- **MIC** -- Market Identification Code like XHEL, XSTO etc. 
- **CCY** -- Currency used to price the asset like EUR, DKK etc.
- **ISIN** -- International Securities Identification Number like AU0000XVGZA3

Also it is convenient to show to the user ticker symbol like NOVO A or NOK1V

Request `GET /assets` returns a JSON of the following form: 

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

## Strategies

Strategies represent trading algorithms and the goal of the simulator is to allow to backtest them on historical data for some assets. 

Every strategy has a unique name, a collection of parameters, an optional description and an optional source code. For the moment parameters may be either of interger type, of floating point type or of boolean type.

Request `GET /strategies` returns a JSON of the following form: 

    {
      "strategy_12": {
        "parameters": {
          "orderSize": {
            "type": "i",
            "value": 1000
          },
          "maxPositionSize": {
            "type": "i",
            "value": 10000
          }
        }
      },
    ....

where keys are strategy names (like `strategy_12`) and values are meta information about strategies. For the moment there is only information about strategy parameters but later it will contain a description string and strategy source code. 

Strategy parameters is a dictionary where keys are parameter names (like `orderSize`) and values are meta information describing parameters: parameter type (`i` for integers, `f` for floating point values and `b` for booleans) and initial parameter value.

In the Web interface there should be a list of available strategies. When a user chooses a strategy a list of parameters for this strategy is rendered as boxes where the user may edit values for these parameters.
 
For the moment the list of strategies is static; later there will be possibility to put new strategies on the server, update them and delete...

## Launching a strategy to backtest

When an asset in question is chosen (that is its MIC, CCY and ISIN are defined), date with historical data and a strategy to backtest is chosen (that is its name and parameter values) the user may launch a simulation

## Backtesting results
