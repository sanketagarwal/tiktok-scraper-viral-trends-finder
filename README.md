# TikTok Scraper — Viral Trends Finder

A Python tool for surfacing viral TikTok content and emerging trends. Pulls public video data by **hashtag**, **user**, **trending feed**, or **search keyword**, then dumps clean JSON you can slice however you want — top creators, breakout sounds, rising hashtags, engagement-to-view ratios, etc.

Built on top of the unofficial [TikTokApi](https://github.com/davidteather/TikTok-Api).

## What it's good for

- **Find what's blowing up right now** — pull the trending feed and rank by engagement velocity
- **Track a niche** — scrape a hashtag (`#cooking`, `#fitness`, `#booktok`) and see which creators are breaking out
- **Audit a creator** — pull a user's recent videos and look at what's working (and what isn't)
- **Trend discovery** — search a keyword and surface the audio tracks, hashtags, and formats that keep showing up
- **Competitive research** — see what competitors are posting and how it's performing

## Features

- Four scrape modes: `hashtag`, `user`, `trending`, `search`
- Captures: views, likes, comments, shares, caption, hashtags, author info, follower count, video URL, music/audio track
- Outputs structured **JSON** with auto-generated, timestamped filenames
- `msToken` support for authenticated sessions (cuts down on bot detection)

## Setup

**Requires Python 3.9+**

```bash
pip install TikTokApi
playwright install chromium
```

## Usage

```bash
# Find what's viral in a niche
python tiktok_scraper.py --mode hashtag --query booktok --count 100

# Audit a specific creator
python tiktok_scraper.py --mode user --query charlidamelio --count 30

# Pull the live trending feed
python tiktok_scraper.py --mode trending --count 50

# Discover content around a topic
python tiktok_scraper.py --mode search --query "morning routine" --count 50
```

Output lands in `./output/tiktok_<mode>_<query>_<timestamp>.json`.

## Getting an msToken (recommended)

TikTok will often block unauthenticated requests. Grab a session token:

1. Open [tiktok.com](https://www.tiktok.com) in your browser and scroll for a few seconds
2. DevTools → Application → Cookies → `www.tiktok.com`
3. Copy the value of the `msToken` cookie
4. Pass it via flag or env var:

```bash
# via flag
python tiktok_scraper.py --mode hashtag --query cooking --ms-token YOUR_TOKEN

# via env var
export TIKTOK_MS_TOKEN=YOUR_TOKEN
python tiktok_scraper.py --mode hashtag --query cooking
```

## Output schema

Each video record contains:

| Field | Description |
|-------|-------------|
| `id` | TikTok video ID |
| `created_at` | Upload timestamp (UTC) |
| `description` | Caption text |
| `hashtags` | List of hashtag names |
| `views` | Play count |
| `likes` | Like count |
| `comments` | Comment count |
| `shares` | Share count |
| `author_username` | TikTok handle |
| `author_nickname` | Display name |
| `author_followers` | Follower count |
| `author_following` | Following count |
| `author_verified` | Verified status |
| `video_url` | Direct download URL (expires) |
| `cover_url` | Thumbnail URL |
| `duration_sec` | Video length in seconds |
| `music_title` | Audio track name |

## Finding viral content from the output

A few quick recipes once you have the JSON:

```python
import json, pandas as pd

df = pd.DataFrame(json.load(open("output/tiktok_hashtag_booktok_20260101_120000.json")))

# Top videos by engagement rate
df["engagement_rate"] = (df.likes + df.comments + df.shares) / df.views.clip(lower=1)
df.nlargest(10, "engagement_rate")[["author_username", "views", "engagement_rate", "description"]]

# Breakout creators (high views relative to follower count)
df["view_to_follower"] = df.views / df.author_followers.clip(lower=1)
df.nlargest(10, "view_to_follower")

# Most-used audio tracks
df.music_title.value_counts().head(10)

# Hashtag co-occurrence
from collections import Counter
Counter(tag for tags in df.hashtags for tag in tags).most_common(20)
```

## Notes & caveats

- **Unofficial API** — TikTok changes their internals constantly. If scraping breaks, try `pip install --upgrade TikTokApi` first.
- `video_url` download links expire after a few hours — save anything you actually want to keep.
- Scraping TikTok at scale may violate their Terms of Service. Use this for personal research and respect rate limits.
- The `output/` directory is gitignored — your scraped data stays local.

## License

MIT
