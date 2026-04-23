# MLOps Signal Pipeline

A production-style OHLCV signal processing pipeline that computes SMA/EMA-based trading signals from historical price data and outputs structured metrics.

---

## Project Structure

```
mltask/
├── run.py            # Main pipeline script
├── config.yaml       # Configuration file
├── requirements.txt  # Pinned dependencies
├── Dockerfile        # Container definition
├── data.csv          # Generated OHLCV dataset (10,000 rows)
├── metrics.json      # Output metrics (generated on run)
└── run.log           # Structured log file (generated on run)
```

---

## Dataset

`data.csv` contains 10,000 business days of synthetic OHLCV data starting from 2000-01-03, generated with `numpy` seed 42 across four market regime phases:

| Phase | Rows | Regime | Drift (mu) | Volatility (sigma) |
|---|---|---|---|---|
| 1 | 0–2499 | Bull | +0.0003 | 0.012 |
| 2 | 2500–4999 | Sideways | +0.00005 | 0.022 |
| 3 | 5000–7499 | Bear | −0.0002 | 0.028 |
| 4 | 7500–9999 | Recovery | +0.0004 | 0.014 |

Additional features:
- End-of-quarter volatility clusters (every 63rd row, sigma × 1.8 for 5 rows)
- 15 random spike events (volume × 6, price ±4%)
- One outlier at row 3000 (+18% single-day move)
- Realistic intraday open/high/low derived from close

---

## Configuration

`config.yaml`:
```yaml
seed: 42
window: 5
version: "v1"
```

| Field | Type | Description |
|---|---|---|
| `seed` | int | NumPy random seed |
| `window` | int > 1 | Rolling window size for SMA/EMA |
| `version` | string | Pipeline version tag |

---

## Usage

### Install dependencies
```bash
pip install -r requirements.txt
```

### Run the pipeline
```bash
python run.py --input data.csv --config config.yaml --output metrics.json --log-file run.log
```

### Arguments

| Argument | Description |
|---|---|
| `--input` | Path to OHLCV CSV file |
| `--config` | Path to YAML config file |
| `--output` | Path to write metrics JSON |
| `--log-file` | Path to write structured logs |

---

## Output

### Success (`metrics.json`)
```json
{
  "version": "v1",
  "rows_processed": 9996,
  "metric": "signal_rate",
  "value": 0.4987,
  "latency_ms": 46,
  "seed": 42,
  "status": "success",
  "ema_signal_rate": 0.4972,
  "signal_crossovers": 2782,
  "signal_quality": "noisy",
  "above_mean_streak_max": 26,
  "sma_vs_ema_agreement_rate": 0.9325
}
```

### Error (`metrics.json`)
```json
{
  "version": "v1",
  "status": "error",
  "error_message": "Data file not found: missing.csv"
}
```

The metrics file is always written — even on failure.

### Log format (`run.log`)
```
2026-04-23T16:53:19 | INFO  | Config loaded: seed=42, version=v1, window=5
2026-04-23T16:53:19 | INFO  | Data loaded: 10000 rows, ...
2026-04-23T16:53:19 | INFO  | Window=5: starting computation
2026-04-23T16:53:19 | INFO  | Window=5: done | rows=9996, crossovers=2782, sma_signal_rate=0.4987
2026-04-23T16:53:19 | INFO  | Metrics written to metrics.json
2026-04-23T16:53:19 | INFO  | Finished in 46 ms
```

---

## Metrics Explained

| Field | Description |
|---|---|
| `rows_processed` | Rows used after excluding leading NaNs (first `window-1` rows) |
| `value` / `sma_signal_rate` | Fraction of rows where close > SMA (signal = 1) |
| `ema_signal_rate` | Fraction of rows where close > EMA |
| `signal_crossovers` | Number of times the SMA signal flips (0→1 or 1→0) |
| `signal_quality` | `smooth` if crossovers < 300, else `noisy` |
| `above_mean_streak_max` | Longest consecutive run of SMA signal = 1 |
| `sma_vs_ema_agreement_rate` | Fraction of rows where SMA and EMA signals agree |

---

## Error Handling

| Failure | Behavior |
|---|---|
| Config file not found | Logs error, writes error JSON, exits 1 |
| Missing required config key | Logs which key, writes error JSON, exits 1 |
| Invalid window value (non-int or ≤ 1) | Logs error, writes error JSON, exits 1 |
| Data file not found | Logs error, writes error JSON, exits 1 |
| Empty or unparseable CSV | Logs error, writes error JSON, exits 1 |
| Missing `close` column | Logs error, writes error JSON, exits 1 |
| Window ≥ total rows | Logs error, writes error JSON, exits 1 |
| Any unexpected exception | Caught and logged cleanly — no raw tracebacks |

---

## Docker

### Build
```bash
docker build -t mlops-task .
```

### Run
```bash
docker run --rm mlops-task
```

The container runs the pipeline with default arguments as defined in the `CMD` of the Dockerfile.

---

## Dependencies

| Package | Version |
|---|---|
| numpy | 1.26.4 |
| pandas | 2.2.2 |
| pyyaml | 6.0.1 |
