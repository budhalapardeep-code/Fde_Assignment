<div align="center">

# FDE Assignments · Web Scraping → Supabase

### Eight sites scraped, cleaned, analysed, charted and loaded into a Postgres database

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![pandas](https://img.shields.io/badge/pandas-DataFrames-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4-43B02A?logo=python&logoColor=white)](https://www.crummy.com/software/BeautifulSoup/)
[![matplotlib](https://img.shields.io/badge/matplotlib-dashboards-11557C?logo=matplotlib&logoColor=white)](https://matplotlib.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169E1?logo=postgresql&logoColor=white)](https://supabase.com/)
[![Rows](https://img.shields.io/badge/rows%20in%20Supabase-387-success)]()

**Pardeep Budhala** · PRN `250200564` · Section 2 · Foundations of Data Engineering (CDS207)

</div>

<div align="center"><sub>

[Assignments](#the-two-assignments) · [Assignment 3](#assignment-3--web-scraping) · [Pipeline](#how-the-scraping-works) · [Tasks](#the-eight-tasks) · [Assignment 4](#assignment-4--loading-into-supabase) · [Schema](#the-supabase-schema) · [Run order](#run-order) · [Repo contents](#repo-contents)

</sub></div>

---

## The two assignments

| | Notebook | What it does |
|:-:|:---------|:-------------|
| **3** | [`250200564_Pardeep_Sec2_lab_exam_ass3.ipynb`](250200564_Pardeep_Sec2_lab_exam_ass3.ipynb) | Scrapes 8 sites, builds a DataFrame per task, exports 8 CSVs, answers 15 questions per task and builds a 4-panel dashboard for the 16th |
| **4** | [`250200564_Pardeep_Sec2_lab_exam_ass4.ipynb`](250200564_Pardeep_Sec2_lab_exam_ass4.ipynb) | Creates 8 tables in Supabase from Python, inserts every scraped row, and verifies each insert |

The two are joined by the eight CSV files: Assignment 3 writes them, Assignment 4 reads them.
If the CSVs are not in the session, Assignment 4 fetches this repo, re-runs the scrapers and
rebuilds them on its own.

---

## Assignment 3 · Web scraping

One notebook, eight independent question papers. Each task scrapes a target, stores the result in
a DataFrame, writes a CSV, answers **Q1–Q15** from that data and closes with a **Q16 dashboard** —
128 answers in total.

## How the scraping works

```mermaid
flowchart LR
    A["Target URL"] --> B{"requests.Session<br/>browser headers"}
    B -->|"200 OK"| D["BeautifulSoup"]
    B -->|"403 or 0 cards"| C["Headless Chrome<br/>Selenium → dump-dom"]
    C --> D
    D --> E["Parser<br/>CSS selectors + regex fallbacks"]
    E --> F[("DataFrame")]
    F --> G["CSV export"]
    F --> H["Q1–Q15 analysis"]
    F --> I["Q16 dashboard"]
```

Three layers keep it from falling over:

| Layer | What it does |
|:--|:--|
| **Fetch** | Retries on `403 / 429 / 503`, then escalates to a real browser when the plain HTML has no product cards |
| **Parse** | A primary CSS selector, then text-regex fallbacks, then a generic "longest sensible text" guess for titles |
| **Format** | Every number passes through `rs()`, `num()`, `star()`, `yr()` or `label()`, which return `n/a` instead of raising on a missing value |

## The eight tasks

| # | Target | Fields | Rows | Dashboard |
|:-:|:-------|:------:|-----:|:---------:|
| **1** | CarDekho — used cars, Chennai | 6 | 20 | 4 charts |
| **2** | JustWatches — men's watches under ₹20,000 | 5 | 189 | 4 charts |
| **3** | Flipkart — smart TVs under ₹30,000 | 9 | 24 | 4 charts |
| **4** | OYO Rooms — hotels, Chennai | 5 | 20 | 4 charts |
| **5** | BikeHire Chennai — `bikes.php` | 4 | 58 | 4 charts |
| **6** | Flipkart — 5G mobiles under ₹30,000 | 9 | 23 | 4 charts |
| **7** | SecondHandBazaar — furniture | 5 | 14 | 4 charts |
| **8** | Flipkart — best-selling books | 4 | 39 | 4 charts |

<details>
<summary><b>Task 1</b> — CarDekho used cars in Chennai</summary>

**URL** · `https://www.cardekho.com/used-cars+in+chennai/page-2`

`title` · `price` · `manufacturing_year` · `kilometers_driven` · `model_name` · `address`

→ `task1_cardekho_used_cars.csv`

*Tricky bit:* the rupee sign, the number and the word "Lakh" arrive in three separate elements, so the price parser reads the unit from the surrounding card text. A used-car price below ₹1,000 on this site always means lakh.
</details>

<details>
<summary><b>Task 2</b> — JustWatches, men's watches under ₹20,000</summary>

**URL** · `https://www.justwatches.com/collections/watches-for-men-under-20000`

`title` · `brand` · `review_count` · `star_rating` · `price`

→ `task2_justwatches_men_under_20000.csv`

*Tricky bit:* the collection page renders zero product cards to a plain request, so the notebook falls back to the store's public `products.json`.
</details>

<details>
<summary><b>Task 3</b> — Flipkart smart TVs under ₹30,000</summary>

**URL** · `https://www.flipkart.com/televisions/~best-smart-tv-under-rs30000/pr?sid=ckf,czl`

`title` · `model_id` · `launch_year` · `sound_output_watts` · `warranty_years` · `rating_count` · `review_count` · `star_rating` · `price`

→ `task3_flipkart_tvs_under_30000.csv`

*Tricky bit:* the Model ID is read from the `pid=` parameter of the product URL, and the spec text sits in the card where a naive "longest text" title picker would grab it.
</details>

<details>
<summary><b>Task 4</b> — OYO Rooms, hotels in Chennai</summary>

**URL** · `https://www.oyorooms.com/hotels-in-chennai/`

`title` · `address` · `price` · `star_rating` · `rating_count`

→ `task4_oyo_hotels_chennai.csv`

*Tricky bit:* the page is React-built; when the static HTML carries no cards the notebook walks the embedded `__NEXT_DATA__` JSON instead.
</details>

<details>
<summary><b>Task 5</b> — BikeHire Chennai</summary>

**URL** · `https://www.bikehirechennai.com/bikes.php`

`title` · `rent_per_day` · `engine_cc` · `gearbox`

→ `task5_bikehire_chennai.csv`

*Tricky bit:* a plain PHP page — the friendliest target of the eight, and a good sanity check that the shared helpers behave.
</details>

<details>
<summary><b>Task 6</b> — Flipkart 5G mobiles under ₹30,000</summary>

**URL** · `https://www.flipkart.com/q/5g-mobiles-under-30000`

`title` · `price` · `ram_gb` · `rom_gb` · `rear_camera_mp` · `front_camera_mp` · `battery_mah` · `processor` · `warranty_years`

→ `task6_flipkart_5g_mobiles_under_30000.csv`

*Tricky bit:* the spec list packs RAM, ROM, cameras, battery and processor into one pipe-separated line; each is picked out by its own pattern.
</details>

<details>
<summary><b>Task 7</b> — SecondHandBazaar furniture</summary>

**URL** · `https://www.secondhandbazaar.in/furniture`

`title` · `price` · `address` · `uploaded_time` · `category`

→ `task7_secondhandbazaar_furniture.csv`

*Tricky bit:* listings are free-form text blocks, so the address is recovered from the chunk sitting next to the locality or a recognised city name.
</details>

<details>
<summary><b>Task 8</b> — Flipkart best-selling books</summary>

**URL** · `https://www.flipkart.com/books/~best-selling-books/pr?sid=bks`

`title` · `price` · `star_rating` · `rating_count`

→ `task8_flipkart_best_selling_books.csv`

*Tricky bit:* the rating count hides inside parentheses — `(1,24,532)` — and needs Indian digit grouping handled.
</details>

---

## Assignment 4 · Loading into Supabase

The second notebook takes the eight CSVs and pushes them into a Postgres database, creating the
tables from Python rather than clicking them together in the Supabase dashboard.

```mermaid
flowchart LR
    A[("8 CSV files")] --> B["read_task_csv"]
    B --> C["CREATE TABLE<br/>explicit column types"]
    C --> D["INSERT<br/>executemany, NaN → NULL"]
    D --> E["SELECT COUNT(*) + sample rows"]
    E --> F["8 of 8 verified<br/>387 rows"]
```

| Step | How it is done |
|:--|:--|
| **Connect** | `psycopg2.connect()` to the Supabase pooler, `sslmode="require"` |
| **Create** | `DROP TABLE IF EXISTS` then `CREATE TABLE` with `BIGINT`, `NUMERIC(3,1)` and `TEXT` written out in Python |
| **Insert** | `cursor.executemany()` with one placeholder per column; missing values become `NULL` |
| **Verify** | `SELECT COUNT(*)` plus three real rows read back, then a summary across all eight tables |

Because each table is dropped and rebuilt, running the notebook twice never duplicates rows.

## The Supabase schema

| Table | Columns | Rows |
|:--|:--|-----:|
| `task1_cardekho_used_cars` | title, price, manufacturing_year, kilometers_driven, model_name, address | 20 |
| `task2_justwatches_men_under_20000` | title, brand, review_count, star_rating, price | 189 |
| `task3_flipkart_tvs_under_30000` | title, model_id, launch_year, sound_output_watts, warranty_years, rating_count, review_count, star_rating, price | 24 |
| `task4_oyo_hotels_chennai` | title, address, price, star_rating, rating_count | 20 |
| `task5_bikehire_chennai` | title, rent_per_day, engine_cc, gearbox | 58 |
| `task6_flipkart_5g_mobiles_under_30000` | title, price, ram_gb, rom_gb, rear_camera_mp, front_camera_mp, battery_mah, processor, warranty_years | 23 |
| `task7_secondhandbazaar_furniture` | title, price, address, uploaded_time, category | 14 |
| `task8_flipkart_best_selling_books` | title, price, star_rating, rating_count | 39 |
| | **total** | **387** |

<details>
<summary><b>Connecting it to your own Supabase project</b></summary>

The credentials in the notebook are placeholders. Fill in your own from
**Project Settings → Database → Connection string → URI**:

```python
SUPABASE_HOST = "aws-0-<region>.pooler.supabase.com"
SUPABASE_PORT = 5432
SUPABASE_DB = "postgres"
SUPABASE_USER = "postgres.<project-ref>"
SUPABASE_PASSWORD = "<your-database-password>"
```

Use the **database password**, not the anon API key — the REST key cannot run `CREATE TABLE`.
Never commit real credentials to a public repository.
</details>

---

## Run order

```bash
pip install requests beautifulsoup4 pandas matplotlib psycopg2-binary
```

1. Open **Assignment 3** and run all cells. Eight CSVs and eight dashboard PNGs are written.
2. Open **Assignment 4** and run all cells. If the CSVs are missing it rebuilds them itself.
3. Each table appears in Supabase under the `public` schema.

<details>
<summary><b>If the Flipkart tasks come back empty</b></summary>

Tasks 3, 6 and 8 target Flipkart, which sometimes refuses plain `requests` calls. The notebook
then retries those pages with a headless browser. Enable the Selenium route once:

```python
!pip install selenium
!apt-get update -qq && apt-get install -y -qq chromium-chromedriver
```

Then **Runtime → Run all** again.
</details>

## What it produces

```text
task1_cardekho_used_cars.csv               task1_dashboard.png
task2_justwatches_men_under_20000.csv      task2_dashboard.png
task3_flipkart_tvs_under_30000.csv         task3_dashboard.png
task4_oyo_hotels_chennai.csv               task4_dashboard.png
task5_bikehire_chennai.csv                 task5_dashboard.png
task6_flipkart_5g_mobiles_under_30000.csv  task6_dashboard.png
task7_secondhandbazaar_furniture.csv       task7_dashboard.png
task8_flipkart_best_selling_books.csv      task8_dashboard.png
```

## Repo contents

```text
Fde_Assignment/
├── README.md
├── 250200564_Pardeep_Sec2_lab_exam_ass3.ipynb   Assignment 3 — scraping + analysis + dashboards
└── 250200564_Pardeep_Sec2_lab_exam_ass4.ipynb   Assignment 4 — loading into Supabase
```

---

<div align="center"><sub>

Built for **Foundations of Data Engineering (CDS207)** · Assignments 3 & 4

</sub></div>
