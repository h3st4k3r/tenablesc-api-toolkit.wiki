# Vulns Module (export_last_month_vulns.py)

## Overview

The `vulns` module extracts vulnerabilities detected in the last 30 days from Tenable.sc using its REST API. The results are exported to a CSV file named `exportsc_vulns.csv`. All configuration (URL, API keys) is expected via environment variables.

## Location

**Path:** `src/export_last_month_vulns.py`

## Configuration

The script depends on two environment variables:

```bash
TENABLE_SC_URL       # Base URL to the Tenable.sc instance (e.g., https://sc.example.com)
TENABLE_SC_APIKEY    # API key string in format: accesskey=XXX; secretkey=YYY;
```

These are typically set by the central `main.py` dispatcher.

## Execution

```bash
python3 main.py vulns
```

This will internally invoke `export_last_month_vulns.py` and generate the CSV file in the working directory.

## API Call Structure

A `POST` request is sent to:

```
{TENABLE_SC_URL}/rest/analysis
```

The request body contains a query object with filters:

* `filterName: firstSeen`, `operator: =`, `value: 0:30` → restricts to last 30 days
* `filterName: repository`, `value: [ { "id": 1133 } ]` → restricts to a specific repo

Columns retrieved include CVEs, plugin metadata, scores (CVSS v2–v4), IP addresses, timestamps, and other asset vulnerability data.

## Output Structure

CSV file: `exportsc_vulns.csv`

Includes fields such as:

* `pluginName`
* `cve`
* `ipAddress`
* `cvssV3BaseScore`
* `description`
* `firstDiscovered`
* `lastObserved`
* `severity`
* `vulnPublicationDate`
* and \~50 more fields

Timestamps are converted to human-readable UTC format.

## Functions

* `fetch_all_results()`: Handles pagination and retrieves all results
* `flatten_json_fields()`: Extracts nested "name" values for readability
* `convert_timestamps()`: Converts UNIX timestamps to `%Y-%m-%d %H:%M:%S`

## Logs

Progress is printed to the console including pagination info, total records, and final export status.

Example:

```
Starting vulnerability extraction...
Requesting results from 0 to 999...
Results obtained in this page: 1000
Total records to extract: 1200
All records have been extracted.
Export to exportsc_vulns.csv completed.
```

## Limitations

* Repository ID is hardcoded (`1133`). May need adaptation per environment.
* API key must be valid and scoped for analysis export.
* The script ignores SSL validation (`verify=False`). This can be adjusted for production.

## Notes

* Designed for automation and batch export tasks.
* Easily adaptable to weekly/monthly reporting pipelines.
* Consider integration with pandas profiling or custom BI pipelines.

---

Last updated: June 2025
Author: h3st4k3r

