# US After-Hours Volume vs Float

A Streamlit screener that answers one question: **which US stocks traded an unusual share of their float after the bell?**

It compares after-hours volume with each company's float and ranks the results, so genuinely unusual activity stands out from the usual megacap noise.

![Python](https://img.shields.io/badge/python-3.x-3776AB)
![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B)

## How it works

```
MarketWatch after-hours screener ──► symbols + after-hours volume
Yahoo Finance (yahoo_fin)        ──► float shares
                │
                ▼
volume ÷ float × 100 ──► ranked table ──► CSV download / Discord webhook
```

- `data.py` scrapes the [MarketWatch after-hours screener](https://www.marketwatch.com/tools/screener/after-hours), converts `K`/`M`/`B`/`T` strings to numbers, looks up float shares per ticker and computes the percentage.
- `main.py` renders the table, offers a CSV download and formats a Discord-ready table (posting is left commented out).

## Quickstart

```bash
git clone https://github.com/hirawatt/after_hours_us.git
cd after_hours_us
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
streamlit run main.py
```

Optional: add a `DISCORD_WEBHOOK_AFTER_HOURS` entry to `.env` and uncomment the `requests.post` block in `main.py` to push the table to a channel.

## Timing

| Market | Regular session | After hours |
| --- | --- | --- |
| US (ET) | 9:30 am – 4:00 pm | 4:00 pm – 8:00 pm |
| India (IST) | 8:00 pm – 2:30 am | 2:30 am – 6:30 am |

> EST is 10 h 30 m behind IST.

## Caveats

- MarketWatch's table structure changes without notice; `pd.read_html(...)[2]` is the fragile part.
- `yahoo_fin` scrapes Yahoo Finance and can rate-limit or break.
- Requirements pin pandas 1.0.5 / numpy 1.22 and use `DataFrame.append`, removed in pandas 2. Bump and migrate before running on a current stack.
- Scraping third-party sites is subject to their terms of use. Personal/research use.

## Structure

```
.
├── main.py            # Streamlit UI, CSV export, Discord helper
├── data.py            # Scraping + float/volume calculation
└── requirements.txt
```

No license file is included.
