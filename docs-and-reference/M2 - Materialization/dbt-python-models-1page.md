# Python Models in dbt Core (1-Page Reference)

## 1. WHY — Why and When to Use Python Instead of SQL

SQL is declarative and ideal for joins, filters, aggregations, and window functions. However, some transformations are awkward, slow to write, or impossible in pure SQL:

- **Use Python models when:**
  - You need Python libraries (`scikit-learn`, `pandas`, `scipy`, `numpy`) for ML scoring, forecasting, clustering, or statistical modeling.
  - You need complex string/JSON parsing or iterative logic that would turn into unreadable nested SQL.
- **Do NOT use Python models when:**
  - Plain SQL can do the job (joins, group-bys, deduplication, type casting). SQL is faster, cheaper, and easier to debug.

---

## 2. WHAT — What a dbt Python Model Is

A dbt Python model is a `.py` file inside `models/` (living alongside `.sql` models in the same DAG).

- **Entrypoint:** Every Python model defines `def model(dbt, session):` and returns a DataFrame (e.g., Snowpark, PySpark, or pandas-on-warehouse).
- **Where it runs:** dbt does **not** run the Python code on your laptop. It ships the code to your warehouse's Python compute runtime (e.g., Snowflake Snowpark, BigQuery Dataproc, Databricks).
- **Supported materializations:** **Only `table` and `incremental`**.
  - *Why not `view` or `ephemeral`?* Views and CTEs require a SQL `SELECT` statement. A Python model produces a DataFrame result, not a SQL query, so the warehouse must persist it as a physical table.
- **DAG integration:** Other `.sql` or `.py` models can reference it with `ref('model_name')`, and it can be configured in `dbt_project.yml` or `.yml` files just like SQL models.

---

## 3. HOW — `fact_order_item_v2.sql` vs Python Model

### Original SQL (`fact_order_item_v2.sql`)

```sql
SELECT
    oi.order_item_id
    , oi.order_id
    , oi.restaurant_id
    , oi.f_id AS food_id
    , b.order_timestamp_source AS order_ts
    , b.order_date
    , b.city
    , oi.price
    , oi.quantity AS quantity
    , oi.line_amount AS line_amount
    , TRY_CAST(oi.price * oi.quantity AS DECIMAL(18, 2)) AS calculated_line_amount
    , TRY_CAST(oi.line_amount - oi.price * oi.quantity AS DECIMAL(18, 2)) AS amount_delta
FROM {{ ref('stg_zomato__order_item') }} AS oi
LEFT JOIN {{ ref('int_order_base') }} AS b
    ON oi.order_id = b.order_id
```

### Equivalent Python Model (`fact_order_item_v2.py`)

```python
def model(dbt, session):
    # 1. Configure materialization (equivalent to {{ config(...) }})
    dbt.config(materialized="table")

    # 2. Load upstream models via dbt.ref() (builds DAG lineage)
    oi = dbt.ref("stg_zomato__order_item").df()
    b = dbt.ref("int_order_base").df()

    # 3. Left join on order_id
    df = oi.merge(
        b[["order_id", "order_timestamp_source", "order_date", "city"]],
        on="order_id",
        how="left",
    )

    # 4. Rename & compute derived columns
    df = df.rename(columns={
        "f_id": "food_id",
        "order_timestamp_source": "order_ts",
    })
    df["calculated_line_amount"] = (df["price"] * df["quantity"]).round(2)
    df["amount_delta"] = (df["line_amount"] - df["calculated_line_amount"]).round(2)

    # 5. Return final DataFrame with selected columns
    return df[[
        "order_item_id", "order_id", "restaurant_id", "food_id",
        "order_ts", "order_date", "city",
        "price", "quantity", "line_amount",
        "calculated_line_amount", "amount_delta",
    ]]
```

> **Exam takeaway:** Remember `def model(dbt, session):`, `dbt.config(materialized="table" | "incremental")`, `dbt.ref(...)` / `dbt.source(...)`, `dbt.is_incremental` (no `()`), and **only `table` & `incremental`** are supported.

---

### Example 2: Incremental Python Model (`fact_order_item_v2.py`)

```python
def model(dbt, session):
    dbt.config(
        materialized="incremental",
        unique_key="order_item_id",
    )

    oi = dbt.ref("stg_zomato__order_item").df()
    b = dbt.ref("int_order_base").df()

    if dbt.is_incremental:
        # Filter to only recent/new orders (e.g., 3-day lookback)
        b = b[b["order_date"] >= b["order_date"].max() - pd.Timedelta(days=3)]

    return oi.merge(
        b[["order_id", "order_timestamp_source", "order_date", "city"]],
        on="order_id",
        how="inner" if dbt.is_incremental else "left",
    )
```
