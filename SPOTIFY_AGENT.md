# 🎵 Spotify Mood Playlist Agent — Project Spec

## Overview
An AI-powered agent that takes a mood or activity as input, intelligently selects matching songs via the Spotify API, and automatically creates a ready-to-play playlist in the user's Spotify account.

---

## Tech Stack
- **Language:** Python 3.10+
- **Spotify Integration:** `spotipy` (Authorization Code Flow)
- **AI Layer:** Anthropic Claude API (`claude-sonnet-4-20250514`)
- **Environment Management:** `python-dotenv`
- **Package Manager:** pip

---

## Project Structure
```
spotify-mood-agent/
├── .env                  # API keys & Spotify credentials (never commit)
├── .env.example          # Template for credentials
├── requirements.txt      # All dependencies
├── main.py               # Entry point — run this
├── agent.py              # Core agent logic (Claude + Spotify orchestration)
├── spotify_client.py     # Spotify API wrapper (auth, search, playlist creation)
└── README.md             # Setup instructions
```

---

## Environment Variables (.env)
```
ANTHROPIC_API_KEY=your_anthropic_api_key
SPOTIFY_CLIENT_ID=your_spotify_client_id
SPOTIFY_CLIENT_SECRET=your_spotify_client_secret
SPOTIFY_REDIRECT_URI=http://localhost:8888/callback
SPOTIFY_USERNAME=your_spotify_username
```

---

## Core Features

### 1. Mood Input
- User runs `python main.py`
- CLI prompt asks: *"What's your mood or activity right now?"*
- Free text input — examples: "focused work session", "party pregame", "sad rainy evening", "morning run"

### 2. AI Analysis (agent.py)
Claude receives the mood input and returns a structured JSON with:
```json
{
  "playlist_name": "Deep Focus 🧠",
  "playlist_description": "Calm, instrumental tracks for deep work",
  "energy_level": 0.4,
  "valence": 0.3,
  "genres": ["ambient", "lo-fi", "classical"],
  "search_queries": [
    "lofi hip hop study beats",
    "ambient focus music instrumental",
    "hans zimmer concentration"
  ],
  "num_tracks": 20
}
```

### 3. Spotify Execution (spotify_client.py)
- Authenticates with user's Spotify account (browser popup, once only)
- Runs each search query
- Selects best matching tracks (deduplication included)
- Creates new private playlist with AI-generated name + description
- Adds all tracks to playlist

### 4. Output
```
✅ Playlist created successfully!
🎵 Name: Deep Focus 🧠
📝 20 tracks added
🔗 https://open.spotify.com/playlist/xxxxx
```

---

## Agent Prompt (System Prompt for Claude)
```
You are a music curator AI. Given a mood or activity description, 
you return a JSON object with Spotify search parameters optimized 
to find the perfect matching songs.

Always return ONLY valid JSON, no markdown, no explanation.
Be creative with playlist names — use emojis.
Think carefully about energy_level (0.0–1.0) and valence (0.0–1.0).
Generate 3–5 diverse search_queries to maximize variety.
```

---

## Key Implementation Details

### Authentication Flow
- Use `spotipy.SpotifyOAuth` with scopes:
  - `playlist-modify-private`
  - `playlist-modify-public`
  - `user-read-private`
- Token is cached in `.cache` file after first login — fully automatic afterwards

### Search Strategy
- Use `sp.search(q=query, type='track', limit=10)` per query
- Filter out duplicates by track ID
- Shuffle results slightly for variety

### Error Handling
- Invalid mood input → ask again
- Spotify auth failure → clear instructions printed
- No results found → fallback search query

---

## Setup Instructions (for README.md)

```bash
# 1. Clone / create project folder
mkdir spotify-mood-agent && cd spotify-mood-agent

# 2. Install dependencies
pip install spotipy anthropic python-dotenv

# 3. Copy .env.example to .env and fill in credentials
cp .env.example .env

# 4. Get Spotify credentials
# → developer.spotify.com/dashboard → Create App
# → Set Redirect URI: http://localhost:8888/callback

# 5. Run the agent
python main.py
```

---

## Stretch Goals (optional, implement after core works)
- [ ] `--vibe` flag for quick CLI presets (e.g. `python main.py --vibe focus`)
- [ ] Generate cover image description for playlist using Claude
- [ ] Log mood → playlist history to a local JSON file
- [ ] Weekly "mood report" based on usage history
- [ ] Telegram bot interface instead of CLI

---

## Dependencies (requirements.txt)
```
spotipy==2.23.0
anthropic>=0.20.0
python-dotenv==1.0.0
```
