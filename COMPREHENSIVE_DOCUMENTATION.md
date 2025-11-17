# WARN Scraper - Comprehensive Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Installation & Setup](#installation--setup)
4. [Usage Guide](#usage-guide)
5. [Core Components](#core-components)
6. [Scraper Development](#scraper-development)
7. [Data Flow](#data-flow)
8. [Testing](#testing)
9. [Contributing](#contributing)
10. [Troubleshooting](#troubleshooting)

---

## Project Overview

### What is WARN Scraper?

**WARN Scraper** is a command-line tool and Python library designed to scrape and aggregate Worker Adjustment and Retraining Notification (WARN) Act notices from state government workforce development websites across the United States.

### Purpose & Problem Statement

The WARN Act requires employers with 100 or more employees to provide 60 days' advance notice of plant closings and mass layoffs. Each U.S. state maintains this data on their workforce development websites, but:

- **Format inconsistency**: Data is published in various formats (HTML, PDF, Excel, CSV)
- **Access challenges**: Different platforms, URLs, and structures across 50+ states
- **Manual effort**: Journalists and researchers need unified access to this critical data
- **Timeliness**: Real-time monitoring of employment disruption trends

WARN Scraper solves these problems by providing a unified interface to access WARN notices from 39+ states and territories.

### Key Features

- **Multi-state coverage**: Supports 39+ U.S. states and territories
- **Format agnostic**: Handles HTML, PDF, Excel, CSV, and web forms
- **Caching system**: Avoids redundant downloads and speeds up re-runs
- **Standardized output**: Produces consistent CSV files across all states
- **CLI & Library**: Use as command-line tool or Python package
- **Extensible**: Easy to add new states or update existing scrapers
- **Well-tested**: Comprehensive test suite with VCR cassettes

### Project Sponsors

- **Big Local News** (Stanford University)
- **LA Times Data Desk**

### Maintainers

- Serdar Tumgoren (Stanford Lecturer)
- Ben Welsh (Visiting Data Journalist, LA Times)

### License

Apache 2.0

---

## Architecture

### High-Level Design

WARN Scraper follows a **modular plugin architecture** where each state is implemented as an independent scraper module. The system consists of:

```
┌─────────────────────────────────────────────────────────────┐
│                     USER INTERFACE                          │
│  CLI: warn-scraper AK CT    Library: import warn.scrapers   │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
              ┌─────────────────┐
              │  Runner/CLI     │ ← Orchestrates execution
              └────────┬─────────┘
                       │
                       ▼
         ┌─────────────────────────┐
         │   State Scrapers (42)   │ ← Individual state logic
         └────────┬─────────────────┘
                  │
         ┌────────┼────────┐
         ▼        ▼        ▼
      Cache    Utils   Platforms
         │        │        │
         └────────┴────────┘
                  │
                  ▼
            CSV Output
```

### Core Design Patterns

1. **Plugin Architecture**: Each state scraper is a self-contained module
2. **Separation of Concerns**: Clear boundaries between fetching, parsing, caching, and output
3. **Configuration-Driven**: Environment variables for paths and settings
4. **Idempotent Operations**: Re-running scrapers produces the same results
5. **Fail-Safe**: Individual scraper failures don't affect other states

### Directory Structure

```
warn-scraper/
├── warn/                          # Main package
│   ├── __init__.py               # Package initialization
│   ├── cli.py                    # Command-line interface (79 lines)
│   ├── runner.py                 # Orchestration logic (64 lines)
│   ├── cache.py                  # Caching system (174 lines)
│   ├── utils.py                  # Shared utilities (352 lines)
│   ├── scrapers/                 # State-specific scrapers
│   │   ├── __init__.py
│   │   ├── ak.py, al.py, ar.py  # State modules (42 total)
│   │   └── ...
│   └── platforms/                # Reusable scraper platforms
│       └── job_center/           # JobCenter abstraction
│           ├── site.py          # Main JobCenter scraper
│           ├── cache.py         # JobCenter-specific cache
│           ├── urls.py          # URL mappings
│           └── utils.py         # Parsing utilities
│
├── tests/                         # Test suite
│   ├── conftest.py              # Pytest fixtures
│   ├── test_cache.py            # Cache tests
│   ├── test_job_center.py       # JobCenter tests
│   └── fixtures/                # Test data
│
├── docs/                          # Sphinx documentation
│   ├── index.rst                # Docs homepage
│   ├── usage.md                 # Usage guide
│   ├── sources.md               # State scraper dashboard
│   └── scrapers/                # Individual scraper docs
│
├── .github/workflows/            # CI/CD
│   └── continuous-deployment.yml
│
├── setup.py                      # Package configuration
├── Pipfile                       # Dependencies
├── Makefile                      # Dev commands
└── README.md                     # Project readme
```

### Technology Stack

| Category | Technologies |
|----------|--------------|
| **Language** | Python 3.9+ |
| **CLI Framework** | Click |
| **HTTP Client** | Requests, Tenacity (retries) |
| **Web Scraping** | BeautifulSoup4, Selenium, Stealthenium |
| **File Parsing** | PDFPlumber (PDF), openpyxl/xlrd (Excel) |
| **Browser Automation** | Selenium with webdriver-manager |
| **Web Proxy** | Zyte (optional, for JavaScript sites) |
| **Testing** | Pytest, pytest-vcr, Coverage.py |
| **Code Quality** | black, flake8, mypy, isort |
| **Documentation** | Sphinx, MyST Parser |
| **CI/CD** | GitHub Actions |

---

## Installation & Setup

### Prerequisites

- Python 3.9 or higher
- pip or pipenv
- Chrome/Chromium (for Selenium-based scrapers)

### Installation via pip

```bash
pip install warn-scraper
```

### Installation from Source

```bash
# Clone the repository
git clone https://github.com/biglocalnews/warn-scraper.git
cd warn-scraper

# Install with pipenv
pipenv install

# Or with pip
pip install -e .
```

### Development Setup

```bash
# Install development dependencies
pipenv install --dev

# Install pre-commit hooks
pipenv run pre-commit install

# Verify installation
warn-scraper --help
```

### Configuration

WARN Scraper uses environment variables for configuration:

```bash
# Set custom output directory (default: ~/.warn-scraper)
export WARN_OUTPUT_DIR=/path/to/output

# Set custom cache directory (default: ~/.warn-scraper/cache)
export WARN_ETL_DIR=/path/to/cache

# Optional: Zyte API key for JavaScript-heavy sites
export ZYTE_API_KEY=your_api_key_here
```

### Directory Structure After Installation

```
~/.warn-scraper/
├── exports/                  # CSV output files
│   ├── ak.csv
│   ├── ca.csv
│   └── ...
└── cache/                    # Cached downloads
    ├── ak/
    ├── ca/
    └── ...
```

---

## Usage Guide

### Command-Line Interface

#### Basic Usage

```bash
# Scrape a single state
warn-scraper AK

# Scrape multiple states
warn-scraper AK CA TX

# Scrape all states
warn-scraper all
```

#### Advanced Options

```bash
# Custom output directory
warn-scraper AK --data-dir /path/to/output

# Custom cache directory
warn-scraper AK --cache-dir /path/to/cache

# Enable debug logging
warn-scraper AK --log-level DEBUG
warn-scraper AK -l DEBUG

# Delete and recreate directories
warn-scraper AK --delete
```

#### Help Command

```bash
warn-scraper --help
```

### Python Library Usage

#### Import and Use Directly

```python
from warn.scrapers import ia

# Run Iowa scraper
ia.scrape()
```

#### Custom Directories

```python
from warn.scrapers import ca

# Scrape California with custom paths
ca.scrape(
    data_dir="/path/to/output",
    cache_dir="/path/to/cache"
)
```

#### Using the Runner

```python
from warn.runner import Runner

# Initialize runner
runner = Runner(
    data_dir="/path/to/output",
    cache_dir="/path/to/cache"
)

# Scrape specific states
runner.scrape("AK")
runner.scrape("CA")

# Or scrape multiple
for state in ["AK", "CA", "TX"]:
    runner.scrape(state)
```

### Output Format

All scrapers produce CSV files with the following structure:

```csv
"company","address","city","state","zip","notice_date","effective_date","employees"
"Acme Corp","123 Main St","Springfield","IL","62701","2024-01-15","2024-03-15","250"
```

#### Common Fields

- **company**: Employer name
- **address**: Physical address (may be empty)
- **city**: City name
- **state**: Two-letter state code
- **zip**: ZIP code (may be empty)
- **notice_date**: Date WARN notice was filed
- **effective_date**: Date of closure/layoff
- **employees**: Number of affected employees
- **layoff_type**: Type of layoff (optional)
- **county**: County name (optional)
- **naics_code**: Industry classification (optional)

---

## Core Components

### 1. CLI Module (`warn/cli.py`)

**Purpose**: Command-line interface entry point

**Key Functions**:
- `main()`: Click command handler

**Usage**:
```python
@click.command()
@click.argument("scrapers", nargs=-1)
@click.option("--data-dir", ...)
@click.option("--cache-dir", ...)
@click.option("--delete/--no-delete", ...)
@click.option("--log-level", "-l", ...)
def main(scrapers, data_dir, cache_dir, delete, log_level):
    """Scrape WARN Act notices."""
```

**Registration**: Registered in `setup.py` as `warn-scraper` command

---

### 2. Runner Module (`warn/runner.py`)

**Purpose**: High-level orchestration of scraping operations

**Key Class**: `Runner`

```python
class Runner:
    def __init__(self, data_dir, cache_dir):
        """Initialize runner with paths."""

    def scrape(self, state):
        """Dynamically import and run state scraper."""

    def delete(self):
        """Delete output and cache directories."""
```

**Responsibilities**:
- Dynamic import of state scrapers
- Directory creation/deletion
- Error handling and logging

---

### 3. Cache Module (`warn/cache.py`)

**Purpose**: File caching system to avoid redundant downloads

**Key Class**: `Cache`

```python
class Cache:
    def __init__(self, cache_dir):
        """Initialize cache with directory."""

    def write(self, filename, content):
        """Write content to cache file."""

    def read(self, filename):
        """Read content from cache file."""

    def download(self, filename, url, **kwargs):
        """Download URL and cache the result."""

    def path(self, filename):
        """Return full path to cached file."""

    def exists(self, filename):
        """Check if file exists in cache."""
```

**Usage Example**:
```python
from warn.cache import Cache

cache = Cache("/path/to/cache/ak/")
cache.download("data.html", "https://example.com/warn")
html = cache.read("data.html")
```

---

### 4. Utils Module (`warn/utils.py`)

**Purpose**: Shared utilities for HTTP, parsing, and file operations

**Key Functions**:

#### HTTP Operations
```python
def get_url(url, mode="html", delay=1, **kwargs):
    """Fetch URL with retries and configurable parsing."""
    # Supports: html, json, content, response modes
    # Automatic retries with tenacity
    # User-Agent rotation
```

#### File Parsing
```python
def parse_excel_url(url, cache_dir, filename, **kwargs):
    """Download and parse Excel file."""

def parse_pdf(pdf_path, pages="all"):
    """Extract text from PDF using pdfplumber."""
```

#### CSV Writing
```python
def write_dict_rows_to_csv(rows, out_dir, state):
    """Write list of dictionaries to CSV."""
    # Creates directories if needed
    # Writes headers automatically
    # Handles encoding
```

#### Directory Operations
```python
def create_directory(path):
    """Create directory if it doesn't exist."""
```

---

### 5. State Scrapers (`warn/scrapers/*.py`)

**Purpose**: Individual state-specific scraping logic

**Standard Interface**:
```python
def scrape(data_dir=None, cache_dir=None):
    """
    Scrape WARN notices for this state.

    Args:
        data_dir: Output directory for CSV
        cache_dir: Cache directory for downloads
    """
    # 1. Initialize cache
    cache = Cache(cache_dir)

    # 2. Download/fetch data
    html = cache.download("data.html", SOURCE_URL)

    # 3. Parse data
    soup = BeautifulSoup(html, "html.parser")
    rows = []
    for row in soup.find_all("tr"):
        # Extract fields
        rows.append({
            "company": ...,
            "notice_date": ...,
            # etc.
        })

    # 4. Write to CSV
    write_dict_rows_to_csv(rows, data_dir, STATE_CODE)
```

**Scraper Complexity Levels**:

- **Simple** (e.g., Iowa): Direct Excel download
- **Medium** (e.g., Alaska): HTML parsing with pagination
- **Complex** (e.g., California): Multi-format (PDF, Excel, HTML)
- **Advanced** (e.g., Colorado): Google Sheets + historical links

---

### 6. Platform Abstraction (`warn/platforms/job_center/`)

**Purpose**: Reusable scraper for JobCenter-based state websites

**Supported States**: AZ, DE, KS, ME, OK, VT

**Key Class**: `JobCenterSite`

```python
from warn.platforms.job_center import JobCenterSite

class JobCenterSite:
    def __init__(self, state_code, cache):
        """Initialize with state code and cache."""

    def scrape(self, data_dir, start_date=None):
        """Scrape WARN notices from JobCenter site."""
        # Handles date-based search
        # Pagination support
        # Detail page extraction
```

**Usage Example** (Arizona):
```python
from warn.cache import Cache
from warn.platforms.job_center import JobCenterSite

def scrape(data_dir=None, cache_dir=None):
    cache = Cache(cache_dir)
    site = JobCenterSite("az", cache)
    site.scrape(data_dir)
```

---

## Data Flow

### Complete Execution Flow

```
1. User invokes CLI
   $ warn-scraper AK CA
         │
         ▼
2. CLI parses arguments
   - States: ["AK", "CA"]
   - data_dir: ~/.warn-scraper/exports
   - cache_dir: ~/.warn-scraper/cache
         │
         ▼
3. Runner initializes
   - Creates directories if needed
   - Sets up logging
         │
         ▼
4. For each state:
   a) Dynamic import: warn.scrapers.ak
   b) Call: ak.scrape(data_dir, cache_dir)
         │
         ▼
5. State scraper execution:
   a) Initialize Cache(cache_dir/ak/)
   b) Download source data
      - Check cache first
      - Fetch if missing/stale
   c) Parse data
      - HTML: BeautifulSoup
      - PDF: pdfplumber
      - Excel: openpyxl
   d) Normalize to dictionaries
   e) Write CSV
         │
         ▼
6. Output written
   ~/.warn-scraper/exports/ak.csv
   ~/.warn-scraper/exports/ca.csv
```

### Caching Strategy

**Cache Hit Flow**:
```
1. scraper requests file "data.html"
2. Cache checks: ~/.warn-scraper/cache/ak/data.html
3. File exists → return cached content
4. No HTTP request made
```

**Cache Miss Flow**:
```
1. scraper requests file "data.html"
2. Cache checks: file doesn't exist
3. Cache downloads from URL
4. Saves to ~/.warn-scraper/cache/ak/data.html
5. Returns content
```

**Benefits**:
- Reduces load on state servers
- Speeds up re-runs during development
- Enables offline testing

---

## Scraper Development

### Adding a New State Scraper

#### Step 1: Create Scraper File

```bash
touch warn/scrapers/xx.py  # Replace XX with state code
```

#### Step 2: Implement Scraper

```python
"""
XX scraper for WARN notices.
"""
from pathlib import Path
from warn.cache import Cache
from warn.utils import get_url, write_dict_rows_to_csv

# Constants
STATE_CODE = "xx"
SOURCE_URL = "https://example.com/warn-notices"


def scrape(data_dir=None, cache_dir=None):
    """
    Scrape WARN notices for State XX.

    Args:
        data_dir: Output directory for CSV (default: ~/.warn-scraper/exports)
        cache_dir: Cache directory (default: ~/.warn-scraper/cache)
    """
    # Set up paths
    if cache_dir is None:
        cache_dir = Path.home() / ".warn-scraper" / "cache" / STATE_CODE
    if data_dir is None:
        data_dir = Path.home() / ".warn-scraper" / "exports"

    # Initialize cache
    cache = Cache(str(cache_dir))

    # Download data
    html = cache.download("source.html", SOURCE_URL)

    # Parse data
    soup = BeautifulSoup(html, "html.parser")
    rows = []

    for row in soup.select("table.warn-data tr"):
        # Extract fields
        cells = row.find_all("td")
        if len(cells) < 5:
            continue

        rows.append({
            "company": cells[0].text.strip(),
            "city": cells[1].text.strip(),
            "notice_date": cells[2].text.strip(),
            "effective_date": cells[3].text.strip(),
            "employees": cells[4].text.strip(),
        })

    # Write output
    write_dict_rows_to_csv(rows, data_dir, STATE_CODE)
```

#### Step 3: Add Tests

```python
# tests/test_xx.py
from warn.scrapers import xx

def test_xx_scraper(tmp_path):
    """Test XX scraper."""
    data_dir = tmp_path / "data"
    cache_dir = tmp_path / "cache"

    xx.scrape(str(data_dir), str(cache_dir))

    output_file = data_dir / "xx.csv"
    assert output_file.exists()
```

#### Step 4: Add Documentation

```markdown
<!-- docs/scrapers/xx.md -->
# XX

## Source

- **URL**: https://example.com/warn-notices
- **Format**: HTML table
- **Update Frequency**: Weekly
- **Fields Available**: company, city, notice_date, effective_date, employees

## Notes

- Data goes back to 2020
- No pagination required
- All dates in MM/DD/YYYY format

## Author

Your Name <your.email@example.com>
```

#### Step 5: Test and Verify

```bash
# Run scraper
warn-scraper XX -l DEBUG

# Check output
cat ~/.warn-scraper/exports/xx.csv

# Run tests
pipenv run pytest tests/test_xx.py

# Run linting
make lint
```

### Common Scraping Patterns

#### Pattern 1: Simple HTML Table

```python
from bs4 import BeautifulSoup

html = cache.download("data.html", SOURCE_URL)
soup = BeautifulSoup(html, "html.parser")

rows = []
for tr in soup.select("table#warn-data tbody tr"):
    cells = tr.find_all("td")
    rows.append({
        "company": cells[0].text.strip(),
        "city": cells[1].text.strip(),
        # ...
    })
```

#### Pattern 2: Excel File

```python
from warn.utils import parse_excel_url

workbook = parse_excel_url(
    EXCEL_URL,
    cache_dir,
    "data.xlsx"
)

rows = []
for row in workbook.active.iter_rows(min_row=2):  # Skip header
    rows.append({
        "company": row[0].value,
        "city": row[1].value,
        # ...
    })
```

#### Pattern 3: PDF Parsing

```python
from warn.utils import parse_pdf

pdf_path = cache.download("notices.pdf", PDF_URL)
pages = parse_pdf(pdf_path)

rows = []
for page in pages:
    text = page.extract_text()
    # Parse text with regex or string operations
    # ...
```

#### Pattern 4: Pagination

```python
page = 1
rows = []

while True:
    url = f"{BASE_URL}?page={page}"
    html = cache.download(f"page_{page}.html", url)
    soup = BeautifulSoup(html, "html.parser")

    table_rows = soup.select("table tr")
    if not table_rows:
        break  # No more pages

    for tr in table_rows:
        # Parse row
        rows.append({...})

    page += 1
```

#### Pattern 5: JavaScript-Rendered Content (Selenium)

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

options = webdriver.ChromeOptions()
options.add_argument("--headless")

driver = webdriver.Chrome(options=options)
driver.get(SOURCE_URL)

# Wait for content to load
time.sleep(5)

# Extract data
elements = driver.find_elements(By.CSS_SELECTOR, ".warn-row")
rows = []
for elem in elements:
    rows.append({
        "company": elem.find_element(By.CLASS_NAME, "company").text,
        # ...
    })

driver.quit()
```

### Best Practices

1. **Always use caching**: Avoid hitting state servers repeatedly
2. **Handle missing fields**: Use `.get()` or try/except for optional fields
3. **Normalize dates**: Convert to consistent format (YYYY-MM-DD)
4. **Strip whitespace**: Use `.strip()` on all text fields
5. **Add logging**: Use `logger.info()` for debugging
6. **Error handling**: Gracefully handle parsing errors
7. **Test with real data**: Run scraper before submitting PR

---

## Testing

### Running Tests

```bash
# Run all tests
pipenv run pytest

# Run with coverage
pipenv run coverage run setup.py test
pipenv run coverage report -m

# Run specific test file
pipenv run pytest tests/test_cache.py

# Run specific test
pipenv run pytest tests/test_cache.py::test_write

# Run with verbose output
pipenv run pytest -v

# Run with debug logging
pipenv run pytest -v -s
```

### Test Structure

```
tests/
├── conftest.py              # Shared fixtures
├── test_cache.py            # Cache module tests
├── test_job_center.py       # JobCenter platform tests
├── test_openpyxl.py         # Excel parsing tests
├── test_delete.py           # Directory deletion tests
└── fixtures/                # Test data
    ├── sample.html
    ├── sample.xlsx
    └── ...
```

### Common Fixtures

```python
@pytest.fixture
def warn_scraper_dir(tmp_path):
    """Temporary directory for scraper output."""
    return tmp_path / ".warn-scraper"

@pytest.fixture
def cache_dir(warn_scraper_dir):
    """Cache directory fixture."""
    return warn_scraper_dir / "cache" / "test"

@pytest.fixture
def copy_html_to_cache(cache_dir):
    """Copy HTML fixtures to cache."""
    # Implementation
```

### Writing Tests

```python
import pytest
from warn.scrapers import xx

def test_xx_scraper(tmp_path):
    """Test XX state scraper."""
    data_dir = tmp_path / "data"
    cache_dir = tmp_path / "cache"

    # Run scraper
    xx.scrape(str(data_dir), str(cache_dir))

    # Verify output exists
    output_file = data_dir / "xx.csv"
    assert output_file.exists()

    # Verify content
    with open(output_file) as f:
        content = f.read()
        assert "company" in content
        assert len(content.splitlines()) > 1  # Header + data
```

### VCR Cassettes

For scrapers that make HTTP requests, use VCR cassettes to record responses:

```python
import pytest
import vcr

@vcr.use_cassette("tests/fixtures/vcr_cassettes/xx.yaml")
def test_xx_with_vcr():
    """Test with recorded HTTP responses."""
    from warn.scrapers import xx
    xx.scrape()
```

---

## Contributing

### Development Workflow

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/new-state-scraper
   ```
3. **Make changes**
4. **Run tests and linting**
   ```bash
   make test
   make lint
   make mypy
   ```
5. **Commit changes**
   ```bash
   git add .
   git commit -m "Add XX state scraper"
   ```
6. **Push and create PR**
   ```bash
   git push origin feature/new-state-scraper
   ```

### Code Quality Standards

#### Pre-commit Hooks

Install pre-commit hooks to automatically check code quality:

```bash
pipenv run pre-commit install
```

Hooks include:
- **black**: Code formatting
- **isort**: Import sorting
- **flake8**: Linting
- **mypy**: Type checking

#### Manual Quality Checks

```bash
# Format code
make format

# Run linter
make lint

# Type checking
make mypy

# Run all tests
make test

# Generate coverage report
make coverage
```

### Contribution Guidelines

1. **Add tests**: All new scrapers must have tests
2. **Document scrapers**: Add docs/scrapers/XX.md
3. **Follow conventions**: Use existing scrapers as templates
4. **Handle errors gracefully**: Don't let scrapers crash
5. **Use logging**: Add informative log messages
6. **Keep it simple**: Prefer readability over cleverness
7. **Update documentation**: Keep docs in sync with code

### Pull Request Checklist

- [ ] Tests pass locally
- [ ] Linting passes (black, flake8, mypy)
- [ ] Documentation added/updated
- [ ] Scraper tested against live source
- [ ] CSV output validated
- [ ] Commit messages are clear
- [ ] PR description explains changes

---

## Troubleshooting

### Common Issues

#### 1. Import Error: Module Not Found

**Problem**: `ModuleNotFoundError: No module named 'warn'`

**Solution**:
```bash
# Install in development mode
pip install -e .

# Or with pipenv
pipenv install
```

#### 2. Cache Permission Errors

**Problem**: `PermissionError: [Errno 13] Permission denied: '~/.warn-scraper'`

**Solution**:
```bash
# Create directory with correct permissions
mkdir -p ~/.warn-scraper
chmod 755 ~/.warn-scraper

# Or use custom directory
warn-scraper AK --data-dir /tmp/warn
```

#### 3. Selenium WebDriver Issues

**Problem**: `selenium.common.exceptions.WebDriverException: 'chromedriver' executable`

**Solution**:
```bash
# Install Chrome/Chromium
sudo apt-get install chromium-browser  # Linux
brew install --cask google-chrome      # macOS

# webdriver-manager should auto-download driver
# If not, manually install:
pip install webdriver-manager
```

#### 4. PDF Parsing Errors

**Problem**: `pdfplumber.exceptions.PDFSyntaxError`

**Solution**:
```python
# Some PDFs are malformed; try alternative parsing
from warn.utils import parse_pdf

try:
    pages = parse_pdf(pdf_path)
except Exception as e:
    logger.error(f"PDF parsing failed: {e}")
    # Fallback: Use different library or skip
```

#### 5. Excel File Encoding Issues

**Problem**: `UnicodeDecodeError` when parsing Excel

**Solution**:
```python
# Try different engine
workbook = parse_excel_url(
    url, cache_dir, "data.xlsx",
    engine="openpyxl"  # or "xlrd"
)
```

#### 6. Timeout Errors

**Problem**: `requests.exceptions.ReadTimeout`

**Solution**:
```python
# Increase timeout in get_url()
from warn.utils import get_url

html = get_url(url, timeout=60)  # Default is 30
```

### Debugging Tips

1. **Enable debug logging**:
   ```bash
   warn-scraper AK -l DEBUG
   ```

2. **Check cache contents**:
   ```bash
   ls -la ~/.warn-scraper/cache/ak/
   cat ~/.warn-scraper/cache/ak/data.html
   ```

3. **Inspect CSV output**:
   ```bash
   head -20 ~/.warn-scraper/exports/ak.csv
   ```

4. **Run scraper directly in Python**:
   ```python
   from warn.scrapers import ak
   ak.scrape()
   ```

5. **Use IPython for interactive debugging**:
   ```python
   from warn.cache import Cache
   cache = Cache("/tmp/test")
   html = cache.download("test.html", "https://example.com")

   from bs4 import BeautifulSoup
   soup = BeautifulSoup(html, "html.parser")
   # Experiment with selectors
   ```

### Getting Help

- **Documentation**: https://warn-scraper.readthedocs.io
- **GitHub Issues**: https://github.com/biglocalnews/warn-scraper/issues
- **Source Code**: https://github.com/biglocalnews/warn-scraper

---

## Appendix

### Supported States

As of the latest version, WARN Scraper supports:

| State | Code | Format | Platform |
|-------|------|--------|----------|
| Alaska | AK | HTML | Custom |
| Alabama | AL | Excel | Custom |
| Arkansas | AR | HTML | Custom |
| Arizona | AZ | HTML | JobCenter |
| California | CA | Multi | Custom |
| Colorado | CO | Sheets | Custom |
| Connecticut | CT | Excel | Custom |
| Delaware | DE | HTML | JobCenter |
| Florida | FL | PDF | Custom |
| Georgia | GA | HTML | Custom |
| Hawaii | HI | HTML | Custom |
| Iowa | IA | Excel | Custom |
| Idaho | ID | Excel | Custom |
| Illinois | IL | HTML | Custom |
| Indiana | IN | Excel | Custom |
| Kansas | KS | HTML | JobCenter |
| Kentucky | KY | Excel | Custom |
| Louisiana | LA | PDF | Custom |
| Massachusetts | MA | Excel | Custom |
| Maryland | MD | HTML | Custom |
| Maine | ME | HTML | JobCenter |
| Michigan | MI | Excel | Custom |
| Minnesota | MN | Excel | Custom |
| Missouri | MO | Excel | Custom |
| Mississippi | MS | PDF | Custom |
| Montana | MT | HTML | Custom |
| North Carolina | NC | Excel | Custom |
| Nebraska | NE | Excel | Custom |
| New Hampshire | NH | HTML | Custom |
| New Jersey | NJ | Excel | Custom |
| Nevada | NV | HTML | Custom |
| New York | NY | Excel | Custom |
| Ohio | OH | HTML | Custom |
| Oklahoma | OK | HTML | JobCenter |
| Oregon | OR | Excel | Custom |
| Pennsylvania | PA | Excel | Custom |
| Rhode Island | RI | Excel | Custom |
| South Carolina | SC | HTML | Custom |
| South Dakota | SD | PDF | Custom |
| Tennessee | TN | Excel | Custom |
| Texas | TX | HTML | Custom |
| Utah | UT | Excel | Custom |
| Virginia | VA | HTML | Custom |
| Vermont | VT | HTML | JobCenter |
| Washington | WA | Excel | Custom |
| Wisconsin | WI | Excel | Custom |
| West Virginia | WV | HTML | Custom |
| Wyoming | WY | Excel | Custom |

### API Reference

Full API documentation: https://warn-scraper.readthedocs.io/en/latest/reference.html

### Version History

See CHANGELOG.md for detailed version history.

### License

Apache 2.0 - See LICENSE file for details.
