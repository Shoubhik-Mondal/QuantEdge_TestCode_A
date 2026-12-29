 Data Dictionary — Test Code Alpha

## 1. Purpose

This document defines the structure, meaning, and intended use of datasets within Test Code Alpha.

The data dictionary will help maintain consistency in data collection, processing, feature engineering, mathematical modelling, and analysis.

The definitions in this document are initial specifications. They will be updated when actual data sources and dataset schemas are finalized.

## 2. Initial Data Scope

The initial research focuses on NIFTY 50 market observations.

- Primary observation frequency: One minute.
- Aggregated observation frequency: Five minutes.
- Primary research objective: Investigate intrabar price behaviour and multi-resolution market information.

## 3. Market Data Fields

The following fields represent the proposed structure of the initial OHLCV market dataset.

| Field | Description | Proposed Data Type |
|---|---|---|
| Timestamp | Date and time associated with the market observation | DATETIME |
| Symbol | Financial instrument or index identifier | VARCHAR |
| Open | Opening price for the observation interval | DECIMAL |
| High | Highest recorded price during the interval | DECIMAL |
| Low | Lowest recorded price during the interval | DECIMAL |
| Close | Closing price for the observation interval | DECIMAL |
| Volume | Trading volume, where available | BIGINT |
| Timeframe | Observation interval, such as one minute or five minutes | VARCHAR |

The actual fields and data types will depend on the selected data provider.

## 4. Data Categories

### 4.1 Raw Data

Original market observations obtained from the selected data source.

Raw data should be preserved without overwriting the original records.

### 4.2 Processed Data

Data that has undergone cleaning, validation, transformation, or aggregation.

Examples include:

- Corrected timestamp formats.
- Validated OHLC values.
- Missing-data treatment.
- One-minute to five-minute aggregation.

### 4.3 External Data

Additional datasets that may support research.

Potential examples include:

- Market index information.
- Economic indicators.
- Relevant financial market reference data.
- Other supplementary datasets.

## 5. Derived Research Variables

The following variables may be calculated from the original market observations.

| Variable | Description |
|---|---|
| Candle Body | Absolute difference between opening and closing prices |
| Candle Range | Difference between high and low prices |
| Upper Wick | Difference between the high and the greater of open and close |
| Lower Wick | Difference between the lower of open and close and the low |
| Returns | Percentage or logarithmic change in price |
| Volatility | A measure of price variation |
| Direction | Classification of upward, downward, or unchanged movement |
| Intrabar Sequence | Recorded or inferred ordering of price movements within an interval |

Derived variables must be distinguished from original market observations.

## 6. Data Quality and Validation

The following checks will be considered during data preparation:

1. Timestamp validity and chronological ordering.
2. Duplicate observation detection.
3. Missing values.
4. Invalid or inconsistent price values.
5. OHLC consistency.
6. Volume validity, where volume is available.
7. Market session and trading-calendar consistency.
8. Consistency between original and aggregated observations.

For standard OHLC observations, the following relationships should hold:

- High must be greater than or equal to Open.
- High must be greater than or equal to Close.
- Low must be less than or equal to Open.
- Low must be less than or equal to Close.
- High must be greater than or equal to Low.

## 7. Data Management Principles

- Preserve original raw datasets.
- Maintain separate raw and processed data directories.
- Document data sources and collection dates.
- Record transformations and aggregation procedures.
- Avoid overwriting original observations.
- Maintain consistent field names and data types.
- Document assumptions and limitations.
- Protect against look-ahead bias and data leakage.

