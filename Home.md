```mermaid
flowchart TD
    A["StandardizedUnexpectedEarningsAlgorithm.Initialize()"] --> B["AddUniverseSelection(TopStandardizedUnexpectedEarningsUniverseSelectionModel)"]
    A --> C["AddAlpha(MonthlyLongAlphaModel)"]
    A --> D["AddPortfolioConstruction(EqualWeightingPortfolioConstructionModel)"]
    A --> E["AddRiskManagement(NullRiskManagementModel)"]
    A --> F["AddExecution(ImmediateExecutionModel)"]
    A --> G["Schedule.On(DateRules.MonthStart(), TimeRules.AfterMarketOpen('SPY', 1), set rebalance=True)"]

    H["QCAlgorithm.OnData(Slice data)"] --> I["TopStandardizedUnexpectedEarningsUniverseSelectionModel.FineFilter(fine)"]
    I -->|month changed| J["OnSecuritiesChanged → Liquidate dropped symbols & notify Alpha"]
    J --> K["MonthlyLongAlphaModel.on_securities_changed()"]

    H --> L["MonthlyLongAlphaModel.update(algorithm, data)"]
    L -->|new month| M["Insight.Price(symbol, expiry, Up)"]
    L -->|same month| N["no insights"]

    M --> O["EqualWeightingPortfolioConstructionModel.CreateTargets(insights)"]
    O --> P["ImmediateExecutionModel.Execute(algorithm, targets)"]
    P --> Q["algorithm.MarketOrder(...)"]

    H -->|if rebalance flag| R["Reset rebalance flag in OnData"]
