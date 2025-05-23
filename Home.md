```mermaid
flowchart TD
    subgraph Init["Algorithm Initialization"]
        I1[StandardizedUnexpectedEarningsAlgorithm.Initialize()] 
        I1 --> U1[AddUniverseSelection(TopStandardizedUnexpectedEarningsUniverseSelectionModel)]
        I1 --> A1[AddAlpha(MonthlyLongAlphaModel)]
        I1 --> P1[AddPortfolioConstruction(EqualWeightingPortfolioConstructionModel)]
        I1 --> R1[AddRiskManagement(NullRiskManagementModel)]
        I1 --> E1[AddExecution(ImmediateExecutionModel)]
        I1 --> S1[Schedule.On(DateRules.MonthStart(), TimeRules.AfterMarketOpen("SPY",1), lambda: set `rebalance = True`)]
    end

    subgraph DataLoop["Per–Slice / Per–Bar Loop"]
        D1[QCAlgorithm.OnData(Slice data)] 

        %% Universe Selection
        D1 --> U2[TopStandardizedUnexpectedEarningsUniverseSelectionModel.FineFilter(fine)]
        U2 -->|if month changed| U3[Universe changes → SecurityChanges `changes`]
        U3 --> Q1[StandardizedUnexpectedEarningsAlgorithm.OnSecuritiesChanged(changes)]
        Q1 --> LQ[Liquidate removed positions: `Liquidate(symbol)`]
        Q1 --> AC[MonthlyLongAlphaModel.on_securities_changed(algorithm, changes)]

        %% Alpha Generation
        D1 --> A2[MonthlyLongAlphaModel.update(algorithm, data)]
        A2 --> M1{`data.Time.month != self._month`?}
        M1 -- Yes --> G1[Generate Up-insights:<br/>`Insight.Price(symbol, expiry, InsightDirection.Up)`]
        M1 -- No  --> G2[Return `[]`]

        %% Portfolio & Orders
        G1 --> PC1[EqualWeightingPortfolioConstructionModel.CreateTargets(algorithm, insights)]
        PC1 --> RM1[NullRiskManagementModel.ManageRisk (no changes)]
        RM1 --> EX1[ImmediateExecutionModel.Execute(algorithm, targets)]
        EX1 --> O1[algorithm.MarketOrder(...) → Orders placed]

        %% Reset rebalance flag
        D1 -->|if scheduled| S2[StandardizedUnexpectedEarningsAlgorithm.OnData resets `rebalance = False`]
    end

    style Init fill:#f9f,stroke:#333,stroke-width:1px
    style DataLoop fill:#ff9,stroke:#333,stroke-width:1px
```