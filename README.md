# Advanced AI Discord Bot 🤖

Hey! This is a personal project I built because I was tired of generic Discord bots that feel like basic ChatGPT wrappers and forget who you are after two messages. 

I wanted to build a bot that actually feels like a real member of the server—something with long-term memory, distinct personality traits, and the ability to hold a natural conversation.

## What's under the hood?

* **Infinite Memory (Optimized):** Instead of just holding context in memory until it resets, I hooked it up to a MongoDB database. It uses a custom "rolling memory compression" system. This means it tracks relationships and context for every individual user forever, but compresses the data so the API token limits don't blow up.
* **Live Control Dashboard:** I built a centralized web panel using Flask. It lets me tweak the bot's mood, control moderation settings, and monitor background tasks in real-time directly from my browser without having to restart the script.
* **Powered by Gemini 3.1 Pro:** The core AI brain, augmented with custom link detection, media pipelines, and server-event awareness so it doesn't sound like a generic assistant.

## The `assets` Folder (Important Setup Note!)

You'll notice there is no `assets` folder included in this repo. I excluded it to keep my personal images out of the public source code.

If you want the bot to be able to send reaction images, memes, or pictures:
1. Create a folder named `assets` in the root directory.
2. Inside it, create another folder called `memes` (so `assets/memes/`).
3. Drop your images (jpg, png, etc.) in there. The code is already set up to pick them up and use them dynamically!

## How to run it yourself

1. Clone the repo and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Copy the `.env.example` file and rename it to `.env`. 
3. Fill in your actual credentials (Discord Token, Gemini/Groq API key, MongoDB URI, etc.).
4. Set up your `assets/memes` folder with your own images if you want media capabilities.
5. Boot it up:
   ```bash
   python main.py
   ```
   *(If you want to use the web dashboard, just run `dashboard.py` or hit the Flask route depending on how you've set your host).*

Feel free to fork it, rip out the code, or use the memory pipelines for your own projects!
