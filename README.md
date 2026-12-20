<div align="center">

# FDE Assignment 3 · Web Scraping

### Eight sites → eight datasets → eight dashboards, in one notebook

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![pandas](https://img.shields.io/badge/pandas-DataFrames-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4-43B02A?logo=python&logoColor=white)](https://www.crummy.com/software/BeautifulSoup/)
[![matplotlib](https://img.shields.io/badge/matplotlib-dashboards-11557C?logo=matplotlib&logoColor=white)](https://matplotlib.org/)
[![Tasks](https://img.shields.io/badge/tasks-8%20of%208-success)]()

**Pardeep Budhala** · PRN `250200564` · Section 2 · Foundations of Data Engineering (CDS207)

</div>

<div align="center"><sub>

[Overview](#overview) · [Pipeline](#how-it-works) · [The tasks](#the-eight-tasks) · [Inside a task](#inside-each-task) · [Run it](#run-it) · [Outputs](#what-it-produces) · [Data quality](#data-quality)

</sub></div>

---

## Overview

One Jupyter notebook that scrapes eight different Indian e-commerce and classifieds sites,
turns each one into a tidy `pandas` DataFrame, exports a CSV, answers **15 analysis questions**
from that data and closes with a **4-panel matplotlib dashboard** — 16 questions per task, 128
in total.

The interesting part is not the scraping. It is that these are real, hostile pages: prices split
across elements, ratings injected by JavaScript, tables that render only after a browser boots,
and sites that answer a polite `requests` call with `403`. The notebook is built to survive all
of that and to say so plainly when a field simply is not there.

## How it works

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

| # | Target | Fields | Rows |
|:-:|:-------|:------:|-----:|
| **1** | CarDekho — used cars, Chennai | 6 | 20 |
| **2** | JustWatches — men's watches under ₹20,000 | 5 | 189 |
| **3** | Flipkart — smart TVs under ₹30,000 | 9 | 24 |
| **4** | OYO Rooms — hotels, Chennai | 5 | 20 |
| **5** | BikeHire Chennai — `bikes.php` | 4 | 58 |
| **6** | Flipkart — 5G mobiles under ₹30,000 | 9 | 24 |
| **7** | SecondHandBazaar — furniture | 5 | 13 |
| **8** | Flipkart — best-selling books | 4 | 39 |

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

## Inside each task

Every task is six cells, in the same order, so the notebook reads like eight small reports:

```text
1  Markdown    target URL + fields to extract
2  Code        scrape → DataFrame → CSV
3  Markdown    analysis heading
4  Code        Q1 … Q15, answered from the scraped DataFrame
5  Markdown    dashboard heading
6  Code        Q16 — 2×2 subplots, saved as taskN_dashboard.png
```

A shared helpers cell at the top holds the session, the fetch and cleaning utilities and the
number formatters. A final cell reads all eight CSVs back and prints their row and column counts.

## Run it

```bash
pip install requests beautifulsoup4 pandas matplotlib
```

Open the notebook and run all cells. Each task writes its CSV and dashboard into the working
directory.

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

Each dashboard carries four charts — typically a price distribution, a scatter against the key
numeric attribute, a count by category, and an average by category.

## Data quality

Not every field exists on every page. Rather than crash or invent a value, the notebook reports
the gap in the answer itself.

| Field | Status | Why |
|:--|:-:|:--|
| Task 1 prices, years, kilometres, addresses | ✅ | fully captured |
| Task 2 title, brand, price | ✅ | via `products.json` |
| Task 2 star rating, review count | ⚠️ | rendered by the Judge.me widget in the browser — absent from the HTML |
| Task 3 model ID, launch year, sound, warranty | ✅ | from the product URL and spec text |
| Task 4 ratings and rating counts | ✅ | static markup |
| Task 5 rent, engine, gearbox | ✅ | static markup |
| Task 6 RAM, ROM, cameras, battery, processor | ✅ | spec list |
| Task 6 warranty | ⚠️ | Flipkart listing cards don't show it |
| Task 7 address, category | ✅ | text heuristics |
| Task 7 upload timestamp | ⚠️ | not present in the listing blocks |
| Task 8 star rating, rating count | ✅ | static markup |

When a page is blocked or a whole column is missing, the affected cell prints a message and the
notebook carries on with the remaining tasks.

---

<div align="center"><sub>

Built for **Foundations of Data Engineering (CDS207)** · Assignment 3

</sub></div>
