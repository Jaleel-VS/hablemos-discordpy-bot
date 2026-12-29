# Hablemos

A Spanish-English language learning Discord bot for the [Spanish-English Learning Server](https://discord.gg/spanish-english).

Built with discord.py 2.x and PostgreSQL (asyncpg). Deployed on AWS Lightsail container services via Docker.

> **AI features are disabled.** The Gemini-backed cogs (`ask`, `breakdown`, `conversation`, `practice`, `summary`) don't load in production while a replacement provider is chosen. Features marked *(disabled)* below are unavailable. To re-enable, pass `GEMINI_API_KEY` to the bot in `deploy/bot.containers.json`.

## Features

- **AI Conversations** *(disabled)* — Practice with realistic dialogues powered by Google Gemini
- **AI Ask** *(disabled)* — Owner-only freeform Gemini Q&A with paginated, public/private responses
- **Language League** — Competitive leaderboard system with weekly rounds and consistency rewards
- **Vocabulary Tools** — Personal vocab notes with search and export; SRS practice *(disabled)*
- **Interactive Games** — Conjugation practice, Hangman, conversation starters
- **Moderation Tools** — AI-powered conversation summaries *(disabled)*, introduction tracking, ticket overview
- **Bot Administration** — Cog toggle system, command metrics, data retention, interaction analysis
- **Quote Generator** — Create shareable quote images from messages
- **Spotify Integration** — See what users are listening to
- **Did You Know?** — Sourced Spanish/English fun facts with persistent, non-repeating cycles

---

## Commands

### General

| Command | Description |
|---------|-------------|
| `/help [category]` | Interactive help with categories |
| `$help [command]` | Detailed usage for a specific command |
| `$info` | Bot information and links (repo, privacy policy) |
| `$ping` | Check bot latency |
| `$lst` | List conversation topic categories |

### AI Conversations *(disabled)*

Generate realistic conversations for language practice.

| Command | Description |
|---------|-------------|
| `$convo [language] [level] [category]` | Get a random AI-generated conversation |

Languages: `spanish`, `english` — Levels: `beginner`, `intermediate`, `advanced` — Categories: `restaurant`, `travel`, `shopping`, `workplace`, `social`

Daily limit of 2 per user (unlimited for moderators). Conversations regenerate automatically when exhausted.

### AI Ask *(disabled)*

| Command | Description |
|---------|-------------|
| `$ask <question>` | Ask Gemini anything (Owner) |

Responses are generated with a 30-second deadline (`Gemini.run` default; breakdown uses 45 s, batch generation 90 s). After generation, choose to send publicly, send privately (ephemeral), or discard. Long responses are automatically paginated.

### Vocabulary Notes

All responses are ephemeral (private to the user).

| Command | Description |
|---------|-------------|
| `/vocab add` | Add a vocabulary note (opens form) |
| `/vocab list [limit]` | View your notes (max 50) |
| `/vocab search <query>` | Search by word or translation |
| `/vocab delete <note_id>` | Delete a note |
| `/vocab export` | Export all notes to CSV |

### Vocabulary Practice (SRS) *(disabled)*

Clozemaster-style spaced repetition using your saved vocab notes.

| Command | Description |
|---------|-------------|
| `$practice` | Start a practice session with due cards |

### Language League

Opt-in competitive system that tracks language practice activity across weekly rounds.

| Command | Description |
|---------|-------------|
| `/league join` | Join the competition |
| `/league leave` | Opt out (preserves history) |
| `/league view [board] [limit]` | View rankings (spanish, english, or combined) |
| `/league profile [@user]` | Level, this round's standing and league history as one card |
| `/league levelups on\|off` | Set your card preference when automatic level-up cards are enabled (off for everyone by default) |

**Scoring:** `Total = Message Points + (Active Days x 5)`. Anti-spam measures include language detection, 30-second per-channel cooldowns, 10-character minimum, and a 200-message daily cap. Points also build a lifetime level, visible with `/league profile`.

**Requirements:** Must have exactly one Learning role (Spanish or English). Cannot be native in the language you're learning.

Admin commands (`$league ban/unban/exclude/include/endround/preview`) are owner-only.

### Hangman

| Command | Description |
|---------|-------------|
| `$hangman [category]` | Start a game |
| `$hangman_status` | Check active games |

Categories: `animales` (199 words), `profesiones` (141), `ciudades` (49). One game per channel, 45-second inactivity timeout.

### Conversation Starters

| Command | Description |
|---------|-------------|
| `$topic [category]` / `$top` | Get a random bilingual conversation starter |
| `$lst` / `$list` | List conversation-starter categories |

Categories: `general` (1), `phil` (2), `would` (3), `other` (4), `cursed` (5). Names are case-insensitive. Spanish-first channels show Spanish first; all other channels show English first.

### Did You Know?

| Command | Description |
|---------|-------------|
| `$dyi` | Show a sourced fun fact in Spanish and English in a Components V2 card |

The bundled catalog contains **549 bilingual facts**, paraphrased from [NASA](https://science.nasa.gov/solar-system/solar-system-facts/), [ESA](https://www.esa.int/Science_Exploration/Space_Science/Black_holes), [LIGO](https://ligo.org/detections/gw170817/), [NOAA Ocean Facts](https://oceanservice.noaa.gov/facts/), [USGS](https://www.usgs.gov/programs/vhp/about-volcanoes), and [Smithsonian's National Zoo](https://nationalzoo.si.edu/animals). Each card links to its specific source. Translations are stored with the facts; no runtime AI, translation service, or web request is needed.

Each channel (including DMs) gets its own random cycle: all facts are drawn once before any repeat, with no immediate repeat at a cycle boundary. Progress survives restarts and concurrent requests. Cooldown: one request per user every five seconds. A draw counts as used even if Discord delivery fails.

The cog automatically upserts `cogs/dyi_cog/data/*.json` into PostgreSQL's `fun_facts` table on load, without resetting `fact_cycles` or `fact_seen`. Keep IDs stable when correcting facts; use a new ID for a new fact. The normal bot deployment includes the data and creates the tables; no `$sync` or manual import is required.

### Good News

| Command | Description |
|---------|-------------|
| `$goodnews [en\|es]` | Read a recent optimistic story in English (default) or Spanish |

Uses the public RSS feeds from [Positive News](https://www.positive.news/feed/) (English) and [Noticias Positivas](https://noticiaspositivas.es/feed/) (Spanish). The Components V2 card shows the publisher's headline, a short RSS teaser (up to 350 characters), publication date, source, and a link to read the original. These are native-language stories, not translations of the same article. No API key, AI, full-article scraping, or image copying is involved.

Feeds refresh on startup after the bot is ready and every 30 minutes. Stories published up to 90 days ago are eligible; tagged opinion, sponsored, promoted, and advertorial entries are excluded. The newest unread story is reserved per channel, including DMs, and its original publication date remains visible. Reading progress survives restarts; exhaustion reports no unread recent stories rather than recycling old news. A reserved story counts as read even if Discord delivery fails. Cooldown: five seconds per user.

The longer window retains stories collected from the feeds going forward and accepts older entries if a publisher includes them. It does not backfill publisher archives or recover articles already deleted from the cache.

`good_news_articles` holds the short-lived feed cache; expired articles and their `good_news_seen` records are pruned at refresh. `good_news_channels` coordinates concurrent requests. Feed failures retain still-recent cached stories and are logged; the next scheduled refresh tries again. These feeds are used as a limited RSS reader, not as a license to republish full articles. Source definitions live in `cogs/goodnews_cog/feeds.py`; no `$sync` is needed.

### Spotify

| Command | Description |
|---------|-------------|
| `$nowplaying [@user]` | Show current Spotify activity |
| `$np2 [@user]` | Show it as a Spotify-style card image |
| `$spotify [on\|off]` | Allow or stop the bot showing your Spotify activity |

Aliases: `$spoti`, `$np`. Also available as a slash command. Sharing is off by default: these commands only work for members who ran `$spotify on`.

`$np2` uses dark charcoal (`#24262B`) when artwork has no usable colourful swatch, is missing, or cannot be fetched or decoded. The fallback bypasses saturation and brightness boosts; successful artwork colours keep their existing treatment. Ordinary `$np` / `$nowplaying` retains its green accent.

### Privacy

| Command | Description |
|---------|-------------|
| `/deletemydata` | Delete everything the bot stores about you (asks to confirm first) |

### Quote Generator

| Command | Description |
|---------|-------------|
| `$quote [message_link\|text]` | Generate a quote image (style 1) |
| `$quote2 [message_link\|text]` | Generate a quote image (style 2) |

Reply to a message, provide a link, or type custom text. 150-character limit, 10-second cooldown.

### Moderation

| Command | Description |
|---------|-------------|
| `$summarize <start_link> <end_link>` | AI-summarize a message range (Moderator) *(disabled)* |
| `$tickets` | Show open mod tickets across forum channels (Moderator) |
| `$introtracker [on\|off\|status]` | Toggle introduction tracking (Moderator) |
| `$introstatus` | Introduction tracker statistics (Moderator) |
| `$parrot <guild_id> <channel_id> <message>` | Relay a message to another channel (Owner) |

Summaries analyze the range between two message links with a 1-hour cache. Ticket overview shows open threads from staff and admin modbot forums with response status.

### Administration

| Command | Description |
|---------|-------------|
| `$cog list` | List all cogs and their status (Owner) |
| `$cog enable <name>` | Enable a disabled cog (Owner) |
| `$cog disable <name>` | Disable a cog at next restart (Owner) |
| `$cog reload <name>` | Hot-reload a cog (Owner) |
| `$metrics [days]` | Command usage stats (Owner) |
| `$metrics hours [days]` | Usage by hour of day (Owner) |
| `$metrics user @member [days]` | Per-user command stats (Owner) |
| `$metrics retention` | Table sizes and row counts (Owner) |
| `$metrics cleanup` | Manually trigger data retention cleanup (Owner) |
| `$interactions [#channel] [days]` | Analyze reply/mention pairs in a channel (Owner) |

Data retention runs daily: rolls up command metrics older than 30 days, purges stale league activity.

---

## Setup

### Environment Variables

```bash
BOT_TOKEN=           # Discord bot token (required)
DATABASE_URL=        # PostgreSQL connection string (required)
GEMINI_API_KEY=      # Optional: Google Gemini key; enables the AI cogs (off in production)
PREFIX=$             # Command prefix (default: $)
WEBSITE_API_URL=     # Website API base URL (optional)
CONVO_SPA_CHANNELS=  # Comma-delimited Spanish-first channel IDs (optional)
INTRO_CHANNEL_ID=    # Intro channel ID (optional)
GENERAL_CHANNEL_ID=  # General channel ID (optional)
INTRO_WARN_CHANNEL_ID=  # Intro warning channel ID (optional)
INTRO_ALERT_CHANNEL_ID= # Intro alert channel ID (optional)
CONVERSATION_DAILY_LIMIT=2   # Conversations a user can generate per day (optional)
CONVERSATION_BATCH_SIZE=10   # Conversations generated per refill batch (optional)
```

### Run Locally

Dependencies are managed with [uv](https://docs.astral.sh/uv/). `pyproject.toml` declares them
and `uv.lock` pins the exact versions the Docker image installs.

```bash
uv sync                  # creates .venv with runtime + dev deps
uv run python hablemos.py
```

To add or bump a dependency, use `uv add <pkg>` (or `uv add --dev <pkg>`) and commit the updated
`uv.lock`. The Docker build runs `uv sync --locked` and fails if the lockfile is stale.

### Dead Code Checks

```bash
./scripts/check_deadcode.sh
```

### Advanced Vocabulary

`/c` opens a shuffled advanced-Spanish study deck; `/c query:explayarse` finds a Spanish term. `/e` opens the advanced-English deck; `/e query:acerbic` finds an English term. The optional `query` ignores case and accents (`/c query:ahinco`, `/e query:ACERBIC`) and accepts headword fragments. Both commands are available to everyone in Discord's slash-command picker and `/help`; the former `$c` and `$e` prefix commands are no longer registered.

All `/c` and `/e` replies are ephemeral: study cards, search misses, and errors are visible only to the person who invoked the command.

The Spanish catalog contains **419 entries and 838 original bilingual examples**; the English catalog contains **425 entries and 850 original bilingual examples**. Components V2 cards put the studied language first, with translated meanings and examples, register and regional guidance, a natural collocation, and a native-language usage note. The invoker can move backward/forward and hide/show the other language. A deck does not repeat entries; opening another deck reshuffles independently. Controls expire after ten minutes of inactivity while the last card remains readable. Each command has a five-second per-user cooldown, including searches with no matches; cooldown replies are private.

Data live in `cogs/advanced_spanish_cog/data/*.json` and `cogs/advanced_english_cog/data/*.json`. Both cogs use `cogs/utils/vocabulary.py` for catalog validation, search, and the study browser. The catalogs need no runtime AI, external content API, or database access, and browsing progress is not persisted. The Cervantes and Oxford Learner's links are further reading, not claims that the original cards reproduce dictionary content or have official C1/C2 classifications. Both cogs are auto-discovered. After deploying or reloading them, the owner must run `$sync` to register the slash commands globally. `$sync <guild_id>` is only for guild-specific commands such as `/league`, not vocabulary commands (see [command syncing](runbooks/commands-missing.md)).

### Docker

```bash
docker build -t hablemos-bot .
docker run -d --env-file .env hablemos-bot
```

---

## Architecture

```
hablemos.py              Bot entrypoint
base_cog.py              Base class for all cogs
logger.py                Logging configuration
db/
  __init__.py            Database class (composes domain mixins)
  schema.py              Table definitions and migrations
  <domain>.py            Query methods per domain
cogs/<feature>_cog/
  main.py                Cog class + setup() (auto-loaded)
  admin.py               Admin commands (optional)
  config.py              Cog-specific constants (optional)
cogs/utils/
  embeds.py              Shared embed helpers
  rate_limiter.py        Shared API rate limiter
```

Cogs are auto-discovered at startup. Database access is via `self.bot.db` (asyncpg connection pool). See [AGENTS.md](AGENTS.md) for full development guidelines.

---

## TODO

- [ ] AI ticket triage — priority suggestions and action steps for open mod tickets
- [ ] Daily word of the day — scheduled post with conjugation/usage examples
- [ ] Practice streak tracking — consecutive day counter for active learners
- [ ] Vocab quiz — self-test on saved vocabulary notes
- [ ] Interactive AI conversations — user plays one speaker, Gemini plays the other
- [ ] Leaderboard history — past round winners and rank progression
- [ ] Practice reminders — opt-in daily DM when SRS cards are due
- [ ] Listening comprehension — TTS audio of generated dialogues
- [ ] Error pattern analysis — track weak spots in conjugation practice

## To-fix

- [ ] Centralize env var validation to avoid per-cog duplication
- [x] Align cog error handling so failures log once and user feedback is consistent
- [x] Harden on_ready channel/guild fetch handling with safe fallbacks
- [x] Prefer asyncio.get_running_loop() over get_event_loop() in async code
- [x] Guard against double-including boundary messages in summaries

---

## License

MIT
