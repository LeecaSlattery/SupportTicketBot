# SupportTicketBot

A Discord support ticket bot built with discord.py, iosqlite, and python-dotenv, featuring a /setup wizard, persistent ticket panels, staff management tools, and HTML transcript generation.

## Features

- **Interactive /setup Wizard**: Configure ticket categories, staff roles, log channels, and ticket panels directly in Discord.
- **Ticket Lifecycle Management**: Persistent ticket creation panels, claiming, closing, user management (/adduser, /removeuser), and /ticketinfo.
- **Staff Tools**:
  - /snippet — Reusable canned responses
  - /note — Internal staff notes on tickets
  - /priority — Set ticket priority levels
  - /blacklist — Manage blacklisted users
  - /stats — View ticket and staff statistics
  - /findticket & /listopen — Search and list open tickets
- **HTML Transcripts**: Automatically generates readable HTML transcripts (utils/transcript.py) when tickets are closed.
- **SQLite Persistence**: Async SQLite storage via iosqlite (utils/database.py).

## Project Structure

\\\
SupportTicketBot/
├── bot.py                 # Bot entry point & extension loader
├── config.py              # Configuration & defaults
├── requirements.txt       # Python dependencies
├── .env.example           # Environment variable template
├── cogs/
│   ├── __init__.py
│   ├── help.py            # /help command
│   ├── setup.py           # /setup wizard
│   ├── staff.py           # Staff slash commands
│   └── tickets.py         # Ticket lifecycle & persistent views
└── utils/
    ├── __init__.py
    ├── database.py        # Async SQLite database layer
    └── transcript.py      # HTML transcript generator
\\\

## Setup & Installation

1. **Clone the repository**
   \\\ash
   git clone https://github.com/LeecaSlattery/SupportTicketBot.git
   cd SupportTicketBot
   \\\

2. **Create a virtual environment and install dependencies**
   \\\ash
   python3 -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   \\\

3. **Configure environment variables**
   \\\ash
   cp .env.example .env
   \\\
   Edit .env and set your Discord bot token:
   \\\env
   DISCORD_TOKEN=your_bot_token_here
   \\\
   > **Note:** Ensure **Message Content Intent** and **Server Members Intent** are enabled in the Discord Developer Portal.

4. **Run the bot**
   \\\ash
   python3 bot.py
   \\\

## Contributing

1. Fork the repository and create a feature branch (git checkout -b feature/your-feature).
2. Make your changes and verify syntax (python3 -m py_compile bot.py config.py cogs/*.py utils/*.py).
3. Commit your changes and open a Pull Request.
