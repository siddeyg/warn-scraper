# WARN Scraper - Documentation Index

Welcome to the WARN Scraper documentation. This index provides an organized overview of all available documentation resources.

---

## Overview

**WARN Scraper** is a Python CLI tool and library for scraping Worker Adjustment and Retraining Notification (WARN) Act notices from 39+ U.S. state government websites. It's maintained by Big Local News (Stanford University) and the LA Times Data Desk.

**Quick Links**:
- Repository: https://github.com/biglocalnews/warn-scraper
- Documentation: https://warn-scraper.readthedocs.io
- PyPI Package: https://pypi.org/project/warn-scraper/

---

## Documentation Structure

### 1. Main Documentation Files

#### 📘 [COMPREHENSIVE_DOCUMENTATION.md](./COMPREHENSIVE_DOCUMENTATION.md)
**Purpose**: Complete reference documentation for the entire project

**Contents**:
- Project overview and purpose
- Architecture and design patterns
- Installation and setup guide
- CLI and library usage examples
- Core component reference
- Scraper development guide
- Data flow explanations
- Testing infrastructure
- Contributing guidelines
- Troubleshooting guide
- API reference

**Who should read this**:
- New contributors
- Developers adding new scrapers
- Users who want deep understanding
- Maintainers

**Length**: ~15,000 words, 1000+ lines

---

#### 🤖 [claude.md](./claude.md)
**Purpose**: Structured context for AI assistants (Claude) working with the codebase

**Contents**:
- Quick project summary
- Codebase structure overview
- Key file locations and purposes
- Architecture patterns
- Common tasks and workflows
- Technology stack reference
- Data flow diagrams
- Common scraping patterns
- Code conventions
- Testing guidelines
- Development commands
- Troubleshooting tips
- AI-specific insights

**Who should read this**:
- AI assistants (Claude, GPT, etc.)
- Developers using AI coding tools
- Anyone wanting a quick reference guide

**Length**: ~5,000 words, 600+ lines

---

#### 📋 [DOCUMENTATION_INDEX.md](./DOCUMENTATION_INDEX.md) (This File)
**Purpose**: Navigation hub for all documentation

**Contents**:
- Overview of all documentation files
- Quick navigation by topic
- Documentation by user type
- File location reference

---

#### 🇩🇪 [ARTIKEL_WARN_SCRAPER_DE.md](./ARTIKEL_WARN_SCRAPER_DE.md)
**Purpose**: German-language article about the project (2000+ words)

**Contents**:
- Detailed explanation of WARN Act and its importance
- Project motivation and goals
- Technical architecture
- Use cases and impact
- Future development

**Who should read this**:
- German-speaking journalists and researchers
- European data journalism community
- Academic researchers studying employment data
- Anyone interested in open data projects

**Length**: ~2,000 words

---

### 2. Existing Project Documentation

#### 📖 [README.md](./README.md)
**Purpose**: Project homepage and quick start guide

**Contents**:
- Project description
- Installation instructions
- Basic usage examples
- Link to full documentation

**Who should read this**: Everyone (start here!)

---

#### 📚 [docs/](./docs/)
**Purpose**: Sphinx-generated documentation (hosted on ReadTheDocs)

**Key Files**:
- `docs/index.rst` - Documentation homepage
- `docs/usage.md` - Detailed usage guide
- `docs/contributing.rst` - Contribution guidelines
- `docs/sources.md` - Auto-generated scraper dashboard
- `docs/scrapers/*.md` - Individual state scraper documentation
- `docs/reference.rst` - API reference
- `docs/releasing.md` - Release process

**Who should read this**: All users and contributors

**Access**: https://warn-scraper.readthedocs.io

---

#### 📝 [CHANGELOG.md](./CHANGELOG.md) (if exists)
**Purpose**: Version history and release notes

**Who should read this**: Users tracking changes between versions

---

#### ⚖️ [LICENSE](./LICENSE)
**Purpose**: Apache 2.0 license

**Who should read this**: Anyone using or redistributing the code

---

## Quick Navigation by Topic

### Getting Started
1. [README.md](./README.md) - Start here
2. [COMPREHENSIVE_DOCUMENTATION.md § Installation](./COMPREHENSIVE_DOCUMENTATION.md#installation--setup)
3. [docs/usage.md](./docs/usage.md) - Detailed usage

### For Developers

#### Adding a New Scraper
1. [COMPREHENSIVE_DOCUMENTATION.md § Scraper Development](./COMPREHENSIVE_DOCUMENTATION.md#scraper-development)
2. [claude.md § Task 1: Add a New State Scraper](./claude.md#task-1-add-a-new-state-scraper)
3. [docs/contributing.rst](./docs/contributing.rst)

#### Understanding the Architecture
1. [COMPREHENSIVE_DOCUMENTATION.md § Architecture](./COMPREHENSIVE_DOCUMENTATION.md#architecture)
2. [claude.md § Architecture Patterns](./claude.md#architecture-patterns)
3. [claude.md § Data Flow Diagram](./claude.md#data-flow-diagram)

#### Fixing a Broken Scraper
1. [claude.md § Task 2: Fix a Broken Scraper](./claude.md#task-2-fix-a-broken-scraper)
2. [COMPREHENSIVE_DOCUMENTATION.md § Troubleshooting](./COMPREHENSIVE_DOCUMENTATION.md#troubleshooting)

#### Testing
1. [COMPREHENSIVE_DOCUMENTATION.md § Testing](./COMPREHENSIVE_DOCUMENTATION.md#testing)
2. [claude.md § Testing Guidelines](./claude.md#testing-guidelines)

#### Contributing
1. [COMPREHENSIVE_DOCUMENTATION.md § Contributing](./COMPREHENSIVE_DOCUMENTATION.md#contributing)
2. [docs/contributing.rst](./docs/contributing.rst)

### For AI Assistants
1. [claude.md](./claude.md) - Complete AI context
2. [claude.md § Key Insights for AI Assistants](./claude.md#key-insights-for-ai-assistants)

### For Journalists & Researchers
1. [README.md](./README.md) - Overview
2. [COMPREHENSIVE_DOCUMENTATION.md § Usage Guide](./COMPREHENSIVE_DOCUMENTATION.md#usage-guide)
3. [ARTIKEL_WARN_SCRAPER_DE.md](./ARTIKEL_WARN_SCRAPER_DE.md) - German article
4. [docs/sources.md](./docs/sources.md) - Available state data sources

### API Reference
1. [COMPREHENSIVE_DOCUMENTATION.md § Core Components](./COMPREHENSIVE_DOCUMENTATION.md#core-components)
2. [claude.md § API Reference](./claude.md#api-reference)
3. [docs/reference.rst](./docs/reference.rst) - Full API docs

---

## Documentation by User Type

### 👩‍💻 **New Developer**
**Goal**: Understand the project and make first contribution

**Reading Order**:
1. [README.md](./README.md) - Get overview
2. [COMPREHENSIVE_DOCUMENTATION.md](./COMPREHENSIVE_DOCUMENTATION.md) - Read sections 1-5
3. [docs/contributing.rst](./docs/contributing.rst) - Contribution workflow
4. [claude.md § Common Tasks](./claude.md#common-tasks--workflows) - Practical examples

---

### 🔧 **Experienced Contributor**
**Goal**: Add new scrapers or fix issues efficiently

**Reading Order**:
1. [claude.md](./claude.md) - Quick reference
2. [COMPREHENSIVE_DOCUMENTATION.md § Scraper Development](./COMPREHENSIVE_DOCUMENTATION.md#scraper-development)
3. Relevant scraper examples in `warn/scrapers/`

---

### 📰 **Journalist/Researcher**
**Goal**: Use the tool to gather WARN data

**Reading Order**:
1. [README.md](./README.md) - Install and basic usage
2. [COMPREHENSIVE_DOCUMENTATION.md § Usage Guide](./COMPREHENSIVE_DOCUMENTATION.md#usage-guide)
3. [docs/usage.md](./docs/usage.md) - Advanced usage
4. [docs/sources.md](./docs/sources.md) - Available states

---

### 🤖 **AI Assistant (Claude, GPT, etc.)**
**Goal**: Understand codebase to assist users

**Reading Order**:
1. [claude.md](./claude.md) - Structured context (read entire file)
2. [COMPREHENSIVE_DOCUMENTATION.md](./COMPREHENSIVE_DOCUMENTATION.md) - Deep reference
3. Relevant source files as needed

---

### 🌍 **German-Speaking Audience**
**Goal**: Learn about the project in German

**Reading Order**:
1. [ARTIKEL_WARN_SCRAPER_DE.md](./ARTIKEL_WARN_SCRAPER_DE.md) - Comprehensive German article
2. [README.md](./README.md) - Technical details (English)

---

### 🏛️ **Project Maintainer**
**Goal**: Manage releases, review PRs, update infrastructure

**Reading Order**:
1. [docs/releasing.md](./docs/releasing.md) - Release process
2. [COMPREHENSIVE_DOCUMENTATION.md](./COMPREHENSIVE_DOCUMENTATION.md) - All sections
3. [.github/workflows/](../.github/workflows/) - CI/CD configuration

---

## File Locations Quick Reference

| File | Location | Lines | Purpose |
|------|----------|-------|---------|
| **Comprehensive Docs** | `/COMPREHENSIVE_DOCUMENTATION.md` | 1000+ | Complete reference |
| **Claude Context** | `/claude.md` | 600+ | AI assistant guide |
| **This Index** | `/DOCUMENTATION_INDEX.md` | 400+ | Navigation hub |
| **German Article** | `/ARTIKEL_WARN_SCRAPER_DE.md` | 500+ | German overview |
| **README** | `/README.md` | 200+ | Project homepage |
| **Sphinx Docs** | `/docs/` | Multiple | Online documentation |
| **Core Module** | `/warn/` | 5000+ | Main package |
| **Tests** | `/tests/` | 500+ | Test suite |

---

## Topic Coverage Matrix

| Topic | Comprehensive Docs | claude.md | German Article | Sphinx Docs |
|-------|-------------------|-----------|----------------|-------------|
| Installation | ✅ Detailed | ✅ Brief | ✅ Overview | ✅ Yes |
| Architecture | ✅ In-depth | ✅ Summary | ✅ High-level | ✅ Yes |
| Usage Examples | ✅ Extensive | ✅ Quick ref | ✅ Use cases | ✅ Yes |
| API Reference | ✅ Complete | ✅ Quick ref | ❌ No | ✅ Yes |
| Scraper Development | ✅ Full guide | ✅ Workflows | ❌ No | ✅ Yes |
| Testing | ✅ Complete | ✅ Guidelines | ❌ No | ✅ Yes |
| Troubleshooting | ✅ Extensive | ✅ Common issues | ❌ No | ✅ Limited |
| Contributing | ✅ Full guide | ✅ Workflows | ❌ No | ✅ Yes |
| Project History | ❌ No | ❌ No | ✅ Yes | ❌ No |
| Use Cases | ✅ Brief | ❌ No | ✅ Extensive | ✅ Yes |
| German Language | ❌ No | ❌ No | ✅ Full | ❌ No |

---

## Search by Keyword

### Architecture
- [COMPREHENSIVE_DOCUMENTATION.md § Architecture](./COMPREHENSIVE_DOCUMENTATION.md#architecture)
- [claude.md § Architecture Patterns](./claude.md#architecture-patterns)

### Caching
- [COMPREHENSIVE_DOCUMENTATION.md § Cache Module](./COMPREHENSIVE_DOCUMENTATION.md#3-cache-module-warncachepy)
- [claude.md § Caching Strategy](./claude.md#2-caching-strategy)

### CLI Usage
- [COMPREHENSIVE_DOCUMENTATION.md § Usage Guide](./COMPREHENSIVE_DOCUMENTATION.md#usage-guide)
- [README.md](./README.md)

### Contributing
- [COMPREHENSIVE_DOCUMENTATION.md § Contributing](./COMPREHENSIVE_DOCUMENTATION.md#contributing)
- [docs/contributing.rst](./docs/contributing.rst)

### Data Flow
- [COMPREHENSIVE_DOCUMENTATION.md § Data Flow](./COMPREHENSIVE_DOCUMENTATION.md#data-flow)
- [claude.md § Data Flow Diagram](./claude.md#data-flow-diagram)

### Installation
- [COMPREHENSIVE_DOCUMENTATION.md § Installation](./COMPREHENSIVE_DOCUMENTATION.md#installation--setup)
- [README.md](./README.md)

### Scraping Patterns
- [COMPREHENSIVE_DOCUMENTATION.md § Common Scraping Patterns](./COMPREHENSIVE_DOCUMENTATION.md#common-scraping-patterns)
- [claude.md § Common Scraping Patterns](./claude.md#common-scraping-patterns)

### Testing
- [COMPREHENSIVE_DOCUMENTATION.md § Testing](./COMPREHENSIVE_DOCUMENTATION.md#testing)
- [claude.md § Testing Guidelines](./claude.md#testing-guidelines)

### Troubleshooting
- [COMPREHENSIVE_DOCUMENTATION.md § Troubleshooting](./COMPREHENSIVE_DOCUMENTATION.md#troubleshooting)
- [claude.md § Common Troubleshooting](./claude.md#common-troubleshooting)

---

## Contributing to Documentation

### Adding New Documentation
1. Create new file in project root or `docs/` directory
2. Update this index file
3. Add links in relevant sections
4. Update topic coverage matrix
5. Submit PR with documentation changes

### Documentation Standards
- **Markdown format**: Use GitHub-flavored Markdown
- **Clear headings**: Use hierarchical structure (H1, H2, H3)
- **Code examples**: Include syntax highlighting
- **Cross-references**: Link to related documentation
- **Keep updated**: Update docs when code changes

### File Naming Conventions
- **Main docs**: `UPPERCASE_WITH_UNDERSCORES.md`
- **Sphinx docs**: `lowercase-with-hyphens.md` or `.rst`
- **Language-specific**: Append language code (e.g., `_DE.md` for German)

---

## External Resources

### Official Links
- **GitHub Repository**: https://github.com/biglocalnews/warn-scraper
- **ReadTheDocs**: https://warn-scraper.readthedocs.io
- **PyPI Package**: https://pypi.org/project/warn-scraper/
- **Issue Tracker**: https://github.com/biglocalnews/warn-scraper/issues

### Related Projects
- **Big Local News**: https://biglocalnews.org
- **WARN Act Information**: https://www.dol.gov/agencies/eta/layoffs/warn

### Community
- **Discussions**: GitHub Discussions (if enabled)
- **Contributors**: See GitHub contributors page

---

## Maintenance Notes

### Last Updated
This index was created on 2024-11-17

### Maintenance Checklist
- [ ] Update when new documentation files are added
- [ ] Review quarterly for accuracy
- [ ] Verify all links work
- [ ] Update topic coverage matrix
- [ ] Add new sections as project evolves

### Documentation Owners
- Serdar Tumgoren (Stanford Lecturer)
- Ben Welsh (LA Times)
- Community contributors

---

## Quick Start Paths

### "I want to scrape WARN data for my state"
👉 [README.md](./README.md) → [COMPREHENSIVE_DOCUMENTATION.md § Usage Guide](./COMPREHENSIVE_DOCUMENTATION.md#usage-guide)

### "I want to add a new state scraper"
👉 [claude.md § Task 1](./claude.md#task-1-add-a-new-state-scraper) → [COMPREHENSIVE_DOCUMENTATION.md § Scraper Development](./COMPREHENSIVE_DOCUMENTATION.md#scraper-development)

### "Something broke and I need to fix it"
👉 [claude.md § Troubleshooting](./claude.md#common-troubleshooting) → [COMPREHENSIVE_DOCUMENTATION.md § Troubleshooting](./COMPREHENSIVE_DOCUMENTATION.md#troubleshooting)

### "I'm using AI to work with this codebase"
👉 [claude.md](./claude.md) (read entire file)

### "Ich möchte mehr über das Projekt erfahren" (German)
👉 [ARTIKEL_WARN_SCRAPER_DE.md](./ARTIKEL_WARN_SCRAPER_DE.md)

---

## Feedback

Found an issue with the documentation? Please:
1. Open an issue: https://github.com/biglocalnews/warn-scraper/issues
2. Submit a PR with corrections
3. Contact maintainers

---

**Thank you for using WARN Scraper!**

This project is maintained with ❤️ by Big Local News (Stanford University) and the LA Times Data Desk.
