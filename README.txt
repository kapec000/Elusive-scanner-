Elusive

High-performance asynchronous vulnerability scanner for Bug Bounty hunters.
Elusive is a fast, modular, and extensible security scanning framework designed for discovering Cross-Site Scripting (XSS) vulnerabilities and performing deep web crawling to map attack surfaces. Built on top of asyncio and aiohttp, it delivers concurrent, non-blocking scanning with intelligent context-aware payload analysis.

Features

XSS Detection Engine
  Context-aware payload reflection analysis (HTML attributes, JavaScript strings, DOM sinks, event handlers, rawtext tags)
  Multiple encoding bypasses: Base64, double/triple URL encoding, obfuscated trash padding
  Automatic severity classification (High / Medium / Low)
  Support for URL parameters, HTTP headers, and JSON body vectors

Web Crawler
  Recursive multi-threaded crawling with configurable depth
  Extracts forms, link parameters, JavaScript endpoints, and meta redirects
  Common path enumeration from a built-in wordlist (crawler.txt)
  Deduplication and normalization of discovered URLs

WAF Detection
  Passive fingerprinting via HTTP response headers and status codes
  Signature-based detection for Cloudflare, AWS WAF, Imperva, ModSecurity, Akamai, Sucuri, and more

Smart Reporting
  Real-time console output with color-coded severity levels
  JSON and CSV export support
  Deduplication of findings to eliminate noise

Installation

Elusive runs directly from source. No package installation required.

git clone <repository-url>
cd elusive
pip install -r requirements.txt   # aiohttp, beautifulsoup4, art

Usage

Elusive is executed via the main entry point elusive.py. All modules are invoked through command-line flags.

Basic XSS Scan (URL Parameter)

python elusive.py -t site.com --xss -p url:q --waf --delay 0.1 --timeout 1

Scans the q URL parameter for XSS reflections with WAF detection, 0.1s request delay, and 1-second global timeout.

XSS Scan on JSON Body

python elusive.py -t site.com --xss -p json:id,user_id --waf --delay 1 --timeout 5

Injects payloads into the id and user_id JSON fields. Useful for REST API endpoints.

XSS Scan on HTTP Headers

python elusive.py -t site.com --xss -p headers:User-Agent --delay 0.5

Tests header-based injection vectors.

Crawl-Only Mode

python elusive.py -t site.com --crawler --depth 3 --threads 20

Maps the target surface without active exploitation. Outputs crawler_report.json.

Full Scan (Crawler + XSS + WAF)

python elusive.py -t site.com --crawler --xss -p all --waf --depth 2 --threads 15 --delay 0.2 --output report.json

Performs deep reconnaissance followed by automated XSS testing across all discovered vectors.

Command-Line Arguments

Flag          Description                                  Example
-t            Target URL                                   site.com
--xss         Enable XSS scanning module                   --xss
--crawler     Enable web crawler module                    --crawler
--waf         Enable WAF detection                         --waf
-p            Scan vector and parameters                   url:q, json:id, headers:Referer, all
--method      HTTP method (GET/POST)                       --method POST
--encoder     Payload encoder                              base64, double-encode, triple-encode, obfuscated-trash
--depth       Crawler recursion depth                      --depth 2
--threads     Concurrent workers                           --threads 10
--delay       Request delay (fixed or range)               --delay 0.5, --delay 1-3
--timeout     Global scan timeout in seconds               --timeout 60
--proxy       HTTP/HTTPS proxy                             --proxy http://127.0.0.1:8080
--rotate-ua   Rotate User-Agent strings                    --rotate-ua yes
--headers     Custom headers (JSON format)                 --headers {"X-API-Key":"secret"}
--output      Save findings to file                        --output results.json
--verbose     Enable verbose request logging 

Architecture

elusive.py          Entry point and orchestrator
core/
  args_parser.py    CLI argument parsing (data/args.json)
  requester.py      Async HTTP client with session management
  reporter.py       Finding aggregation, dedup, and export
  waf_detector.py   WAF fingerprinting engine
exploits/
  xss/
    xss.py          XSS module launcher
    xss_engine.py   Scan orchestration and worker dispatch
    xss_generator.py Payload generation and encoding
    xss_checker.py  Context-aware reflection analysis
    xss.txt         Base payload wordlist
  crawler/
    crawler.py      Crawler module launcher
    crawler_engine.py Async crawl loop and common path checks
    crawler_generator.py URL generation and HTML extraction
    crawler_checker.py URL validation and parameter extraction
    crawler.txt     Common path wordlist

How It Works

1. Reconnaissance (optional): The crawler maps forms, URL parameters, JS endpoints, and meta redirects.
2. Payload Generation: The XSS generator loads payloads from xss.txt and applies the selected encoder.
3. Injection and Reflection: The engine sends requests and the checker analyzes responses for payload reflection.
4. Context Analysis: The checker classifies where the payload landed — HTML attribute, JavaScript string, event handler, DOM sink — and assigns severity.
5. Reporting: Findings are deduplicated, logged to console, and optionally exported to JSON/CSV.

Notes

- Elusive is designed for authorized penetration testing and bug bounty programs only.
- The PHP mutation module (--php) is currently non-functional and disabled.
- Always ensure you have explicit permission before scanning any target.
