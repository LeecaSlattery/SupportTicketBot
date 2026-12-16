# TODO

## Project & Infrastructure
- [x] Fix module directory structure (cogs/tickets.py, utils/database.py, utils/transcript.py)
- [x] Add equirements.txt and .gitignore
- [x] Add README.md with setup and usage instructions
- [ ] Pin exact dependency versions in equirements.txt after testing in a clean venv
- [ ] Add a LICENSE file

## Code Quality & Testing
- [ ] Add unit tests for utils/database.py and utils/transcript.py
- [ ] Add GitHub Actions CI workflow (linting with uff + py_compile / pytest)
- [ ] Add structured logging (logging module) instead of print() in ot.py
- [ ] Review error handling for Discord API permission errors (discord.Forbidden)

## Features & Enhancements
- [ ] Auto-close inactive tickets after configurable timeout
- [ ] Ticket rating / feedback prompt on close
- [ ] Exportable transcript archive or web-viewable transcript option

## Branding & Discord Listing
- [ ] Create a Discord bot **AVATAR** image
- [ ] Create a Discord bot **BANNER** image
- [ ] Write a Discord bot **description**
- [ ] Choose **5 Discord tags** for the bot
