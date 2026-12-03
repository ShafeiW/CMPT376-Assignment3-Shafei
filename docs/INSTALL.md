# Installing and running LogLens
 
This guide walks you through downloading LogLens, checking that your computer is ready, and counting records in the included sample file and then in your own CSV log file. For an overview of what LogLens does, see the [README](../README.md).
 
The guide assumes that you have used a terminal before, but not LogLens.
 
## Contents
 
- [Before you begin](#before-you-begin)
- [Step 1: Download the repository](#step-1-download-the-repository)
- [Step 2: Open a terminal in the repository root](#step-2-open-a-terminal-in-the-repository-root)
- [Step 3: Confirm that LogLens runs](#step-3-confirm-that-loglens-runs)
- [Step 4: Count records in the sample file](#step-4-count-records-in-the-sample-file)
- [Step 5: Count records in your own file](#step-5-count-records-in-your-own-file)
- [Troubleshooting](#troubleshooting)
- [Reporting a problem](#reporting-a-problem)
## Before you begin
 
You need:
 
- **Python 3.10 or newer.**
- **A terminal**, for running commands.
- **A CSV log file** with the column headers `timestamp`, `level`, and `message`. You need this only for Step 5. Steps 1 to 4 use the sample file included with LogLens.
You do **not** need `pip`, third-party packages, or a network connection to run LogLens. You need a connection only to download the repository.
 
### Check your Python version
 
Run:
 
```bash
python --version
```
 
The output should show version 3.10 or higher. If the terminal says that `python` is not found, try `python3 --version` or `py --version`.
 
## Step 1: Download the repository
 
1. Open the [LogLens repository on GitHub](https://github.com/ShafeiW/CMPT376-Assignment3-Shafei).
2. Select **Code**, and then select **Download ZIP**.
3. Extract (unzip) the downloaded file into a folder that you can find easily.
If you use Git, you can clone the repository instead:
 
```bash
git clone https://github.com/ShafeiW/CMPT376-Assignment3-Shafei.git
```
 
## Step 2: Open a terminal in the repository root
 
The **repository root** is the folder that directly contains `loglens.py`, `README.md`, and the `data` and `docs` folders. You must run every LogLens command from this folder.
 
- If you downloaded the ZIP file, the root is the extracted folder named after the repository, ending in `-main` (for example, `CMPT376-Assignment3-Shafei-main`).
- If you cloned the repository, the root is the folder that `git clone` created.
Use `cd` to move into the repository root. Replace `path/to/` with the location of the folder on your computer:
 
```bash
cd path/to/CMPT376-Assignment3-Shafei-main
```
 
## Step 3: Confirm that LogLens runs
 
Run:
 
```bash
python loglens.py --help
```
 
If you are in the repository root, LogLens prints its options, starting with this line:
 
```text
usage: loglens.py [-h] --file FILE [--level {INFO,WARN,ERROR}]
```
 
If Python instead reports that it cannot open `loglens.py`, you are not in the repository root. Return to [Step 2](#step-2-open-a-terminal-in-the-repository-root).
 
## Step 4: Count records in the sample file
 
The repository includes a sample file, `data/sample_logs.csv`, with six records.
 
1. Count only the `ERROR` records:
```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```
 
   Expected output:
 
```text
Records matching ERROR: 2
```
 
2. Count all records by leaving out `--level`:
```bash
python loglens.py --file data/sample_logs.csv
```
 
   Expected output:
 
```text
Records matching ALL: 6
```
 
If your output matches, LogLens is working correctly.
 
## Step 5: Count records in your own file
 
1. Check that the first row of your CSV file contains the headers `timestamp`, `level`, and `message`, spelled exactly like this.
2. Check that the values in the `level` column are `INFO`, `WARN`, or `ERROR` in uppercase.
3. From the repository root, run LogLens with the path to your file. Replace `path/to/your-log.csv` with your file's location, and choose the level that you want to count:
```bash
python loglens.py --file path/to/your-log.csv --level WARN
```
 
   To count every record, leave out `--level`.
 
LogLens prints one line in the form `Records matching LEVEL: COUNT`. It only reads your file: it does not change it, and it does not send your data anywhere.
 
## Troubleshooting
 
| Message or symptom | Cause | Fix |
| --- | --- | --- |
| `python` is not found or not recognized | Your computer uses a different Python command. | Use `python3` or `py` instead. See [Check your Python version](#check-your-python-version). |
| Python cannot open `loglens.py` | The terminal is not in the repository root. | Repeat [Step 2](#step-2-open-a-terminal-in-the-repository-root). |
| `the following arguments are required: --file` | The command does not include `--file`. | Add `--file` before the path, for example `--file data/sample_logs.csv`. |
| `File not found: ...` | The path after `--file` is wrong. | Check the spelling of the path and that you are in the repository root, or use the file's full path. |
| `Cannot read file: ...` | Your user account does not have permission to read the file. | Check the file's permissions, or copy it to a location you can read. |
| `CSV must contain timestamp, level, and message columns` | The file's header row does not contain all three required column names. | Rename the headers to exactly `timestamp`, `level`, and `message`. |
| `argument --level: invalid choice` | The level is misspelled or not in uppercase. | Use `INFO`, `WARN`, or `ERROR`, in uppercase. |
 
## Reporting a problem
 
If the steps above do not solve your problem, open an issue in the [LogLens repository](https://github.com/ShafeiW/CMPT376-Assignment3-Shafei/issues). Include:
 
- The exact command that you ran.
- The full message that LogLens printed.
- Your Python version, from `python --version`.
> [!WARNING]
 
