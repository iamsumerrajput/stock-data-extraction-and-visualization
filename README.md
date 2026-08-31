## Stock Data Extraction and Visualization: Tesla & GameStop

## Project Overview

This project focuses on extracting, cleaning, and visualizing historical stock-price and quarterly revenue data for Tesla (TSLA) and GameStop (GME) using Python.

The project demonstrates how financial data can be collected from online sources, transformed into analysis-ready datasets, and presented through visualizations to make trends easier to understand.

The notebook was developed as a data extraction and visualization project and includes stock-data extraction using yfinance , web scraping using Requests and BeautifulSoup , data cleaning with Pandas , and visualization with Matplotlib .

## Objectives

The main objectives of this project are:

- Extract historical stock data for Tesla and GameStop.

- Retrieve quarterly revenue data through web scraping.

- Clean and prepare the extracted revenue data.

- Compare stock-price and revenue trends.

- Create visualizations showing historical stock prices and revenue.

- Practice Python-based financial data analysis and visualization.

Technologies Used

| Technology | Purpose |
| --- | --- |
| Python | Programming language |
| Pandas | Data manipulation and cleaning |
| yfinance | Historical stock-data extraction |
| Requests | Downloading web-page content |
| BeautifulSoup | HTML parsing and web scraping |
| Matplotlib | Data visualization |
| Jupyter Notebook | Interactive analysis environment |


Companies Analyzed

## Tesla — TSLA

Tesla historical stock information is extracted using the yfinance library.

The project retrieves the maximum available historical period using:

```
tesla = yf.Ticker("TSLA")
tesla_data = tesla.history(period="max")
```

The resulting dataset contains information such as:

- Date

- Open price

- High price

- Low price

- Close price

- Volume

- Dividends

- Stock splits

The notebook then resets the index and examines the resulting data.

## GameStop — GME

GameStop stock information is extracted using the same approach:

```
gme = yf.Ticker("GME")
gme_data = gme.history(period="max")
```

The historical dataset contains stock-price and trading information including:

- Date

- Open price

- High price

- Low price

- Close price

- Volume

- Dividends

- Stock splits

## Web Scraping

The project also demonstrates web scraping to obtain quarterly revenue information.


For Tesla, the notebook downloads the webpage using the Requests library and parses the HTML using BeautifulSoup .

The relevant Tesla quarterly revenue table is extracted into a Pandas DataFrame with:

```
Date
Revenue
```

The revenue data is then cleaned by:

- Removing dollar signs.

- Removing commas.

- Removing null values.

- Removing empty revenue records.

The same methodology is used to extract GameStop revenue data.

## Data Cleaning

The revenue datasets require basic preprocessing before visualization.

The project performs operations such as:

```
tesla_revenue["Revenue"] = tesla_revenue["Revenue"].str.replace(
",|$", "", regex=True
)
```

Missing values and empty strings are removed using:

```
tesla_revenue.dropna(inplace=True)
tesla_revenue = tesla_revenue[
tesla_revenue["Revenue"] != ""
]
```

This produces cleaner data suitable for visualization and analysis.

## Data Visualization

A reusable make_graph() function is created to visualize stock-price and revenue data.

The function accepts:

- Stock-price DataFrame


- Revenue DataFrame

- Stock name

It produces two related visualizations:

- 1. Historical share price

- 2. Historical revenue

The project uses Matplotlib to create static visualizations.

The visualization function limits the displayed stock data to June 14, 2021 and revenue data to April 30, 2021 for the project analysis.

## Project Workflow

The overall workflow can be summarized as:

Online Financial Data

↓

Data Extraction

↓

Stock Data using yfinance

↓

Revenue Data using Web Scraping

↓

Data Cleaning

↓

Pandas DataFrames

↓

Visualization using Matplotlib

↓

Stock Price & Revenue Analysis

## Repository Structure

stock-data-extraction-and-visualization/

│

├── stock_data_extraction_visualization.ipynb

├── README.md

├── requirements.txt

├── .gitignore

│

└── images/

└── dashboard.png


## How to Run the Project

## 1. Clone the repository

git clone https://github.com/iamsumerrajput/stock-data-extraction-and- visualization.git

## 2. Navigate to the project directory

cd stock-data-extraction-and-visualization

## 3. Install the required libraries

pip install -r requirements.txt

## 4. Start Jupyter Notebook

jupyter notebook

## 5. Open the notebook

Open:

stock_data_extraction_visualization.ipynb

Run the notebook cells from top to bottom.

## Requirements

The main Python libraries used in the project are:

yfinance

pandas

requests

beautifulsoup4

nbformat

matplotlib


## Key Skills Demonstrated

This project demonstrates practical experience with:

- Python programming

- Pandas DataFrames

- Financial data extraction

- API/library-based data collection

- Web scraping

- HTML parsing

- Data cleaning

- Data transformation

- Time-series data

- Data visualization

- Jupyter Notebook

- Matplotlib

## Project Highlights

- Extracted historical stock data for Tesla and GameStop.

- Used yfinance to retrieve historical market data.

- Used Requests and BeautifulSoup for web scraping.

- Cleaned quarterly revenue datasets.

- Created reusable visualization functions.

- Visualized stock prices and revenue trends using Matplotlib.

## Disclaimer

This project is intended for educational and portfolio purposes. The financial data and visualizations should not be interpreted as investment advice.

## Author

## Sumer Rajput

Data Science / AI & Data Science Graduate

## If you found this project useful

Feel free to explore the notebook, review the analysis, and provide feedback.
