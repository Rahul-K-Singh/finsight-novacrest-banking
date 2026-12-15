# FinSight — NovaCrest Bank End-to-End Banking Analytics Platform

Capstone project: a banking analytics pipeline for NovaCrest Bank covering streaming fraud/churn detection, a data lake and warehouse, graph analytics, data blending and BI dashboards.

## Pipeline
Kafka (ingestion) → HDFS data lake (Parquet) → Spark / Spark SQL jobs → Hive warehouse → MongoDB (customer 360) → Neo4j (fraud graph) → Alteryx (blending) → Power BI (dashboards)

| Stage | What was built |
|---|---|
| Kafka | `txn-raw`, `txn-flagged`, `txn-churn` topics; CSV→JSON producer; HDFS sink (Parquet, partitioned by `step`) |
| Streaming | `fraud_stream.py` (fraud rules), `churn_stream.py` (churn signals) |
| Batch | Risk scoring, CLV scoring, weekly compliance, customer fraud summary, dormancy report (`spark_sql_jobs.py --mode ...`) |
| Hive | `finsight.transactions`, `vw_fraud_transactions`, `txn_summary_mart`, `customer_clv` |
| MongoDB | `finsightDB.customer` with compound index on `customerId` + `segment` |
| Neo4j | Account/Transaction graph; fraud-ring query (accounts with >3 distinct inbound senders) |
| Alteryx | Customer Risk Blend (XLSX), daily summary (CSV) |
| Power BI | Fraud monitoring, customer risk, compliance & dormancy pages |

## Repository layout
```
docs/          Full specification (PDF), dataset metadata reference, implementation notes
report/        Project report (.docx) and presentation (.pptx)
dashboards/    Power BI dashboard export (PDF)
data/
  customers/   novacrest_customers.json (source) + MongoDB export (JSON / CSV)
  neo4j/       Account / Transaction nodes and SENT / RECEIVED_BY relationship CSVs
  alteryx/     Customer_Risk_Blend.xlsx, Transaction_Summary.csv, daily_summary.csv
  exports/     txn_flagged.csv (streaming fraud output), dormancy_report.csv
```

### Not in this repo (too large for GitHub)
`transaction.csv`, the `customer_fraud_summary` and `clv_scores` Spark outputs, and the Power BI `.pbix`.
See [`docs/Large_Files_Not_In_Repo.md`](docs/Large_Files_Not_In_Repo.md) for what each one contains and where it fits in the pipeline.

## Datasets
| File | Records | In repo |
|---|---|---|
| NovaCrest_Transactions.csv (PaySim-style) | ~6.3M | No — exceeds GitHub's 100 MB limit |
| novacrest_customers.json | 10,000 | Yes |
| neo4j_accounts_nodes.csv | 499 | Yes |
| neo4j_transaction_nodes.csv | 1,554 | Yes |
| neo4j_sent_rels.csv / neo4j_received_rels.csv | 1,554 each | Yes |

Full column-level definitions: [`docs/NovaCrest_Dataset_Metadata.txt`](docs/NovaCrest_Dataset_Metadata.txt).

All data is synthetic.
