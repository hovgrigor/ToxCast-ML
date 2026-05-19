# Raw data — EPA invitrodb v4.3

The raw data for this project is the EPA `invitrodb v4.3` MySQL release,
roughly 300 GB. It is not bundled with this submission. Obtain it as
follows.

## Download

`invitrodb` is publicly distributed by the U.S. EPA at the ToxCast
program page:

- <https://www.epa.gov/comptox-tools/exploring-toxcast-data>
- Direct dump (MySQL `.sql.gz`) is linked from the same page; the
  archive is named along the lines of `invitrodb_v4_3_<date>.sql.gz`.

## Load into MySQL

```
mysql -u root -p -e "CREATE DATABASE invitrodb_v4_3;"
gunzip -c invitrodb_v4_3_*.sql.gz | mysql -u root -p invitrodb_v4_3
```

(Loading takes a few hours on a typical workstation.)

## Wire to the notebook

Edit the `MYSQL_URI` constant near the top of
`code/toxcast_ml_pipeline.ipynb`:

```python
MYSQL_URI = 'mysql+pymysql://USERNAME:PASSWORD@HOST:PORT/invitrodb_v4_3'
```

If you hit a SHA-2 / cryptography error from `pymysql`, run this in
MySQL Workbench first:

```sql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'YOUR_PASSWORD';
FLUSH PRIVILEGES;
```

## Tables used by the pipeline

| Table                          | Used for |
|--------------------------------|----------|
| `chemical_lists`               | Phase I + II chemical filter |
| `chemical`                     | chemical metadata (chid, casn, chnm) |
| `sample`                       | chemical-sample mapping |
| `mc4`                          | per-sample dose-response fit |
| `mc5`                          | per-sample hit calls (`hitc`) |
| `mc5_param`                    | AC50 potency values |
| `assay_component_endpoint`     | endpoint metadata (name, target family, function type) |
| `assay_list`, `assay_list_aeid`| cytotoxicity-burst endpoint list |
| `model_generic_chemical_cerapp_score` | CERAPP ER reference labels and EPA pathway scores |

## Preprocessing summary

All preprocessing is performed inside the notebook, Sections 3–7:

1. Filter to ToxCast Phase I + II chemicals (`chemical_lists`).
2. Join `mc5` to `mc4`, `sample`, `chemical`, and
   `assay_component_endpoint` to produce the long-format `merged`
   table.
3. Join AC50 values from `mc5_param`.
4. Pivot to a 1{,}878 × 1{,}113 chemical × endpoint hit matrix.
5. Drop endpoints with fewer than 50 chemicals tested and chemicals
   with fewer than 20 endpoints tested.
6. Build the cytotoxicity-burst exclusion set from `assay_list`.

## Variable descriptions

The most-used columns in the long-format `merged` table:

| Column          | Type | Meaning |
|-----------------|------|---------|
| `chid`          | int  | chemical ID |
| `aeid`          | int  | assay endpoint ID |
| `casn`          | str  | CAS Registry Number |
| `chnm`          | str  | chemical name |
| `hitc`          | float (0–1) | hit-call probability from `tcpl` |
| `hit_binary`    | 0/1  | `(hitc >= 0.5).astype(int)` |
| `ac50`          | float (µM) | concentration at half-maximal response |
| `endpoint_name` | str  | assay endpoint name (e.g. `TOX21_DT40_LUC`) |
| `target_family` | str  | biological target family (e.g. `DNA Binding`) |
| `function_type` | str  | assay function type (e.g. `reporter gene`) |

After pivoting, `matrix.index` are `chid`s, `matrix.columns` are
`aeid`s, and values are binarised hit calls (NaN for chemicals not
tested on that endpoint).
