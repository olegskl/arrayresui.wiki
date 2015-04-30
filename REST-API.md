# REST API
[Assets](https://github.com/olegskl/arrayresui/wiki/..-Assets)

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
