# Step 2 — Prepare `olist_products_dataset.csv` in Power Query

## Inspection completed

Source file: `data/raw/olist_products_dataset.csv`

- Data rows: 32,951
- `product_id`: 32,951 unique values; no duplicate keys detected
- Missing values: 610 rows have missing category and product-description/photo attributes; 2 rows have missing physical measurements
- The source uses the original spellings `product_name_lenght` and `product_description_lenght`
- Category values are in Portuguese and use underscore separators

## Power Query steps

In Power BI Desktop:

1. Select **Get data → Text/CSV** and choose `olist_products_dataset.csv`.
2. Select **Transform data** rather than Load.
3. Rename the query to `DimProduct`.
4. Use **Home → Use First Row as Headers** if Power Query has not promoted the header automatically.
5. Apply **Transform → Format → Trim** to `product_category_name`. Also apply **Clean** if invisible characters appear.
6. Rename columns:
   - `product_name_lenght` → `product_name_length`
   - `product_description_lenght` → `product_description_length`
7. Set data types:
   - `product_id`: Text
   - `product_category_name`: Text
   - `product_name_length`: Whole number
   - `product_description_length`: Whole number
   - `product_photos_qty`: Whole number
   - `product_weight_g`: Decimal number
   - `product_length_cm`: Decimal number
   - `product_height_cm`: Decimal number
   - `product_width_cm`: Decimal number
8. Filter only rows where `product_id` is not null or blank. Do not remove rows merely because optional attributes are null.
9. Merge with `product_category_name_translation.csv` later using `product_category_name` as the join key. Expand only `product_category_name_english`, and rename it to `product_category_name_english` or `Product Category`.
10. Review the resulting query and select **Close & Apply** only after the type and null checks are complete.

## Null handling rule

Keep missing category, description-length, photo-count, weight, and dimension values as null. A missing physical measurement does not mean zero, and replacing it with zero would distort averages and shipping analysis. Use a separate “Unknown” category only for display or grouping if needed.

## Validation checks

After loading the query, confirm:

- `product_id` has 32,951 distinct values.
- No `product_id` is blank.
- Numeric columns are numeric and did not produce conversion errors.
- Missing values remain null.
- The category translation merge does not create more than one row per `product_id`.

## Resulting table role

Use `DimProduct` as the product dimension. Relate:

```text
DimProduct[product_id] 1 ─── * FactOrderItems[product_id]
```

Do not merge order items into the product table; keep product attributes at one row per product.
