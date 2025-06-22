# TenableSC API Toolkit Wiki

Welcome to the **TenableSC API Toolkit** project wiki. This toolkit is designed for automating data extraction from Tenable.sc using its REST API. It provides modular scripts for exporting vulnerabilities, downloading reports, retrieving users and dashboards, and more.

---

## Overview

This repository allows you to:

* Extract vulnerability data from the last 30 days
* Download previously completed reports
* List users registered in the Tenable.sc instance
* Retrieve dashboard metadata

Each feature is encapsulated in its own script under the `src/` directory and executed through a centralized launcher: `main.py`.

---

## Structure

```bash
.
├── main.py                     # Central launcher and dispatcher
├── requirements.txt            # Dependencies
├── src/
    ├── export_last_month_vulns.py
    ├── download_completed_reports.py
    ├── extract_users.py
    └── extract_dashboards.py

```

---

## About This Project

This toolkit is meant to serve teams working with Tenable.sc who require scripting capabilities to automate audit tasks, security report generation, and vulnerability tracking without using the official GUI.

The project is maintained by [h3st4k3r](https://github.com/h3st4k3r) and welcomes community contributions.

---

## License

MIT License. See LICENCE for more information.