# Job listing export

[The collector](scraper.py) sends a configured LinkedIn jobs search to an Apify actor and writes returned records to a timestamped CSV. It then attempts to create a Google spreadsheet. The current script creates the sheet without uploading the CSV rows.

## Configure a run

1. Create a Python virtual environment and run `python -m pip install -r requirements.txt`.
2. Save your Apify token as `MY-APIFY-TOKEN` in a local `.env` file. Keep credentials out of Git.
3. For spreadsheet creation, enable the Google Sheets API and provide the service account credentials as `service_account.json` in the project root. Authentication happens after CSV export.
4. Review the search URL and actor settings in `job_scraper()` before running. A live run uses your Apify account and may incur charges.

## Export and verify

Run `python scraper.py` from the repository root. When there are results, check the preview and open `linkedin_jobs_YYYYMMDD_HHMMSS.csv`. If Google authentication fails after export, the local CSV is still available.

The working entry point is `scraper.py`. Resume generation is unfinished.
