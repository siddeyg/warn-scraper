# WARN Scraper - Claude AI Context

This document provides structured context for Claude AI to effectively work with the WARN Scraper codebase.

## Quick Project Summary

**WARN Scraper** is a Python CLI tool and library for scraping Worker Adjustment and Retraining Notification (WARN) Act notices from 39+ U.S. state government websites. It aggregates plant closing and mass layoff data into standardized CSV files for journalists and researchers.

**Sponsors**: Big Local News (Stanford University), LA Times Data Desk
**License**: Apache 2.0
**Language**: Python 3.9+

---

## Codebase Structure

```
warn-scraper/
├── warn/                          # Main package
│   ├── cli.py                    # CLI entry point (Click framework)
│   ├── runner.py                 # Orchestration (dynamic scraper loading)
│   ├── cache.py                  # File caching system
│   ├── utils.py                  # Shared utilities (HTTP, parsing, CSV)
│   ├── scrapers/                 # 42 state-specific scrapers
│   │   ├── ak.py, ca.py, tx.py  # Individual state modules
│   │   └── ...
│   └── platforms/                # Reusable scraper platforms
│       └── job_center/           # JobCenter abstraction (6 states)
├── tests/                         # Pytest test suite
├── docs/                          # Sphinx documentation
├── .github/workflows/            # CI/CD (GitHub Actions)
└── setup.py                      # Package configuration
```

---

## Key File Locations

### Core Modules (Most Important)

| File | Lines | Purpose | When to Modify |
|------|-------|---------|----------------|
| `warn/cli.py` | 79 | CLI entry point | Adding CLI options |
| `warn/runner.py` | 64 | Orchestrator | Changing scraper loading logic |
| `warn/cache.py` | 174 | Caching system | Cache behavior changes |
| `warn/utils.py` | 352 | Shared utilities | HTTP, parsing, CSV helpers |

### State Scrapers (Examples)

| File | Lines | Complexity | Notes |
|------|-------|------------|-------|
| `warn/scrapers/ia.py` | 76 | Simple | Good template for Excel sources |
| `warn/scrapers/ak.py` | ~100 | Medium | HTML table parsing |
| `warn/scrapers/ca.py` | 200+ | Complex | Multi-format (PDF, Excel, HTML) |
| `warn/scrapers/fl.py` | 200+ | Complex | PDF extraction + pagination |

### Platform Abstractions

| File | Purpose |
|------|---------|
| `warn/platforms/job_center/site.py` | JobCenter scraper class (used by AZ, DE, KS, ME, OK, VT) |
| `warn/platforms/job_center/urls.py` | URL mappings for JobCenter states |

### Configuration

| File | Purpose |
|------|---------|
| `setup.py` | Package metadata, dependencies, entry points |
| `Pipfile` | Dependency management (Pipenv) |
| `Makefile` | Dev commands (test, lint, format) |
| `.pre-commit-config.yaml` | Code quality hooks (black, flake8, mypy) |

---

## Architecture Patterns

### 1. Plugin Architecture
Each state is a separate module with a standard `scrape()` function:

```python
def scrape(data_dir=None, cache_dir=None):
    """Scrape WARN notices for this state."""
    # 1. Initialize cache
    # 2. Download/fetch data
    # 3. Parse data
    # 4. Write CSV
```

### 2. Caching Strategy
- Raw downloads cached to `~/.warn-scraper/cache/{state}/`
- Avoids redundant HTTP requests
- Speeds up development and re-runs

### 3. Standardized Output
All scrapers produce CSV files with consistent schema:
- **Location**: `~/.warn-scraper/exports/{state}.csv`
- **Common fields**: company, city, state, notice_date, effective_date, employees

### 4. Dynamic Loading
`Runner` dynamically imports scrapers by state code:
```python
module = importlib.import_module(f"warn.scrapers.{state.lower()}")
module.scrape(data_dir, cache_dir)
```

---

## Common Tasks & Workflows

### Task 1: Add a New State Scraper

**Files to Create/Modify**:
1. `warn/scrapers/xx.py` - New scraper module
2. `tests/test_xx.py` - Tests for scraper
3. `docs/scrapers/xx.md` - Documentation

**Template**:
```python
"""XX scraper for WARN notices."""
from pathlib import Path
from warn.cache import Cache
from warn.utils import get_url, write_dict_rows_to_csv

STATE_CODE = "xx"
SOURCE_URL = "https://example.com/warn"

def scrape(data_dir=None, cache_dir=None):
    # Setup paths
    if cache_dir is None:
        cache_dir = Path.home() / ".warn-scraper" / "cache" / STATE_CODE
    if data_dir is None:
        data_dir = Path.home() / ".warn-scraper" / "exports"

    # Initialize cache
    cache = Cache(str(cache_dir))

    # Download and parse
    html = cache.download("source.html", SOURCE_URL)
    # ... parsing logic ...

    # Write output
    write_dict_rows_to_csv(rows, data_dir, STATE_CODE)
```

### Task 2: Fix a Broken Scraper

**Common Issues**:
- **HTML structure changed**: Update CSS selectors in parsing logic
- **URL changed**: Update SOURCE_URL constant
- **New fields added**: Update field extraction and CSV mapping
- **Pagination changed**: Update pagination logic

**Debugging Steps**:
1. Run with debug logging: `warn-scraper XX -l DEBUG`
2. Check cached HTML: `cat ~/.warn-scraper/cache/xx/source.html`
3. Test parsing interactively:
   ```python
   from warn.scrapers import xx
   xx.scrape()
   ```

### Task 3: Update Shared Utilities

**File**: `warn/utils.py`

**Common Utilities**:
- `get_url()` - HTTP requests with retries
- `parse_excel_url()` - Download and parse Excel
- `parse_pdf()` - Extract text from PDFs
- `write_dict_rows_to_csv()` - CSV writer

**When to Modify**:
- Adding new parsing methods
- Changing HTTP retry logic
- Updating CSV output format (affects all scrapers!)

### Task 4: Run Tests

**Commands**:
```bash
# All tests
pipenv run pytest

# Specific test
pipenv run pytest tests/test_cache.py

# With coverage
pipenv run coverage run setup.py test
pipenv run coverage report
```

### Task 5: Update Documentation

**Files**:
- `docs/scrapers/*.md` - Individual scraper docs
- `docs/sources.md` - Auto-generated dashboard
- `docs/usage.md` - Usage examples
- `README.md` - Main readme

**Auto-Generation**:
```bash
# Regenerate sources dashboard
python setup.py tally
```

---

## Technology Stack & Dependencies

### Core Dependencies
- **Click**: CLI framework
- **Requests**: HTTP client
- **BeautifulSoup4**: HTML parsing
- **PDFPlumber**: PDF extraction
- **openpyxl/xlrd**: Excel parsing
- **Selenium**: Browser automation (for JS-heavy sites)
- **Tenacity**: Retry logic

### Dev Dependencies
- **Pytest**: Testing framework
- **pytest-vcr**: HTTP response recording
- **black**: Code formatting
- **flake8**: Linting
- **mypy**: Type checking
- **Sphinx**: Documentation

### Optional Dependencies
- **Zyte**: Web proxy for JavaScript rendering (requires API key)

---

## Data Flow Diagram

```
User Command
    ↓
CLI (warn/cli.py)
    ↓
Runner (warn/runner.py)
    ↓
State Scraper (warn/scrapers/xx.py)
    ↓
┌───────────┬────────────┬────────────┐
│   Cache   │   Utils    │  Parsing   │
│ (cache.py)│ (utils.py) │ (BS4, PDF) │
└───────────┴────────────┴────────────┘
    ↓
CSV Output (~/.warn-scraper/exports/xx.csv)
```

---

## Common Scraping Patterns

### Pattern 1: Simple HTML Table
```python
from bs4 import BeautifulSoup

html = cache.download("data.html", SOURCE_URL)
soup = BeautifulSoup(html, "html.parser")

rows = []
for tr in soup.select("table tbody tr"):
    cells = tr.find_all("td")
    rows.append({
        "company": cells[0].text.strip(),
        "city": cells[1].text.strip(),
        "notice_date": cells[2].text.strip(),
    })
```

### Pattern 2: Excel File
```python
from warn.utils import parse_excel_url

workbook = parse_excel_url(EXCEL_URL, cache_dir, "data.xlsx")

rows = []
for row in workbook.active.iter_rows(min_row=2):  # Skip header
    rows.append({
        "company": row[0].value,
        "city": row[1].value,
    })
```

### Pattern 3: PDF Parsing
```python
from warn.utils import parse_pdf

pdf_path = cache.download("notices.pdf", PDF_URL)
pages = parse_pdf(pdf_path)

for page in pages:
    text = page.extract_text()
    # Parse with regex or string operations
```

### Pattern 4: Pagination
```python
page = 1
rows = []

while True:
    url = f"{BASE_URL}?page={page}"
    html = cache.download(f"page_{page}.html", url)
    soup = BeautifulSoup(html, "html.parser")

    table_rows = soup.select("table tr")
    if not table_rows:
        break

    for tr in table_rows:
        rows.append({...})

    page += 1
```

### Pattern 5: Selenium (JavaScript-Heavy Sites)
```python
from selenium import webdriver

options = webdriver.ChromeOptions()
options.add_argument("--headless")

driver = webdriver.Chrome(options=options)
driver.get(SOURCE_URL)

elements = driver.find_elements(By.CSS_SELECTOR, ".warn-row")
for elem in elements:
    rows.append({
        "company": elem.find_element(By.CLASS_NAME, "company").text,
    })

driver.quit()
```

---

## Important Conventions

### Code Style
- **Formatting**: black (line length 88)
- **Imports**: isort (sorted automatically)
- **Docstrings**: Google style
- **Type hints**: Preferred but not required

### Naming Conventions
- **State code**: Two-letter uppercase (e.g., "AK", "CA")
- **File names**: Lowercase state code (e.g., `ak.py`, `ca.py`)
- **Function names**: Snake case (e.g., `scrape()`, `parse_excel_url()`)
- **Constants**: Uppercase (e.g., `SOURCE_URL`, `STATE_CODE`)

### CSV Output Schema
**Required fields**:
- `company` (string)
- `city` (string)
- `state` (two-letter code)
- `notice_date` (date string)
- `effective_date` (date string)
- `employees` (integer or string)

**Optional fields**:
- `address`, `zip`, `county`, `naics_code`, `layoff_type`

**Format**: UTF-8 CSV with headers

---

## Testing Guidelines

### Test File Structure
```python
import pytest
from warn.scrapers import xx

def test_xx_scraper(tmp_path):
    """Test XX state scraper."""
    data_dir = tmp_path / "data"
    cache_dir = tmp_path / "cache"

    xx.scrape(str(data_dir), str(cache_dir))

    output = data_dir / "xx.csv"
    assert output.exists()
```

### Fixtures (conftest.py)
- `warn_scraper_dir`: Temp directory for output
- `cache_dir`: Temp cache directory
- `copy_html_to_cache`: Pre-populate cache with fixtures

### VCR Cassettes
For HTTP-dependent tests, use VCR to record/replay responses:
```python
import vcr

@vcr.use_cassette("tests/fixtures/vcr_cassettes/xx.yaml")
def test_with_vcr():
    from warn.scrapers import xx
    xx.scrape()
```

---

## Development Commands

```bash
# Run scraper
warn-scraper AK

# Debug mode
warn-scraper AK -l DEBUG

# Run tests
make test

# Run linter
make lint

# Format code
make format

# Type checking
make mypy

# Build documentation
make serve-docs

# Update sources dashboard
make tally-sources
```

---

## Git Workflow

### Current Branch
`claude/project-documentation-01NQ33FXQZ9Y3s9C8erwsQrB`

### Commit Guidelines
- **Format**: Conventional commits preferred
- **Examples**:
  - `feat: Add XX state scraper`
  - `fix: Update CA parsing logic`
  - `docs: Update usage examples`
  - `test: Add tests for JobCenter platform`

### Recent Commits
1. `aaa1098` - Merge branch 'main'
2. `5b7d4b3` - Patch CO
3. `bdc9250` - Merge PR #734 (CT scraper)
4. `93d465b` - Rebuild CT #733
5. `2aa348b` - Patch KY header problem

---

## Common Troubleshooting

### Issue: Scraper Returns Empty Results
**Diagnosis**:
1. Check if source URL changed
2. Verify HTML structure with browser DevTools
3. Check cache: `cat ~/.warn-scraper/cache/xx/source.html`
4. Test selectors in Python REPL

### Issue: PDF Parsing Fails
**Solutions**:
- Try different PDF library (PyPDF2, pdfminer.six)
- Check if PDF is scanned image (requires OCR)
- Verify PDF is downloadable: `curl -O URL`

### Issue: Excel File Won't Parse
**Solutions**:
- Try different engine: `engine='openpyxl'` or `engine='xlrd'`
- Check file format (xlsx vs xls)
- Verify download succeeded: `ls -lh ~/.warn-scraper/cache/xx/`

---

## Environment Variables

```bash
# Custom output directory
export WARN_OUTPUT_DIR=/path/to/output

# Custom cache directory
export WARN_ETL_DIR=/path/to/cache

# Zyte API key (optional)
export ZYTE_API_KEY=your_key_here
```

---

## API Reference

### Cache Class
```python
from warn.cache import Cache

cache = Cache("/path/to/cache")
cache.download("file.html", "https://example.com")
cache.read("file.html")
cache.exists("file.html")
cache.path("file.html")
```

### Utils Functions
```python
from warn.utils import (
    get_url,              # Fetch URL with retries
    parse_excel_url,      # Download + parse Excel
    parse_pdf,            # Extract PDF text
    write_dict_rows_to_csv,  # Write CSV output
    create_directory,     # Create dir if needed
)
```

### Runner Class
```python
from warn.runner import Runner

runner = Runner(data_dir="/path", cache_dir="/path")
runner.scrape("AK")
runner.delete()  # Clean up directories
```

---

## Key Insights for AI Assistants

### When Adding New Scrapers
1. **Always follow existing patterns**: Look at similar scrapers (Excel → `ia.py`, HTML → `ak.py`, PDF → `fl.py`)
2. **Use caching**: Every HTTP request should go through `cache.download()`
3. **Normalize dates**: Convert to YYYY-MM-DD if possible
4. **Handle missing data**: Use `.get()` or try/except for optional fields
5. **Test with real data**: Run against live source before committing

### When Debugging
1. **Enable debug logging**: `-l DEBUG` flag
2. **Check cache first**: Look at cached HTML/Excel files
3. **Use REPL**: Test parsing logic interactively
4. **Verify selectors**: Use browser DevTools to check CSS selectors

### When Modifying Core Modules
1. **runner.py**: Changes affect all scrapers (test thoroughly!)
2. **utils.py**: Breaking changes impact 42 scrapers
3. **cache.py**: Test with multiple scrapers to verify
4. **cli.py**: Update help text and documentation

### Code Quality Checklist
- [ ] Tests pass: `make test`
- [ ] Linting passes: `make lint`
- [ ] Type checking passes: `make mypy`
- [ ] Code formatted: `make format`
- [ ] Documentation updated
- [ ] CSV output validated

---

## Resources

- **GitHub**: https://github.com/biglocalnews/warn-scraper
- **Documentation**: https://warn-scraper.readthedocs.io
- **PyPI**: https://pypi.org/project/warn-scraper/
- **Issues**: https://github.com/biglocalnews/warn-scraper/issues

---

## Quick Reference: State Scraper Count

| Status | Count |
|--------|-------|
| **Active scrapers** | 39 |
| **Template/stub scrapers** | 3 |
| **Total state files** | 42 |
| **JobCenter platform** | 6 states (AZ, DE, KS, ME, OK, VT) |
| **Custom scrapers** | 36 states |

---

## Project Statistics

- **Total Python files**: 62
- **Lines of code**: ~5,806 (scrapers only)
- **Average scraper size**: 60-250 lines
- **Test files**: 5
- **Documentation files**: 25+
- **Supported states**: 39+

---

## Notes for Claude

This is an **active, production codebase** maintained by Stanford and LA Times. When making changes:

1. **Test thoroughly** - Journalists rely on this data
2. **Don't break existing scrapers** - 39 states depend on core modules
3. **Follow conventions** - Consistency is critical across 42 scrapers
4. **Document changes** - Update both code comments and docs/
5. **Use existing patterns** - Don't reinvent the wheel

The project prioritizes **reliability and maintainability** over cleverness. Simple, readable code that works is better than complex, optimized code that breaks.
