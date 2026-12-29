# Data Wrangling with Python

This repository contains a collection of Jupyter notebooks and example datasets based on data-wrangling concepts in Python. It progresses from Python fundamentals and machine-readable data formats through cleaning, storage, analysis, visualization, web scraping, APIs, and automation.

The examples are intended for learning and experimentation. Some notebooks read from or write to files in their own chapter folder, so start Jupyter from the repository and open notebooks as separate chapter examples rather than running the project as one application.

## Topics covered

| Chapter | Topic |
| --- | --- |
| Chapter 2 | Python basics |
| Chapter 3 | CSV, JSON, and XML |
| Chapter 4 | Reading and writing Excel files |
| Chapter 5 | PDF text and table extraction |
| Chapter 6 | Storing data in SQLite |
| Chapter 7 | Duplicates, outliers, formatting, regular expressions, and fuzzy matching |
| Chapter 8 | Scripts, reusable functions, testing, and saving data |
| Chapter 9 | Exploratory analysis and joining datasets |
| Chapter 10 | Charts and maps |
| Chapter 11 | Reading web pages and HTML |
| Chapter 12 | Selenium browser automation and web scraping spiders |
| Chapter 13 | Collecting data with a Twitter REST API |
| Chapter 14 | Monitoring and automating data tasks |

## Requirements

- Windows
- Anaconda or Miniconda
- Chrome or Chrome-compatible browser for the Selenium examples
- Internet access for web, API, and package-download examples
- API credentials for the Twitter example
- Java may be required by Tabula/PDF table extraction

The repository includes an exported Conda environment in `environment.yaml`. It contains Python 3.11 and commonly used packages such as pandas, NumPy, Beautiful Soup, Selenium, PyPDF2, tabula-py, SQLAlchemy, xlrd, and Tweepy.

## Create the environment

Open **Anaconda Prompt** or a PowerShell terminal with Conda initialized, then run:

```powershell
cd D:\data-wrangling-with-python
conda env create -f environment.yaml
conda activate data-wrangling
python -m ipykernel install --user --name data-wrangling --display-name "Python (data-wrangling)"
```

If the environment is already installed, update or refresh it with:

```powershell
conda env update -n data-wrangling -f environment.yaml --prune
```

If JupyterLab is not included in the environment, install it:

```powershell
python -m pip install jupyterlab
```

Alternatively, create a lighter environment and install Jupyter:

```powershell
conda create -n data-wrangling python=3.11
conda activate data-wrangling
python -m pip install jupyterlab pandas numpy beautifulsoup4 requests selenium tabula-py PyPDF2 sqlalchemy xlrd openpyxl fuzzywuzzy tweepy matplotlib
```

## Run the notebooks

From the repository root:

```powershell
conda activate data-wrangling
jupyter lab
```

JupyterLab will open in the browser. Choose the **Python (data-wrangling)** kernel and open a notebook under the chapter directories.

To launch one notebook directly:

```powershell
jupyter lab "ch02 - Python Basics\ch2.ipynb"
```

Run cells in order with **Shift+Enter**. Notebook output and example files are often saved in the notebook's chapter directory.

## Chapter-specific notes

### PDF extraction

The Chapter 5 notebooks use PyPDF2 and Tabula. Make sure Java is installed and available on `PATH` if `tabula-py` cannot find Java.

### Selenium

Chapter 12 includes a Windows ChromeDriver in `chromedriver-win64/`. Chrome, ChromeDriver, and Selenium versions should remain compatible. Update the driver and Selenium package if Chrome is updated and the browser fails to start.

### Twitter API

Chapter 13 contains placeholders for an API key, API secret, access token, access-token secret, and bearer token. Add your own credentials in the notebook when running it, and never commit credentials to Git.

### Automation and email

The Chapter 14 automation examples may read configuration or send email. Review their configuration and credentials before executing them. The Cron files are examples and may need Windows Task Scheduler or a compatible scheduler to run them.

## Repository layout

- `ch02 - Python Basics/` - Python syntax and fundamentals
- `ch03 - Data Meant to Be Read by Machines/` - CSV, JSON, and XML
- `ch04 - Working with Excel Files/` - Excel reading and writing
- `ch05 - PDFs and Problem Solving in Python/` - PDF extraction
- `ch06 - Acquiring and Storing Data/` - SQLite storage
- `ch07 - Data Cleanup/` - data-cleaning exercises
- `ch08 - Standardizing and Scripting/` - scripts and testing
- `ch09 - Data Exploration and Analysis/` - filtering, grouping, and joins
- `ch10 - Presenting Your Data/` - charts and maps
- `ch11 - Web Scraping Acquiring and Storing Data from the Web/` - HTML and web requests
- `ch12 - Advanced Web Scraping Screen Scrapers and Spiders/` - Selenium and Scrapy examples
- `ch13 - APIs/` - REST API and Twitter examples
- `ch14 - Automation and Scaling/` - automation and monitoring
- `environment.yaml` - exported Conda environment
