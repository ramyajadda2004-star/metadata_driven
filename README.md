# Metadata-Driven ETL Framework with dbt and Snowflake

## Project Overview

This project demonstrates how to organize, transform, and govern data using **dbt and Snowflake**.

The main objective is to build reusable data models and implement data governance practices such as model ownership, access control, data contracts, data quality testing, and model versioning.

The project uses dbt Mesh concepts and dbt-meshify to simplify model governance and management.

## Architecture

```text
                 Snowflake
                     |
                 RAW Schema
                     |
          -----------------------
          |          |          |
       CUSTOMERS   ORDERS    PAYMENTS
          |          |          |
          -----------------------
                     |
                Staging Layer
                     |
                Shared Layer
                     |
          -----------------------
          |          |          |
         Sales     Finance   Marketing
          |          |          |
      fct_orders fct_payments marketing_customers
```

## Technologies Used

- Snowflake – Cloud data warehouse
- dbt Core – Data transformation and modeling
- dbt-snowflake – Snowflake adapter
- dbt-meshify – Governance configuration automation
- Python – Runtime environment
- SQL – Data transformation
- YAML – Model configuration and governance

## Project Structure

```text
company_mesh/
│
├── dbt_project.yml
│
├── models/
│   ├── staging/
│   │   ├── sources.yml
│   │   ├── schema.yml
│   │   ├── stg_customers.sql
│   │   ├── stg_orders.sql
│   │   └── stg_payments.sql
│   │
│   ├── shared/
│   │   └── dim_customers.sql
│   │
│   ├── domain_models.yml
│   ├── groups.yml
│   │
│   └── demo/
│       ├── marketing_customers_v1.sql
│       ├── marketing_customers_v2.sql
│       └── _models.yml
│
├── README.md
└── .gitignore
```

## Implementation Steps

### 1. Snowflake Source Setup

Created a Snowflake database named `COMPANY_MESH_DB`.

Created the RAW schema and the following source tables:

- CUSTOMERS
- ORDERS
- PAYMENTS

Loaded sample data into the source tables.

### 2. Staging Layer

Created staging models to retrieve and prepare source data.

- `stg_customers`
- `stg_orders`
- `stg_payments`

Registered source tables using `sources.yml`.

Created `schema.yml` to define model descriptions and data quality tests.

### 3. Shared Layer

Created the reusable customer dimension model:

- `dim_customers`

Used dbt `ref()` to establish model dependencies.

Configured the shared model with public access and an enforced data contract.

### 4. Business Domain Models

Organized models into different business domains:

| Domain | Model |
|---|---|
| Sales | fct_orders |
| Finance | fct_payments |
| Marketing | marketing_customers |

### 5. Groups and Ownership

Created `groups.yml` to define business groups and their owners.

Groups include:

- Shared
- Sales
- Finance
- Marketing

### 6. Model Access Control

Implemented dbt model access levels:

- **Public:** Accessible across groups within the project.
- **Protected:** Accessible across groups within the same project.
- **Private:** Accessible only within the same group.

### 7. Data Contracts

Implemented enforced data contracts to define expected model column names and data types.

This helps maintain consistent model structures.

### 8. Data Quality Testing

Implemented dbt tests such as:

- Unique
- Not Null

These tests help validate data quality.


Configured the latest model version in `_models.yml`.

### 10. dbt-meshify

Used dbt-meshify to automate governance-related configurations.

Operations used:

- Create Group
- Add Contract
- Add Version
- Bump Version

## Important dbt Commands

```bash
# Check Snowflake connection
dbt debug

# Parse project
dbt parse

# Execute models
dbt run

# Execute data quality tests
dbt test

# Build models and run tests
dbt build

# Generate documentation
dbt docs generate

# Open documentation
dbt docs serve
```

## dbt-meshify Commands

```bash
dbt-meshify --help

dbt-meshify operation create-group marketing --owner-name "Marketing Team" --owner-email "marketing@example.com" --select marketing_customers

dbt-meshify operation add-contract --select marketing_customers

dbt-meshify operation add-version --select marketing_customers

dbt-meshify operation bump-version --select marketing_customers --increment
```

## Final Outcome

Through this project, we demonstrate:

- Reusable data models
- Business domain organization
- Group ownership
- Model-level access configuration
- Enforced data contracts
- Data quality testing
- Automated governance configuration
- dbt documentation

## Conclusion

This project demonstrates how dbt and Snowflake can be used to build maintainable and governed data models.

By applying dbt Mesh concepts, we can organize models by business domains, improve reusability, define ownership, and maintain data quality.

---

**Technologies:** dbt | Snowflake | SQL | Python | YAML | dbt-meshify
