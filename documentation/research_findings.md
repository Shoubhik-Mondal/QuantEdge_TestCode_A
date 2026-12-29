# Research Findings — Test Code Alpha

## 1. Purpose

This document serves as the central record of research findings, experiments, observations, model evaluations, and conclusions produced during the development of Test Code Alpha.

It will maintain a systematic record of the research process and provide traceability between research questions, mathematical methods, experiments, and their outcomes.

This document is intended to evolve as the research progresses.

## 2. Research Status

The project is currently in its foundational research and architecture development stage.

The research hypotheses and mathematical methods have been proposed, but their effectiveness has not yet been established through empirical testing.

No predictive or trading performance claims are made at this stage.

## 3. Research Questions Under Investigation

The initial research will investigate:

1. Whether intrabar price movements contain information not represented by aggregated OHLC candles.
2. Whether the sequence of price movements within a candle influences subsequent market behaviour.
3. Whether one-minute observations provide useful information when compared with five-minute aggregated candles.
4. Whether smaller-scale price movements can help estimate underlying price trajectories.
5. Whether signal-processing methods can identify meaningful structures within market observations.
6. Whether statistical and probabilistic models can explain relationships between intrabar behaviour and subsequent movements.
7. Whether machine learning methods can identify patterns that generalize to unseen observations.
8. Whether combining different modelling approaches provides measurable improvements.

## 4. Research Experiment Register

Each experiment will be documented using a consistent structure.

| Field | Description |
|---|---|
| Experiment ID | Unique experiment identifier |
| Research Question | Question being investigated |
| Hypothesis | Statement being tested |
| Dataset | Data used in the experiment |
| Method | Mathematical or computational method |
| Parameters | Relevant model parameters |
| Evaluation | Testing and validation approach |
| Results | Observed experimental outcomes |
| Conclusion | Interpretation of the results |
| Status | Planned, ongoing, completed, or rejected |

## 5. Mathematical and Statistical Investigations

The following methods are planned for investigation.

### 5.1 Statistical Analysis

Investigate distributions, descriptive statistics, correlations, volatility, statistical relationships, and hypothesis testing.

### 5.2 Fourier Analysis

Investigate frequency-domain representations of market observations and evaluate whether frequency-related structures provide useful information.

### 5.3 Wavelet Analysis

Investigate market behaviour at multiple temporal resolutions using time-frequency analysis.

### 5.4 Regression Analysis

Investigate relationships between explanatory variables, derived features, and subsequent market observations.

### 5.5 State-Space Modelling

Investigate representations of dynamic market systems through hidden states and observable measurements.

### 5.6 Kalman Filtering

Investigate recursive state estimation, noisy observations, trajectory estimation, and potential signal reconstruction.

### 5.7 Stochastic Modelling

Investigate probabilistic representations of market behaviour and uncertainty.

### 5.8 Machine Learning

Evaluate whether computational learning methods can identify useful relationships and patterns in historical observations.

## 6. Intrabar Movement Investigation

A central research area is the internal structure of aggregated market candles.

Investigations may include:

- Number of upward and downward movements.
- Sequence of intrabar price movements.
- High-before-low and low-before-high ordering.
- Candle body and wick relationships.
- Intrabar range and volatility.
- Differences between observed and aggregated price behaviour.
- Potential relationships with subsequent price movements.

Where the available data does not establish the actual sequence of high and low events, the ordering must not be assumed.

## 7. Model Evaluation and Validation

Research methods will be evaluated using appropriate validation procedures.

These may include:

- Baseline comparisons.
- Statistical significance testing.
- In-sample and out-of-sample evaluation.
- Walk-forward validation.
- Sensitivity analysis.
- Parameter stability analysis.
- Transaction-cost evaluation.
- Robustness testing across different market conditions.

Data leakage and look-ahead bias must be avoided.

## 8. Recording Research Outcomes

Findings will be classified into the following categories:

### 8.1 Hypothesis

A proposed explanation or relationship that has not yet been tested.

### 8.2 Observation

A pattern or behaviour identified in the available data.

### 8.3 Experimental Result

An outcome obtained through a documented experiment.

### 8.4 Validated Finding

A result supported by suitable testing and validation.

### 8.5 Inconclusive Finding

A result for which the available evidence is insufficient to support a clear conclusion.

### 8.6 Rejected Hypothesis

A hypothesis that is not supported by the results of the investigation.

## 9. Research Findings Log

New findings will be added below as the project progresses.

| ID | Research Area | Finding | Status |
|---|---|---|---|
| RF-001 | Initial Research | Research questions and methodology established | Documented |
| RF-002 | Mathematical Foundation | Initial mathematical disciplines and methods identified | Documented |
| RF-003 | Market Microstructure | Intrabar movement investigation proposed | Planned |

The entries above describe project preparation, not validated market findings.

## 10. Limitations and Research Integrity

All findings must be interpreted within the limitations of the available data and methodology.

The research will:

1. Distinguish correlation from causation.
2. Avoid treating historical relationships as guaranteed future behaviour.
3. Document data quality limitations.
4. Record unsuccessful experiments.
5. Avoid selecting results solely because they support the original hypothesis.
6. Document model assumptions and parameter choices.
7. Consider realistic transaction costs and execution constraints.
8. Require appropriate validation before making predictive claims.

## 11. Future Development

This document will be updated as new research is conducted.

Future additions may include:

- Experiment reports.
- Statistical analysis results.
- Intrabar movement classifications.
- Fourier and wavelet analysis results.
- Kalman filtering experiments.
- State-space modelling results.
- Machine learning evaluation.
- Signal fusion experiments.
- Backtesting results.
- Research conclusions and limitations.

## 12. Current Project Status

**Project:** Test Code Alpha

**Research focus:** Multi-resolution market microstructure, signal reconstruction, trajectory estimation, and predictive modelling.

**Initial market:** NIFTY 50.

**Initial temporal resolution:** One-minute observations and five-minute aggregated candles.

**Research stage:** Foundational documentation and preparation.

**Empirical findings:** Not yet established.
