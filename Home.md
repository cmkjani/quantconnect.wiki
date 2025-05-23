```mermaid
flowchart TD
  I1[StandardizedUnexpectedEarningsAlgorithm.Initialize()] --> U1[AddUniverseSelection(TopStandardizedUnexpectedEarningsUniverseSelectionModel)]
  I1 --> A1[AddAlpha(MonthlyLongAlphaModel)]
  I1 --> P1[AddPortfolioConstruction(EqualWeightingPortfolioConstructionModel)]
  I1 --> R1[AddRiskManagement(NullRiskManagementModel)]
  I1 --> E1[AddExecution(ImmediateExecutionModel)]
  I1 --> S1[Schedule.On(DateRules.MonthStart(), TimeRules.AfterMarketOpen("SPY", 1), set rebalance=True)]

  D1[QCAlgorithm.OnData(Slice data)] --> U2[TopStandardizedUnexpectedEarningsUniverseSelectionModel.FineFilter(fine)]
  U2 -->|month changed| U3[OnSecuritiesChanged → Liquidate dropped symbols & notify Alpha]
  U3 --> AC[MonthlyLongAlphaModel.on_securities_changed()]

  D1 --> A2[MonthlyLongAlphaModel.update(algorithm, data)]
  A2 -->|new month| G1[Insight.Price(symbol, expiry, Up)]
  A2 -->|same month| G2[no insights]

  G1 --> PC1[EqualWeightingPortfolioConstructionModel.CreateTargets(insights)]
  PC1 --> EX1[ImmediateExecutionModel.Execute(algorithm, targets)]
  EX1 --> O1[algorithm.MarketOrder(...)]

  D1 -->|if rebalance flag| S2[Reset rebalance flag in OnData]
```