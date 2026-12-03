# CsvWorker

A .NET console app that imports trip data from a large CSV file into MS SQL Server, cleans it and removes duplicates.

## Tech stack

C#, .NET, Entity Framework Core, MS SQL Server, CsvHelper, SqlBulkCopy

## What it does

- Validates the file and reads it with CsvHelper
- Trims text fields, normalizes flags and converts dates from EST to UTC
- Skips invalid rows, detects duplicate records and writes them to a separate CSV file
- Inserts data in configurable batches with SqlBulkCopy

Result on the sample file: 29,840 trips inserted, 111 duplicates found.

## Scaling to a 10 GB file

To process a very large file without running out of memory:

- Stream the file line by line and insert it in batches instead of loading it all at once
- Use `SqlBulkCopy` or `BULK INSERT`
- Load into a simple staging table first, then move the data to the final table
- Disable indexes during the load and rebuild them afterwards

## Project structure

- `Entities` – data models
- `DAL` – EF Core context and migrations
- `BLL` – import, cleaning and duplicate detection logic
