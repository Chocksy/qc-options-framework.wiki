# Base Monitor Class

The Base class in Base.py serves as the foundation for risk management in the trading system. It provides core functionality for managing positions and implementing risk control measures.

## Parameters

The Base class defines a set of default parameters that can be overridden by child classes:

| Parameter | Default Value | Description |
|-----------|---------------|-------------|
| managePositionFrequency | 1 | The frequency (in minutes) with which each position is managed |
| profitTarget | 0.8 | Profit Target Factor (Multiplier of the premium received/paid when the position was opened) |
| stopLossMultiplier | 1.9 | Stop Loss Multiplier, expressed as a function of the profit target |
| capStopLoss | True | Ensures that the Stop Loss does not exceed the theoretical loss |

## Key Methods

* ManageRisk: Main method for managing risk across all open positions
* checkStopLoss: Checks if a position has hit its stop loss threshold
* checkProfitTarget: Checks if a position has reached its profit target
* checkDitThreshold: Checks if a position has reached its Days in Trade (DIT) threshold
* checkDteThreshold: Checks if a position has reached its Days to Expiration (DTE) threshold
* closePosition: Closes a position based on various criteria

## SPXicMonitor Class

The SPXicMonitor class in SPXicMonitor.py is an example of a monitor class that extends the Base class. It provides specific risk management functionality for SPX iron condor strategies.

Example Implementation ([SPXicMonitor.py](https://github.com/Chocksy/qc-options-framework/blob/main/Monitor/SPXicMonitor.py))

```python
class SPXicMonitor(Base):
    DEFAULT_PARAMETERS = {
        "managePositionFrequency": 1,
        "profitTarget": 1.5,
        "stopLossMultiplier": 1.2,
        "capStopLoss": True,
    }

    def __init__(self, context):
        super().__init__(context)

    def monitorPosition(self, position):
        # Custom monitoring logic for SPX iron condors
        pass

    def shouldClose(self, position):
        # Custom logic to determine if a position should be closed
        return False, None
```