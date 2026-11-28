# Step 1 — Download and organize the Olist data

## 1. Download

Open the Kaggle source linked in the root README:

<https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce>

Select **Download** and unzip the downloaded archive.

## 2. Place the files

Place the nine CSV files directly in this folder:

```text
data/raw/
```

The folder should contain:

```text
olist_orders_dataset.csv
olist_customers_dataset.csv
olist_order_items_dataset.csv
olist_order_payments_dataset.csv
olist_order_reviews_dataset.csv
olist_products_dataset.csv
olist_sellers_dataset.csv
olist_geolocation_dataset.csv
product_category_name_translation.csv
```

Do not rename the files. Do not commit them to Git; `/data/raw/` is already excluded in `.gitignore`.

## 3. Verify the files on macOS

From the project folder, run:

```bash
find data/raw -maxdepth 1 -type f -name '*.csv' -print | sort
```

You should see nine CSV paths. Check the header row of each file without loading the full dataset:

```bash
for file in data/raw/*.csv; do
  echo "--- $file"
  head -n 1 "$file"
done
```

The headers should match the table list in the [build guide](./BUILD_GUIDE.md). If a file is missing or has a different name, fix that before opening Power BI.

## 4. Record the source details

Keep these details in the case study:

- Dataset: Brazilian E-Commerce Public Dataset by Olist
- Source: Kaggle
- Coverage: historical Brazilian marketplace activity, approximately 2016–2018
- License: review the current terms on the Kaggle page before publishing derivative materials
- Data status: public, anonymized sample data; not live client data

## Completion check

Step 1 is complete when all nine CSV files are in `data/raw/` and their headers are visible. Do not begin merging tables yet. The next step is to load each file into Power Query and set data types.
