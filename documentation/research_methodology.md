# Test Code Alpha — Research Methodology

## 1. Introduction

Test Code Alpha is a quantitative research framework designed to investigate the information contained in intrabar price movements across multiple time resolutions.

The research examines whether the internal structure, sequence, and characteristics of smaller price movements provide additional analytical and predictive information beyond conventional OHLC (Open, High, Low, Close) data.

The central research concept is:

**Riding the ripples, not the waves.**

The methodology follows a structured, evidence-based approach involving data engineering, exploratory analysis, statistical investigation, mathematical modelling, signal processing, machine learning, and rigorous validation.

All hypotheses will be evaluated empirically. No predictive capability or trading profitability will be assumed in advance.

## 2. Research Scope

The initial research will focus on:

- Market: NIFTY 50
- Primary data resolution: One-minute observations
- Aggregation interval: Five-minute candles
- Research approach: Quantitative and statistical analysis
- Initial trading mode: Research and paper trading

The initial objective is to investigate whether information contained within one-minute price sequences can improve the analysis of subsequent five-minute market behaviour.

## 3. Research Objectives

The research will pursue the following objectives:

1. Examine the relationship between one-minute price movements and subsequent five-minute candle behaviour.

2. Investigate whether intrabar price sequences contain information not represented by conventional OHLC data.

3. Analyse candle structure, including body size, upper and lower wicks, and price range.

4. Investigate the statistical properties of intrabar price movements and their residual components.

5. Apply mathematical and signal-processing techniques to estimate underlying price behaviour and identify potentially meaningful patterns.

6. Evaluate Fourier analysis, Kalman filtering, regression, and state-space models as analytical methods.

7. Develop and evaluate machine-learning models using engineered market features.

8. Assess all findings through chronological out-of-sample testing and realistic transaction-cost assumptions.

## 4. Research Principles

The research will follow these principles:

1. All hypotheses must be tested using historical market data.
2. Observed market prices must be distinguished from estimated or model-generated values.
3. Look-ahead bias and data leakage must be avoided.
4. Complex models must be compared against appropriate baseline models.
5. Validation must follow chronological data ordering.
6. Transaction costs and realistic execution assumptions must be incorporated into performance evaluation.
7. Both positive and negative findings must be documented.
8. Statistical significance must be distinguished from practical predictive value.
9. No model will be considered reliable solely on the basis of in-sample performance.
10. No assumption of profitability will be made without rigorous out-of-sample evidence.

## 5. Research Methodology Overview

The investigation will proceed through the following stages:

### Stage 1: Data Engineering

Collection, cleaning, validation, and preparation of one-minute market observations. Construction of five-minute OHLC candles and verification of data integrity.

### Stage 2: Exploratory Data Analysis and Statistical Investigation

Examination of price distributions, volatility, candle characteristics, returns, correlations, and statistical properties across different time resolutions.

### Stage 3: Intrabar Structure and Signal Investigation

Analysis of one-minute price sequences within five-minute candles, including price movement ordering, candle composition, and the relationship between intrabar structure and subsequent market behaviour.

### Stage 4: Mathematical Modelling and Signal Processing

Investigation of mathematical techniques including:

- Fourier analysis and frequency-domain decomposition.
- Kalman filtering and state estimation.
- Regression-based modelling.
- State-space models.
- Signal and residual decomposition.

These methods will be evaluated for their ability to estimate underlying price behaviour, identify structure, and distinguish meaningful information from noise.

### Stage 5: Machine Learning

Development of predictive models using engineered features derived from conventional OHLC data and intrabar observations.

Models will be evaluated against baseline approaches using appropriate chronological validation techniques.

### Stage 6: Signal Fusion

Investigation of whether information from multiple analytical methods can be combined into a coherent signal framework.

The contribution of individual features and models will be evaluated independently before their integration.

### Stage 7: Backtesting and Validation

Evaluation of research findings using historical simulation, walk-forward validation, realistic transaction costs, and paper trading.

Performance, robustness, risk, and limitations will be documented.

## 6. Research Status

Current status: Initial methodology defined.

Research results: Not yet established.

Initial market: NIFTY 50.

Initial data resolution: One-minute observations aggregated into five-minute candles.

Trading approach: Research and paper trading.

All analytical methods and predictive hypotheses remain subject to empirical investigation and validation
