# NYC Tennis Finder

Find open tennis court slots across New York City in one place.

**[Live site](https://miiikkee.github.io/tennis_bot/)**

## How it works

```
GitHub Actions (hourly) ── pipeline.py --public-only ──► public_data.json ─┐
                           NYC Parks · CourtReserve                          ├─► GitHub Pages (index.html)
Operator Mac (launchd)  ── refresh.sh / --login-only ──► login_data.json  ─┘
                           RIOC · Prospect Park · Columbia
```

- **Adapters per source** (`nycparks.py`, `courtreserve.py`, `aptus.py`, `blume.py`, `tennis.py`). Each source is scraped on its own with a timeout, so one failing site doesn't block the others.
- **Last-good cache.** When a source fails, the previous successful data is kept and marked `stale`, so the page never goes blank.
- **Atomic writes and contract checks.** JSON is written to a temp file, validated, then swapped in with `os.replace`, so the frontend always reads a complete file.
- **Credentials stay off the cloud.** Venues that need a login are scraped only on the operator's machine. `config.yaml` is gitignored, and CI never sees a password.

## Run locally

```bash
pip install pyyaml
python3 pipeline.py --public-only   # scrape the public venues -> public_data.json
python3 webapp.py --open            # build and open app.html
```

To include login venues, copy `config.example.yaml` to `config.yaml`, fill in your own accounts, then run `python3 pipeline.py --login-only`.

## Notes

This is a read-only availability scanner. Bookings are made on each venue's own site. Please respect each site's terms of use and rate limits.
