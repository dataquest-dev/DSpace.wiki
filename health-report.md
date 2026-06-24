# Health-Report / Report-Diff

This page describes how to use `health-report` and `report-diff` in CLARIN-DSpace.

## Overview

- `health-report` creates and stores repository health snapshots of configured health "task".
- `report-diff` compares two stored health snapshots.
- Both scripts are intended for operations monitoring and troubleshooting.

## health-report

### Command

`dspace health-report [options]`

### Options

- `-h`, `--help` : show help and available check indexes.
- `-e`, `--email` : send report to one or more email addresses.
- `-c`, `--check` : run one or more checks by index.
- `-f`, `--for` : set last N days (positive integer).
- `-r`, `--report` : save report output to a file.

### Notes

- The script stores a report snapshot in DB and prints output to console.
- The output header includes a report ID (for example `HEALTH REPORT 123`).
- Check indexes and names are shown by `dspace health-report -h`.

### Examples

```bash
dspace health-report
```

```bash
dspace health-report -c 0 -c 3
```

```bash
dspace health-report -f 14 -r health-report.txt
```

```bash
dspace health-report -e admin@example.org -e ops@example.org
```

## report-diff

### Command

`dspace report-diff [options]`

### Options

- `-h`, `--help` : show help.
- `-l`, `--list` : list available reports (including IDs).
- `-m`, `--max` : limit number of list entries (used with `--list`).
- `-s`, `--source` : source report ID.
- `-t`, `--target` : target report ID.
- `-c`, `--check` : compare one or more checks by index.
- `-e`, `--email` : send diff report by email.

### Typical workflow

1. Run `health-report` regularly.
2. List reports and choose IDs:

```bash
dspace report-diff -l
```

3. Compare selected reports:

```bash
dspace report-diff --source 101 --target 110
```

4. Optional check filter:

```bash
dspace report-diff -s 101 -t 110 -c 0 -c 3
```

### Behavior details

- If `-s` and `-t` are both missing, the latest two reports are compared.
- If only `--source` is provided, the missing `--target` is auto-filled from latest reports.
- If only `--target` is provided, the missing `--source` is auto-filled from latest reports.
- Invalid `-m` value logs a warning and listing continues without a limit.
- Invalid `-c` value logs a warning and comparison continues with all checks.
- Non-positive or non-existing report IDs stop the comparison with a clear message.

## report-diff output

The output is structured into sections:

- Executive Summary
- Key Changes Between Reports
- Skipped Checks (if some checks are present only in one report)
- Detailed Change Log (when differences exist)

When reports have no common checks, output is concise and focuses on summary and skipped checks.

## Practical tips

- Keep periodic `health-report` snapshots so diffs are meaningful.
- Use `-c` when focusing on one or more particular checks.
- Use `-r` on `health-report` when you need a file artifact for incident tickets.

## Troubleshooting

- No reports found in DB:
  run `dspace health-report` first.

- No report found for report ID:
  verify available IDs with `dspace report-diff -l`.

- No common checks found:
  reports were generated with different check sets; use skipped-checks section as reference.

- Option validation errors:
  confirm numeric values for `-f`, `-m`, `-c`, and positive IDs for `-s`/`-t`.

## Example commands

```text
Show health-report help:
  dspace health-report -h

Run report for selected checks:
  dspace health-report -c 0 -c 3

Save report output to file:
  dspace health-report -r health-report.txt

List available report snapshots:
  dspace report-diff -l

List only latest 20 snapshots:
  dspace report-diff -l -m 20

Compare last two reports (automatic fallback):
  dspace report-diff

Compare specific reports by ID:
  dspace report-diff -s 101 -t 110

Compare only selected checks by ID:
  dspace report-diff -s 101 -t 110 -c 1
```

## Developer notes

- Check selection comes from `dspace/config/modules/healthcheck.cfg`.
- Report-diff key fields and order are configured in `dspace-api/src/main/resources/report-diff-fields.json`.
- If check names are changed in configuration, keep report-diff field mappings in sync.