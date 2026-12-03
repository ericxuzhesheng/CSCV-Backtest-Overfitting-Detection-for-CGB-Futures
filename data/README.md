# Futures market data

The two files under `data/raw/` contain observed five-minute Tushare bars through 2026-12-02 (Asia/Shanghai).

| File | First session | Product |
| --- | --- | --- |
| `T_5min.csv.gz` | 2022-12-16 | CFFEX 10-year government bond futures |
| `TL_5min.csv.gz` | 2023-12-13 | CFFEX 30-year government bond futures |

For each session, Tushare `fut_mapping` (`T.CFX`, `TL0.CFX`) supplies the main contract and `ft_mins` supplies that contract's unadjusted five-minute bars. The `source_contract` column identifies the contract carried on each row. Dates are checked against the CFFEX trading calendar. Same-day main-contract selection is retrospective, and prices can jump at rolls. These files replace the former Excel inputs. Previously published research results retain their original data vintage.
