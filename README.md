# Makima (Reze) - Advanced Human-Like Discord AI 🤖

Hey! This is a personal project I built because I was tired of generic Discord bots that feel like basic ChatGPT wrappers, forget who you are after two messages, and always sound like a helpful assistant.

I wanted to build a bot that actually feels like a *real member* of the server. Something with long-term memory, distinct personality traits, dynamic moods, grudges, and the ability to hold a natural conversation.

## 🧠 Core Architecture & Features

This isn't just a simple script that forwards messages to an API. It's a complex state machine built to simulate human behavior.

### 1. Infinite Memory (Optimized with MongoDB)
Instead of holding context in a python list until it resets, the bot uses **MongoDB (Motor)** for asynchronous memory tracking.
- **Rolling Memory Compression:** Once a channel hits 20 messages, a background task automatically triggers the AI to compress the oldest 10 messages into a dense, 200-word "long-term summary", while keeping the 10 most recent messages raw. This gives the bot infinite memory without blowing up API token limits.
- **User Relationship Tracking:** The database tracks every user's interaction streaks, last seen dates, total messages, and calculates a "closeness" score. The AI uses this to treat strangers differently than close friends.

### 2. Live Control Dashboard (Flask)
I built a centralized web panel using **Flask** (`dashboard.py`). You don't need to restart the bot to change how it acts.
- **Live Config Editing:** Tweak rate limits, grudge durations, typo probabilities, and background task timers on the fly.
- **Personality Tweaker:** Rewrite the core AI prompt live in the browser.
- **Mood Controls:** Force the bot into specific psychological states (e.g., SLEEPY, ANNOYED, DRUNK, LEWD).
- **Relationship Editor:** View database stats on every user and inject "notes" into the AI's memory about specific people.

### 3. Human Behavior Simulators
The bot has hardcoded mechanics to act less like an AI and more like a real 19-year-old girl:
- **Grudge System:** Ping her too many times too fast (spamming)? She will hold a grudge and completely ignore you for 5-10 minutes.
- **Left on Read:** She detects "dry texts" (like "ok", "lol", "k") and has a percentage chance to just react with an emoji and leave you on read.
- **Late Replies:** She occasionally simulates being distracted by waiting 5-30 seconds before typing a response.
- **Unprompted Messages & Stories:** If the chat is dead for hours, a background task might randomly drop a bored text into the channel. She also autonomously posts "Instagram story" style updates.

### 4. Dynamic Media & Image Scraping
The bot can send images, but it does so smartly:
- **The `assets` Folder (Local Memes):** You can drop reaction images into an `assets/memes/` directory. The AI knows what files are in there and can send them using internal tags. *(Note: This folder is excluded from the public repo to keep my personal images private. You must create it yourself!)*
- **Web Scraping (`[FETCH_WEB]`):** Instead of relying purely on local files, the AI can generate a search query and use `aiohttp` to scrape Reddit (SFW) or Danbooru/Gelbooru (NSFW) to find highly specific, context-relevant images on the fly without ever repeating itself.

### 5. Multi-Key API Rotation
Using Gemini Pro 3.1 can hit rate limits fast. The `ai_handler.py` allows you to input a comma-separated list of API keys. If the bot hits a `429 Too Many Requests` or `500 Internal Server Error`, it automatically rotates to the next API key and retries the generation invisibly.

## ⚙️ Setup & Installation

If you want to run this yourself, follow these steps.

1. **Clone the repo and install dependencies:**
   ```bash
   git clone <repo-url>
   cd Makima-chatbot-public
   pip install -r requirements.txt
   ```

2. **Environment Variables:**
   Copy the `.env.example` file, rename it to `.env`, and fill in the values:
   - `DISCORD_TOKEN`: Your bot token from the Discord Developer Portal.
   - `APPLICATION_ID`: Your bot's client ID.
   - `GEMINI_API_KEY`: Your Google AI Studio key. *Tip: You can comma-separate multiple keys (key1,key2,key3) and the bot will automatically rotate them!*
   - `MONGODB_URI`: Your MongoDB Atlas connection string.
   - `DASHBOARD_PASSWORD`: A custom password to lock the web dashboard.

3. **Configure Role & Channel IDs:**
   Open `bot_config.py` and `main.py` and update the hardcoded channel IDs (like `target_channel_id`, `nsfw_channel_id`, `story_channel_id`) and role IDs (gender roles, hinglish roles) to match your specific Discord server.

4. **Add Local Media (Optional):**
   If you want the bot to use local reaction images:
   - Create a folder named `assets` in the root directory.
   - Inside it, create another folder called `memes` (`assets/memes`).
   - Drop your `.jpg` / `.png` files in there.

5. **Boot it up:**
   Run the main bot script:
   ```bash
   python main.py
   ```
   To run the dashboard alongside it, execute `dashboard.py` using Flask or Gunicorn.

Feel free to fork it, rip out the code, or steal the memory compression pipelines for your own projects!
