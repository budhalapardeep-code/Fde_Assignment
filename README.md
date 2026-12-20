# FDE Assignment — Web Scraping (CDS207)

Assignment 3 for **Foundations of Data Engineering (CDS207)**: a single Jupyter notebook that
scrapes eight target sites from the mid-semester lab exam paper, stores each result in a Pandas
DataFrame, exports it to CSV, answers the sixteen analysis questions for that task and builds a
matplotlib dashboard.

| | |
|---|---|
| **Student** | Pardeep Budhala |
| **PRN** | 250200564 |
| **Section** | Sec 2 |
| **Notebook** | `250200564_Pardeep_Sec2_lab_exam_ass3.ipynb` |

## Tasks

| Task | Target | Fields scraped | Output CSV |
|------|--------|----------------|------------|
| 1 | CarDekho — used cars in Chennai (page 2) | title, price, manufacturing year, kilometres driven, model name, address | `task1_cardekho_used_cars.csv` |
| 2 | JustWatches — men's watches under ₹20,000 | title, brand, review count, star rating, price | `task2_justwatches_men_under_20000.csv` |
| 3 | Flipkart — smart TVs under ₹30,000 | title, model ID, launch year, sound output, warranty, rating count, review count, star rating, price | `task3_flipkart_tvs_under_30000.csv` |
| 4 | OYO Rooms — hotels in Chennai | title, address, price, star rating, rating count | `task4_oyo_hotels_chennai.csv` |
| 5 | BikeHire Chennai — `bikes.php` | title, rent per day, engine cc, gearbox | `task5_bikehire_chennai.csv` |
| 6 | Flipkart — 5G mobiles under ₹30,000 | title, price, RAM, ROM, rear camera, front camera, battery, processor, warranty | `task6_flipkart_5g_mobiles_under_30000.csv` |
| 7 | SecondHandBazaar — furniture | title, price, address, uploaded time, category | `task7_secondhandbazaar_furniture.csv` |
| 8 | Flipkart — best-selling books | title, price, star rating, rating count | `task8_flipkart_best_selling_books.csv` |

## Notebook structure

Each task is six cells:

1. Markdown brief — target URL and fields to extract
2. Scrape cell — parses the page, builds the DataFrame, writes the CSV
3. Markdown heading for the analysis
4. Analysis cell — answers Q1 to Q15 from the scraped DataFrame
5. Markdown heading for the dashboard
6. Dashboard cell — Q16, a 2x2 `matplotlib` subplot figure, saved as `taskN_dashboard.png`

A shared helpers cell at the top holds the HTTP session, the fetch and cleaning utilities
(`get_soup`, `clean`, `first_int`, `first_float`, `price_to_rupees`, `parse_price`, `ascend`,
`spec_value`, `guess_title`, `build_frame`) and the number formatters (`rs`, `num`, `star`,
`yr`, `label`) that make the analysis safe when a field is missing. A final cell reads all
eight CSVs back and prints row and column counts.

## Running it

```bash
pip install requests beautifulsoup4 pandas matplotlib
```

Then open the notebook and run all cells. Each task writes its CSV and dashboard PNG into the
current working directory.

Tasks 3, 6 and 8 scrape Flipkart, which sometimes refuses plain `requests` calls. The notebook
retries those pages with a real headless browser; to enable the Selenium route, run this once
in Colab before the notebook:

```python
!pip install selenium
!apt-get update -qq && apt-get install -y -qq chromium-chromedriver
```

## Outputs

Running the notebook produces eight CSVs and eight dashboard images:

```
task1_cardekho_used_cars.csv              task1_dashboard.png
task2_justwatches_men_under_20000.csv     task2_dashboard.png
task3_flipkart_tvs_under_30000.csv        task3_dashboard.png
task4_oyo_hotels_chennai.csv              task4_dashboard.png
task5_bikehire_chennai.csv                task5_dashboard.png
task6_flipkart_5g_mobiles_under_30000.csv task6_dashboard.png
task7_secondhandbazaar_furniture.csv      task7_dashboard.png
task8_flipkart_best_selling_books.csv     task8_dashboard.png
```

## Notes on data availability

Two fields cannot always be captured, because the sites do not put them in the page source:

- **Task 2 star ratings and review counts** — the Judge.me widget that renders them runs in the
  browser, so they are absent from the HTML. The notebook falls back to the store's
  `products.json` endpoint for title, brand and price, and the analysis reports the rating
  questions as unavailable.
- **Task 7 upload timestamp** — the furniture listing blocks do not carry a relative timestamp,
  so the recency question reports that it cannot be answered.

When a page is blocked or a field is missing, the affected cell prints a clear message and the
notebook continues with the remaining tasks rather than stopping.
