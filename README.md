# dbt Core Demo

A small dbt project for learning the basics of dbt Core with BigQuery. It builds a `customers` model from the public Jaffle Shop dataset.

## Models

| Model | What it does |
|---|---|
| `customers` | One row per customer, with their first order date, most recent order date and number of orders. Customers with no orders show `0`. |
| `my_first_dbt_model` | Starter example that comes with dbt |
| `my_second_dbt_model` | Starter example that uses `ref()` |

The raw tables, `customers` and `orders` in `dbt-tutorial.jaffle_shop`, are declared in `models/sources.yml`. The `customers` model reads them with `source()`.

## Project structure

```
├── models/
│   ├── customers.sql
│   ├── sources.yml        # where the raw tables live
│   └── example/           # dbt starter models and tests
├── dbt_project.yml
└── README.md
```

## How to run

You need a Google Cloud project with BigQuery enabled, and the `gcloud` CLI.

**1. Install and sign in**

```bash
git clone https://github.com/Badmosa/dbt-core-demo.git
cd dbt-core-demo
pip install dbt-core dbt-bigquery
gcloud auth application-default login
```

**2. Add a profile** to `~/.dbt/profiles.yml`:

```yaml
dbt_core_demo:
  target: dev
  outputs:
    dev:
      type: bigquery
      method: oauth
      project: your-gcp-project-id
      dataset: dbt_demo
      location: US
      threads: 4
```

**3. Build the models**

```bash
dbt debug    # checks the connection
dbt run
```

## Tests

`dbt test` runs the starter tests. The `not_null` test on `my_first_dbt_model` fails on purpose, because the starter model includes a row with an empty `id`. To make it pass, uncomment the last line of `models/example/my_first_dbt_model.sql`.

The `customers` model has no tests yet.

## Author

**Badmos Adesola Ayomide**, Data Engineer
[LinkedIn](https://linkedin.com/in/badmosayomide) · [Portfolio](https://datascienceportfol.io/badmosayomide02)
