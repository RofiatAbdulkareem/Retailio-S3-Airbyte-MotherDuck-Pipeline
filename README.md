## Retailio-S3-Airbyte-MotherDuck-Pipeline

This document provides complete, documentation for the Retailio ELT Pipeline. It includes setup instructions, architecture, S3 upload automation, Airbyte Cloud configuration, MotherDuck warehouse integration, SQL validation, and troubleshooting guidance.

### Project Structure – Retailio ELT Pipeline

Retailio-S3-Airbyte-MotherDuck-Pipeline/
├── README.md                        
├── docs/
│   └── retailio_architecture.png    
├── src/
│   └── upload_to_s3.py              
├── data/                            
│   ├── sales.csv
│   ├── customers.csv
│   └── products.csv
├── sql/
│   ├── sql_queries.sql        
│           
└── .env.example  

### Project Tech Stack and Flow
• AWS S3 — cloud data lake for raw data storage
• Airbyte Cloud — managed ELT ingestion from S3 to MotherDuck
• MotherDuck — DuckDB-based analytical warehouse
• Python (boto3, dotenv, pandas) — automated uploads & scripting
• SQL — validation queries, analytical views
1. Prerequisites
- AWS account with S3 access
- S3 bucket created (e.g. retailio-s3-demo)
- Airbyte Cloud account
- MotherDuck account
- Python 3.10+
- Optional: git for version control, venv for environment management
2. Local Setup
Clone the repository:
git clone https://github.com/<your-username>/Retailio-S3-Airbyte-MotherDuck-Pipeline.git
cd Retailio-S3-Airbyte-MotherDuck-Pipeline

Create & activate virtual environment:
python -m venv .venv
source .venv/bin/activate (mac/Linux)
.\.venv\Scripts\activate (Windows)

Install dependencies:
pip install -r requirements.txt
3. Configure AWS & S3
Create a .env file with the following content:

ACCESS_KEY=YOUR_AWS_ACCESS_KEY_ID
SECRET_KEY=YOUR_AWS_SECRET_ACCESS_KEY
REGION=us-east-1
BUCKET_NAME=retailio-s3-demo

Make sure .env is not committed to Git (add it to .gitignore).
4. Upload Data to S3
Place sales.csv, customers.csv, products.csv inside the /data directory.

Run the upload script:
python src/upload_to_s3.py

Expected S3 structure:
s3://<bucket>/raw/sales/sales_data.csv
s3://<bucket>/raw/customers/customers_data.csv
s3://<bucket>/raw/products/products_data.csv
5. Configure Airbyte Cloud
Create an S3 Source in Airbyte Cloud:

- Bucket name: retailio-s3-demo
- Region: us-east-1
- Path pattern: raw/*/*.csv
- Format: CSV (delimiter ',', header row = true)

Click 'Check connection' and confirm successful detection of the files.
6. Configure MotherDuck Destination
Generate a MotherDuck token via Settings → Tokens.

In Airbyte Cloud, create a MotherDuck destination:
- Name: retailio-motherduck
- Token: <your_token>
- Default schema: retail_data

Click 'Check connection' and confirm success.
7. Create Connection (S3 → MotherDuck)
- Source: retailio-s3
- Destination: retailio-motherduck
- Streams: sales_data, customers_data, products_data
- Sync Mode: Full Refresh | Overwrite
- Namespace: retail_data

Run the sync and wait until the connection status shows SUCCEEDED.
8. Validate Data in MotherDuck
Run the following SQL queries in MotherDuck:

SHOW TABLES IN retail_data;

SELECT COUNT(*) FROM retail_data.sales_data;
SELECT COUNT(*) FROM retail_data.customers_data;
SELECT COUNT(*) FROM retail_data.products_data;

Check for missing values:
SELECT COUNT(*) FROM retail_data.customers_data WHERE email IS NULL;
9. Troubleshooting
Common issues:

- S3 AccessDenied: verify AWS IAM permissions
- Airbyte source failure: check bucket region & path pattern
- Airbyte destination failure: regenerate MotherDuck token
- MotherDuck SQL issues: inspect raw table structures with LIMIT 5
10. Extending the Project
- Add new datasets (inventory, promotions, suppliers)
- Implement incremental syncs in Airbyte
- Add data quality checks
- Connect BI tools like Power BI or Metabase to MotherDuck
11. Summary
Final pipeline overview:
Local CSV → S3 → Airbyte Cloud → MotherDuck → Validation → Analytics

This project is a complete beginner-to-intermediate cloud ELT workflow used in real data engineering scenarios.