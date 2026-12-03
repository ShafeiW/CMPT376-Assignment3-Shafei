# LogLens
 
LogLens is a command-line Python script that counts the records in a CSV log file. It can count every record, or only the records at one log level: `INFO`, `WARN`, or `ERROR`.
 
To download LogLens and run it for the first time, follow the [installation and usage guide](docs/INSTALL.md).
 
## Who this is for
 
This documentation is written for undergraduate computing students and new technical interns who know what a CSV file is and have used a terminal before. You do not need any experience with LogLens or this repository.
 
## What LogLens does and does not do
 
LogLens **does**:
 
- Read a CSV log file and print the number of records it contains.
- Count only the records at one level (`INFO`, `WARN`, or `ERROR`) when you ask it to.
LogLens **does not**:
 
- Repair, rewrite, or otherwise change your CSV file. It only reads it.
- Send, upload, or store your log data anywhere outside your computer. It runs locally.
- Diagnose system failures. It reports counts, and you decide what they mean.
## Requirements
 
- **Python 3.10 or newer.** LogLens uses only the Python standard library, so you do not need `pip` or any other packages.
- **A CSV file with the column headers `timestamp`, `level`, and `message`.** See [Input format](#input-format).
## Quick start
 
This section assumes that you have already downloaded the repository and opened a terminal in the **repository root**, which is the folder that contains `loglens.py`. If you have not, complete [steps 1 to 3 of the installation guide](docs/INSTALL.md#step-1-download-the-repository) first.
 
Count the `ERROR` records in the included sample file:
 
```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```
 
Expected output:
 
```text
Records matching ERROR: 2
```
 
## Command-line options
 
| Option | Required? | Description |
| --- | --- | --- |
| `--file PATH` | Yes | Path to the CSV log file to read. |
| `--level LEVEL` | No | Count only records at this level. Accepted values are `INFO`, `WARN`, and `ERROR`, all uppercase. If you leave this option out, LogLens counts all records. |
| `--help` | No | Show the available options and exit. |
 
For example, to count all records in the sample file:
 
```bash
python loglens.py --file data/sample_logs.csv
```
 
Expected output:
 
```text
Records matching ALL: 6
```
 
## Input format
 
LogLens reads a CSV file whose header row contains columns named exactly `timestamp`, `level`, and `message`. Values in the `level` column should be `INFO`, `WARN`, or `ERROR` in uppercase.
 
The first lines of the included sample file, `data/sample_logs.csv`, show the expected format:
 
```csv
timestamp,level,message
2026-01-03T09:00:00Z,INFO,Startup complete
2026-01-03T09:05:00Z,WARN,Memory usage high
2026-01-03T09:10:00Z,ERROR,Connection lost
```
 
## Repository contents
 
| Path | Contents |
| --- | --- |
| `loglens.py` | The LogLens program. Run all commands from the folder that contains this file. |
| `data/sample_logs.csv` | A six-record sample log file for trying LogLens. |
| `docs/INSTALL.md` | Step-by-step installation, usage, and troubleshooting guide. |
 
## Getting help
 
- For common error messages and their fixes, see [Troubleshooting](docs/INSTALL.md#troubleshooting).
- To report a problem, follow [Reporting a problem](docs/INSTALL.md#reporting-a-problem). **Do not post private or sensitive log data publicly.**
 
