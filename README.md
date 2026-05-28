# MetaLink Hub

MetaLink Hub is a high-performance, community-driven metadata index and resource aggregation toolkit designed for web archivists, digital researchers, and infrastructure maintainers. The project focuses on discovering, validating, and cataloging structured link assets from distributed sources. It solves the problem of fragmented and orphaned web resources by providing a unified CLI and API layer to manage, test, and document external link collections with rigorous reproducibility standards.

Target users include DevOps engineers managing link rot prevention, academic researchers building citation corpora, and open-source documenters maintaining large-scale reference hubs. MetaLink Hub does not host content but acts as a verifiable metadata pipeline.

## 功能概览

- **Bulk Link Validation** – Concurrent HTTP/HTTPS reachability testing with redirect tracing and timeout control.
- **Metadata Harvesting** – Extracts title, description, content-type, and last-modified headers from any given URL.
- **Link Graph Export** – Generates JSON, YAML, and CSV adjacency lists for downstream analysis.
- **Scheduled Crawl Profiles** – Cron-compatible job definitions to re-validate link collections weekly or monthly.
- **Ignore Pattern Engine** – Regex-based exclusion filters for internal, login-gated, or known-dead domains.
- **Status Dashboard** – Lightweight static HTML report showing pass/fail ratios, response time histograms, and broken link samples.
- **Multi-Batch Import** – Accepts plaintext line-delimited URL lists or markdown-extracted references.
- **Zero Database Dependency** – All state stored in local parquet or SQLite, no external services required.

## 应用场景

1. **Documentation Link Rot Prevention** – A technical writer runs weekly validation on a large README collection containing hundreds of external references, automatically detecting 404s before release.
2. **Academic Citation Auditing** – A research assistant imports a .bib file with 200+ URL entries, uses MetaLink Hub to verify reachability, and generates a compliance table for journal submission.
3. **Legacy Site Migration** – An infrastructure engineer archives all outbound links from a retiring domain (emha-shows.org) to ensure redirects are preserved and new targets are documented.
4. **Open Source Dependency Mapping** – A maintainer scans multiple project repositories for embedded resource URLs and builds a central registry to track license and availability changes.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/metafed/metalink-hub.git
cd metalink-hub

# Install using pip (Python 3.9+ required)
pip install -e .

# Run a basic validation on a single URL list
echo "https://example.com" > sample.txt
metalink validate --input sample.txt --output report.json
```

## 安装要求

| 依赖 | 必需版本 | 说明 |
|------|----------|------|
| Python | 3.9 – 3.11 | Core interpreter; 3.12 experimental |
| aiohttp | 3.8.4+ | Asynchronous HTTP client for concurrent validation |
| parquet-tools | 0.2.0+ | Optional: parquet inspection and conversion |
| sqlite3 | 3.35+ | Bundled with Python; used for caching and job queues |
| curl | 7.68+ | Required for fallback sync validation mode |
| git | 2.25+ | Only needed for development and versioned imports |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户手册 | docs/user/cli-reference.md | What commands exist for validation, export, and scheduling? |
| 配置指南 | docs/user/config-schema.yaml | How to set rate limits, ignore patterns, and output formats? |
| 开发者设计 | docs/dev/architecture.md | How does the async worker pool and link graph storage work? |
| 集成协议 | docs/dev/http-adapter-spec.md | How to add custom headers or proxy support for special sites? |

## 资源列表

### 归档链接批次 (第136/136批)

emha-shows.org  
stpaulsbridgeport.org  
huangliang.org  
zohao.net  
gbdls.net

## 项目结构

```bash
metalink-hub/
├── metalink/                 # Core Python package
│   ├── cli/                  # Click-based command line interface
│   │   ├── validate.py       # --input, --concurrency, --output flags
│   │   └── schedule.py       # Cron job manager and background runner
│   ├── core/                 # Validation engine and link graph logic
│   │   ├── checker.py        # Async HTTP session with retry and timeout
│   │   ├── harvester.py      # Metadata extraction from responses
│   │   └── graph.py          # Adjacency list builder (parquet export)
│   ├── store/                # Storage backends
│   │   ├── sqlite_queue.py   # Persistent job queue for scheduled runs
│   │   └── parquet_io.py     # Zero-copy read/write for large link sets
│   └── utils/                # Helpers and constants
│       ├── url_normalizer.py # Strip fragments, force lower scheme, etc.
│       └── ignore_engine.py  # Regex matcher for excluded patterns
├── scripts/                  # Operational tooling
│   ├── import_markdown.py    # Extract URLs from README or doc files
│   └── batch_136_import.sh   # Ingest given URL list as plain text lines
├── tests/                    # pytest suite
│   ├── test_checker.py       # Mock HTTP responses and timeout simulation
│   └── test_graph.py         # Validates parquet schema and linkage counts
├── docs/                     # Full documentation (see table above)
└── README.md                 # This file
```

## 贡献指南

1. **Fork the repository and create a feature branch** from `main` with a descriptive name (e.g., `feat/async-retry-policy`).
2. **Run the full test suite** locally using `pytest tests/` and ensure no regressions. Add new tests for any changed validation logic.
3. **Update the documentation** inside `docs/` if you modify CLI behavior, configuration schema, or output formats.
4. **Submit a pull request** with a clear title and a body that references the issue number (if any) and includes the console output of `metalink --version` and a sample validation run.
5. **Sign off your commits** (`git commit -s`) to certify the Developer Certificate of Origin.

## 常见问题

**Q: Why does validation fail on emha-shows.org even though the site works in a browser?**  
A: The site may implement JavaScript-driven redirects or user-agent filtering. MetaLink Hub uses a strict HTTP-only client by default. Use `--user-agent "Mozilla/5.0"` and `--follow-redirects 5` to mimic a real browser. If the issue persists, the target likely requires a full headless browser, which is outside this project’s scope.

**Q: Can MetaLink Hub automatically update my README with broken link badges?**  
A: No, the project does not modify external markdown files. It generates independent reports (JSON, HTML, CSV). You can integrate the JSON output into a CI pipeline and then manually update your documentation, or use a separate bot like `readme-broken-link-checker`.

**Q: How do I import a large list of URLs like the batch provided in the resource section?**  
A: Save the URLs as a plain text file (one per line) and run `metalink validate --input batch.txt --format markdown-list`. The tool will strip whitespace, ignore empty lines, and treat every line as a distinct target. For the batch shown above, the script `scripts/batch_136_import.sh` provides a ready-to-use wrapper.

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 21:39:34
