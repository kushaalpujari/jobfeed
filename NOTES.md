# Notes
- Broke: `min_years` took the last number, so "0-2 yrs" and "1-3 years" freshers were dropped.
- Broke: city aliases and duplicate matching were case-sensitive.
- Changed: take the lowest number; normalize case, spaces and aliases before matching.
- Changed: `fresher_feed` filters before dedupe (the old order hid 12 fresher openings).
- Added: `index.html` (frontend track), same rules as `feed.py`, newest first, city filter and search.
- Added: root `conftest.py`, because plain `pytest -q` could not import `jobfeed`.
- Threw away: 101 non-fresher posts and 48 repeat fresher listings (325 -> 176).
- Open question: some "Senior" titles say "Fresher". Kept, since the rule is based on experience.
