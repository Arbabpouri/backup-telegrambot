# Backup Telegram Bot

A lightweight Python script using Telethon to automatically send backup files from a VPS or host machine to specified Telegram admin accounts.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Telethon](https://img.shields.io/badge/Telethon-1.27.0-26A5E4?logo=telegram&logoColor=white)

## Features

- **Multi-Admin Delivery**: Sends backup notifications and files to one or more Telegram user IDs listed in `adminsUserIds`.
- **Multiple File Targets**: Iterates through a configurable list of file paths (`directorys`) and attaches each existing file with its path in the caption.
- **Timestamped Reports**: Sends a timestamped header message before delivering files for each run.
- **Safe Path & Error Handling**: Skips missing file paths automatically and handles per-file send errors without aborting the remaining files.
- **Cron-Ready**: Designed as a single-run async script that can be executed manually or scheduled via `cron`.

## Tech Stack

- **Language**: Python (`asyncio`)
- **Telegram Client**: `Telethon==1.27.0`
- **Dependencies**: `aiocron==1.8` (included in `requirements.txt`)

## Project Structure

```text
backup-telegrambot/
├── main.py            # Bot configuration and async backup sender
├── requirements.txt   # Python dependencies
└── README.md          # Project documentation
```

## Getting Started

### Prerequisites

- Python 3
- A Telegram `api_id` and `api_hash` from [my.telegram.org](https://my.telegram.org)
- A Telegram bot token from [@BotFather](https://t.me/BotFather)
- Your numeric Telegram user ID (each admin must start/message the bot at least once so the bot can deliver files to them)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Arbabpouri/backup-telegrambot.git
   cd backup-telegrambot
   ```

2. (Optional) Create and activate a virtual environment:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Configuration

Edit the `config` dictionary in [`main.py`](main.py):

```python
config = {
    "apiID": 123456,
    "apiHash": "your_api_hash",
    "botToken": "your_bot_token",
    "directorys": [r"./log.txt"],
    "adminsUserIds": [123456789],
}
```

| Key | Type | Description |
| --- | --- | --- |
| `apiID` | `int` | Telegram API ID from my.telegram.org |
| `apiHash` | `str` | Telegram API Hash from my.telegram.org |
| `botToken` | `str` | Bot token obtained from `@BotFather` |
| `directorys` | `list[str]` | List of file paths to send as backups (missing paths are skipped) |
| `adminsUserIds` | `list[int]` | List of Telegram user IDs to receive the backup files |

## Usage

Run the script directly to send backups immediately:

```bash
python3 main.py
```

### Scheduling with Cron

To run the backup automatically on a schedule (e.g., every day at 03:00), add an entry to your crontab (`crontab -e`):

```cron
0 3 * * * cd /path/to/backup-telegrambot && /usr/bin/python3 main.py >> /var/log/backup-telegrambot.log 2>&1
```

## Contact

- Telegram: [@Arbabpouri](https://t.me/Arbabpouri)
