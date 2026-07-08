# A Self-Calibrating Framework for Resource-Wasting Anomaly Detection at the Edge: Simulation and Empirical Testbed Evaluation


This repository contains a sanitized, fully anonymized, and time-shifted sample of the web access log dataset used in the evaluation of **GreenIT**, a framework for sustainable, edge-based anomaly detection and mitigation.

Due to non-disclosure and research authorization agreements with the participating academic institution, the raw production network logs cannot be made publicly available in their entirety. This 300-row sample dataset is provided to facilitate peer review, allow replication of the log parsing schema, and demonstrate the input data structure processed by the forecasting models (TFT, iTransformer, ARIMA, LSTM, and Isolation Forest) and the Benchmarking Utility Metric (BUM).

---

## Dataset File: `sample_anonymized_log.csv`

The dataset is formatted in standard CSV format, parsed from Nginx/Apache Combined Log Format.

### Schema Specification

| Column Name | Data Type | Description | Anonymization Treatment |
|---|---|---|---|
| `ip_address` | String | Client IP address | Mapped to private subnets (e.g., `10.0.1.x`) preserving uniqueness mapping. |
| `timestamp` | String | Request timestamp (`YYYY-MM-DD HH:MM:SS`) | Shifted chronologically (+10 days forward) to mask exact operation dates. |
| `method` | String | HTTP Request method (e.g., `GET`, `POST`) | Untreated (original value). |
| `url` | String | Requested resource path | Untreated (original value). |
| `http_version` | String | HTTP Protocol version (e.g., `HTTP/1.1`) | Untreated (original value). |
| `status_code` | Integer | HTTP response status code (e.g., `200`, `404`, `500`) | Untreated (original value). |
| `bytes_sent` | Integer | Response body size in bytes | Untreated (original value). |
| `referrer` | String | Referrer URL header | Domain names masked (e.g., replaced with `dangky.example.edu.vn`). |
| `user_agent` | String | Browser user agent string | Untreated (original value). |

---

## Getting Started

You can load and inspect the dataset using standard Python data analysis tools:

```python
import pandas as pd

# Load the sample dataset
df = pd.read_csv("sample_anonymized_log.csv")

# Display basic info and the first few rows
print(df.info())
print(df.head())
```

---

## Citation & Academic Use

If you use this dataset or find the GreenIT framework useful in your research, please cite our primary manuscript:

```bibtex
@article{sangmn2026greenit,
  title={A Self-Calibrating Framework for Resource-Wasting Anomaly Detection at the Edge: Simulation and Empirical Testbed Evaluation},
  author={Sang, M. N. and colleagues},
  journal={Under Review},
  year={2026}
}
```

---

## License

This sample dataset is distributed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. You are free to share and adapt the material for any purpose, even commercially, provided appropriate credit is given.
