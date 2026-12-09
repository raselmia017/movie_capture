# Movie Scraper & Link Capture Pipeline

Combined automation to scrape movie catalogs, capture video stream links, extract real upload dates, and maintain a sorted, continuously updated database.

## Features
- **Newest First:** Final output is sorted by upload date, latest at the top (movies without a date go to the bottom).
- **Full Catalog:** Iterates all 407 pages with multi-threaded requests.
- **Detail Link & Date Capture:** Extracts direct .mp4/.mkv video links and Uploaded: timestamps from detail pages.
- **Incremental Caching:** Reuses previously captured video links and dates so it only fetches newly added movies.
- **Dual Output:** 
  - movies.json / output_movies.json: Final list with only id, title, details (always empty), img, link, date.
  - movies_cache.json: Full internal data (id, details, video_url...) used for incremental caching.
- **Full Refresh:** Every run checks `last_full_refresh_utc` in movies_summary.json; if 15+ days have passed, every movie's link and date is re-captured from scratch (can also be forced via the full_refresh option).
- **Permanent Movie IDs (deep links):** Every movie in movies.json has an `id` — a sequential number starting at 200001 (never starting with 1, which is reserved for the custom list). The map in movie_ids.json keeps each movie's id forever; new movies get the next numbers.
- **GitHub Actions:** Automated run every 6 hours via .github/workflows/scrape_and_capture.yml.

## Local Usage
```bash
pip install -r requirements.txt
python scraper.py
```

