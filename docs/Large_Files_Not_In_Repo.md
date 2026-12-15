# Files not stored in this repository

These artefacts are part of the FinSight project but are too large for GitHub (100 MB per-file limit), or are Spark output folders rather than single files. Everything below is documented from the project metadata and implementation notes.

---

## 1. `transaction.csv` (NovaCrest_Transactions.csv)

| | |
|---|---|
| **Records** | ~6.3 million (6.36M in the working copy) |
| **Type** | CSV, 11 columns |
| **Origin** | Synthetic, modelled on the PaySim mobile-money simulator |
| **Role** | Single source of truth for the whole pipeline |

**Columns:** `step`, `type`, `amount`, `nameOrig`, `oldbalanceOrg`, `newbalanceOrig`, `nameDest`, `oldbalanceDest`, `newbalanceDest`, `isFraud`, `isFlaggedFraud`

- `step`: 1 step = 1 hour; 168 steps = 7 days.
- `type`: CASH_IN, CASH_OUT, DEBIT, PAYMENT, TRANSFER.
- `isFraud`: ground-truth label. `isFlaggedFraud`: system flag (TRANSFER with amount > 200,000).
- Prefix `C` = customer account, `M` = merchant account.

**Where it flows**
1. `producer.py` converts it to JSON (~1000 messages/sec) into Kafka topic `txn-raw`.
2. Kafka HDFS Sink writes it to `/finsight/raw/transactions/` as Parquet, partitioned by `step`.
3. Exposed in Hive as external table `finsight.transactions` (plus `vw_fraud_transactions` where `isFraud = 1`).
4. The TRANSFER and CASH_OUT subset is used to build the Neo4j graph files in `data/neo4j/`.

**How to get it:** not hosted here. Place the file at `data/NovaCrest_Transactions.csv` (already git-ignored) to run the pipeline locally.

---

## 2. `customer_fraud_summary`

| | |
|---|---|
| **Produced by** | Spark SQL job 2 (customer-level fraud summary), `spark_sql_jobs.py` |
| **Input** | Hive table `finsight.transactions` |
| **Output path** | `/finsight/processed/customer_fraud_summary/` (Parquet, a folder of part files) |

**Downstream use (Alteryx, step 9.1)**
1. Parquet converted to a single CSV using `coalesce`.
2. Joined with the MongoDB customer export (also converted to CSV, since Alteryx rejected the exported JSON).
3. Select, Join and Formula tools applied; the result is saved as `Customer_Risk_Blend.xlsx` (in `data/alteryx/`).
4. That workbook feeds the Customer Risk page of the Power BI dashboard.

The repo's `data/alteryx/Customer_Risk_Blend.xlsx` is the blended result of this dataset.

---

## 3. `clv_scores`

| | |
|---|---|
| **Produced by** | Spark batch job (step 7.4) |
| **Input** | `/finsight/raw/transactions/` |
| **Output path** | `/finsight/processed/clv_scores/` (Parquet) |
| **Hive table** | External table `finsight.customer_clv` |

**Customer Lifetime Value score (0 to 1)** is a weighted sum of:

| Component | Weight |
|---|---|
| Transaction volume | 30% |
| Transaction frequency | 25% |
| Transaction type diversity | 25% |
| Recency | 20% (zeroed out beyond 48 steps of inactivity) |

**Tiers:** High Value (> 0.70), Growth Potential (0.40 to 0.70), At Risk (< 0.40).

CLV is computed independently of the fraud risk score. The tier (`clv_tier`) is used as the legend of the donut chart on the Customer Risk dashboard page.

---

## Other files not in the repo
- Power BI `.pbix` dashboard file (a PDF export is in `dashboards/`).
