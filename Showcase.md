# **ESTROSEC Python Logger Module (Built from Scratch with PROCEDURAL)**

## Table of Contents

- [[Overview](https://github.com/estrosec/PRJ000---Python-Logger-Module---PROC---MVP/wiki/_new#overview)](#overview)  
- [[Features](https://github.com/estrosec/PRJ000---Python-Logger-Module---PROC---MVP/wiki/_new#features)](#features)  
- [[Showcase](https://github.com/estrosec/PRJ000---Python-Logger-Module---PROC---MVP/wiki/_new#showcase)](#showcase)  
- [[Usage](https://github.com/estrosec/PRJ000---Python-Logger-Module---PROC---MVP/wiki/_new#usage)](#usage)  
- [[Tech Stack](https://github.com/estrosec/PRJ000---Python-Logger-Module---PROC---MVP/wiki/_new#tech-stack)](#tech-stack)  
- [[Roadmap](https://github.com/estrosec/PRJ000---Python-Logger-Module---PROC---MVP/wiki/_new#roadmap)](#roadmap)  
- [[Resources](https://github.com/estrosec/PRJ000---Python-Logger-Module---PROC---MVP/wiki/_new#resources)](#resources)  

---

## Overview

This project is a **custom logging module** built from scratch in Python using Procedural programming.
It provides a **structured, extensible, and lightweight** way to capture, format, and store log messages across multiple output formats (console, file, and database).

---

## Features

Key highlights of **ESTROSEC’s Python Logger**:

* **Multi-Type Logging** — *TRACE, DEBUG, INFO, SUCCESS, WARNING, ERROR, FATAL*
* **Multi-Level Logging** — *ALL, HIGH, MEDIUM, LOW*
* **Multi-Output Logging** — *Console, File, SQLite Database*
* **Named Loggers** — *Create multiple loggers with custom names/categories*
* **Configurable File Logging** — *Choose custom file paths for `.log` files*
* **Toggleable Outputs** — *Enable/disable console, file, or DB logging dynamically*
* **Seamless Procedural Integration** — *Designed for easy integration into Procedural-based projects*
* **Lightweight & Reusable** — *Plug-and-play across Python projects*

---

## Showcase

### Console Logging

* Clean, modern formatting with **coloured output**
* Format: *\[LoggerName] \[Timestamp] \[Level] Message*

![Console Logging](https://i.imgur.com/Y7YJRVp.png)

### File Logging

* Same format as console logging (no colours)
* Stored in `.log` files for persistence

![File Logging](https://i.imgur.com/4r1EQzM.png)

### Database Logging (SQLite3)

* Logs stored in a structured SQLite database
* Data separated into columns for easy querying & analysis
* Current limitation: DB file stored in a fixed location (configurable in future roadmap)

![Database Logging](https://i.imgur.com/e5FytnU.png)

---

## Getting Started

### 1. Download the Code

[[Download the latest release](https://github.com/estrosec/PRJ000---Python-Logger-Module---PROC---MVP/releases/tag/Python)](https://github.com/estrosec/PRJ000---Python-Logger-Module---PROC---MVP/releases/tag/Python) to get the `logger.py` module.

### 2. Add to Your Project

Place the `logger.py` file in your project directory:

```
Your-Project/
 ├─ main.py
 └─ logger.py
```

### 3. Import the Logger

```python
import logger
```

---

## Usage

### Create a Logger

```python
log = logger.create_logger("MyLogger")
```

### Initialize the Logger

```python
logger.initialize_logger(log, True, True)
```

### Console Logging

```python
logger.fatal(log, "Testing Fatal Log Message %s %d %f" % ("Testing String Concat", 5, 5.5))
logger.error(log, "Testing Error Log Message %s %d %f" % ("Testing String Concat", 5, 5.5))
logger.warning(log, "Testing Warning Log Message %s %d %f" % ("Testing String Concat", 5, 5.5))
logger.success(log, "Testing Success Log Message %s %d %f" % ("Testing String Concat", 5, 5.5))
logger.information(log, "Testing Information Log Message %s %d %f" % ("Testing String Concat", 5, 5.5))
logger.debug(log, "Testing Debug Log Message %s %d %f" % ("Testing String Concat", 5, 5.5))
logger.trace(log, "Testing Trace Log Message %s %d %f" % ("Testing String Concat", 5, 5.5))
```

### Enable File Logging

```python
log.set_toggle_file_logging(True)
```

### Enable Database Logging

```python
logger.set_toggle_file_logging(log, True)
```

### Set File Path for Logs

```python
logger.set_file_path(log, "C:\\Users\\YourName\\logs")
```

### Control Log Levels

Available options:

* **ALL** — Logs all message types
* **HIGH** — Logs *FATAL, ERROR, WARNING, SUCCESS*
* **MEDIUM** — Logs *FATAL, ERROR, WARNING*
* **LOW** — Logs *FATAL, ERROR*

```python
logger.set_log_level(log, LogLevel.LOW)
```

---

## Tech Stack

* **Language:** Python 3
* **Modules:** `inspect`, `os`, `enum`, `datetime`, `sqlite3`
* **Tools:** PyCharm, DataGrip, GitHub, Git

---

## Roadmap

* SQLite Logging
* MySQL Logging
* Multi-threaded Logging
* Async Logging
* Custom Log Message Types

---