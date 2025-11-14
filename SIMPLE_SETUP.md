# ValueCell - Simple Setup Guide for MacBook Pro

Don't worry - I'll walk you through this step by step!

## Step 1: Open Terminal

1. Press `Command + Space` to open Spotlight
2. Type "Terminal" and press Enter
3. A black or white window will open - this is Terminal

## Step 2: Get to the ValueCell Folder

If you already have the valuecell folder on your Mac:
```bash
cd valuecell
```

If you DON'T have it yet, download it first:
```bash
git clone https://github.com/ValueCell-ai/valuecell.git
cd valuecell
```

## Step 3: Create Your Configuration File

Copy the example configuration file:
```bash
cp .env.example .env
```

## Step 4: Add Your API Keys

Now we'll edit the file and add your keys. Pick ONE of these options:

### Option A: Use TextEdit (Easiest)
```bash
open -a TextEdit .env
```

### Option B: Use nano (in Terminal)
```bash
nano .env
```

## Step 5: Paste Your API Keys

The file will open. Find these lines and add your keys after the `=` sign:

```bash
# Find this line (around line 42):
OPENROUTER_API_KEY=

# Add your OpenRouter key after the = :
OPENROUTER_API_KEY=sk-or-v1-your-key-here

# Find this line (around line 50):
GOOGLE_API_KEY=

# Add your Google key:
GOOGLE_API_KEY=your-google-key-here

# Find this line (around line 91):
FINNHUB_API_KEY=

# Add your Finnhub key:
FINNHUB_API_KEY=your-finnhub-key-here
```

**If you have a Claude API key from Anthropic:**
```bash
# Find this line (around line 57):
OPENAI_API_KEY=

# You can add it here:
OPENAI_API_KEY=your-claude-or-openai-key-here
```

### Save the File:
- **If using TextEdit**: Press `Command + S`, then close the window
- **If using nano**: Press `Control + X`, then `Y`, then `Enter`

## Step 6: Run ValueCell!

Still in Terminal, type:
```bash
bash start.sh
```

This will:
- Install everything you need automatically
- Start the app
- Take 5-10 minutes the first time

## Step 7: Open ValueCell

When you see messages saying the app is running, open your web browser and go to:
```
http://localhost:1420
```

That's it! ValueCell should be running!

---

## Quick Reference

**Your API keys go in this file:**
```
valuecell/.env
```

**The keys you need to add:**
- `OPENROUTER_API_KEY=` ← Your OpenRouter key
- `GOOGLE_API_KEY=` ← Your Google key
- `FINNHUB_API_KEY=` ← Your Finnhub key
- `OPENAI_API_KEY=` ← Your Claude/OpenAI key (optional)

**To start ValueCell:**
```bash
cd valuecell
bash start.sh
```

**To stop ValueCell:**
Press `Control + C` in the Terminal window

---

## Common Issues

### "Permission denied"
Run this:
```bash
chmod +x start.sh
bash start.sh
```

### "Command not found: git"
Install Xcode Command Line Tools:
```bash
xcode-select --install
```

### The app won't start
Make sure you:
1. Added your API keys to the `.env` file
2. Saved the file
3. Are in the `valuecell` folder when running `bash start.sh`

### Still stuck?
Post in the Discord: https://discord.com/invite/84Kex3GGAh

---

**That's it!** You now have ValueCell running on your MacBook Pro 🎉
