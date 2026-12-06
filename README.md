# ACEUSDT 1-Minute Historical Kline Dataset

An institutional-grade, open-source archive of cleaned, standardized, and validated **1-minute intraday historical kline data** for **ACEUSDT** (Binance Spot).

---

## 📊 Dataset Specifications
- **Symbol:** `ACEUSDT`
- **Market:** Binance Spot
- **Timeframe:** 1 Minute (`1m`)
- **Total Months:** `37` months
- **Total Candles:** `1,557,720` 1-minute candles
- **Historical Range:** `2023-12-18 06:00:00` to `2026-12-05 23:59:00` (UTC)
- **Schema:** `timestamp, datetime_utc, open, high, low, close, volume, quote_volume, trade_count, taker_buy_volume, taker_buy_quote_volume`

---

## 🏛️ Directory Hierarchy
```text
ACEUSDT-Historical-Data/
├── README.md
└── 1m/
    └── <YYYY>/
        └── <MM>/
            └── ACEUSDT_1m_<YYYY-MM>.csv
```

---

## ⚡ 1-Line Pandas Stream Loader
Load any month directly from GitHub's raw CDN without cloning the repository:

```python
import pandas as pd

url = "https://raw.githubusercontent.com/parshant231234-eng/ACEUSDT-Historical-Data/main/1m/2026/12/ACEUSDT_1m_2026-12.csv"
df = pd.read_csv(url)
print(df.head())
```
