# 🤖 Telegram Anonymous Chat Bot

<p align="center">
  <strong>A feature-rich anonymous messaging and stranger matching bot for Telegram.</strong>
  <br/>
  Built with Python, Telethon, and SQLAlchemy.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Telethon-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
</p>

---

## 📖 Overview

**Telegram Anonymous Chat Bot** is a Python-based Telegram bot designed to connect people through anonymous conversations and personalized matching.

Users can create anonymous profiles, discover new people, start random conversations, send anonymous messages, and connect with others based on their preferences — all through an interactive Telegram interface.

The project uses **Telethon** for Telegram communication and **SQLAlchemy ORM** with the Repository Pattern for database operations.

## ✨ Features

### 🔐 User Registration & Profiles
- Mandatory Telegram channel membership verification.
- Create personalized profiles.
- Add name, gender, age, province, city, and bio.
- Upload an optional profile picture.
- Edit profile information.
- View profile details and received likes.
- Delete user accounts.

### 💬 Anonymous Messaging
- Send anonymous messages to other users.
- Generate a personal anonymous messaging link.
- Share personal links on social media.
- Receive and read incoming anonymous messages.
- Reply to anonymous messages.
- Block and unblock users.

### 🔎 Stranger Matching System

Discover new people through different matching options:

- 🎲 Random user matching.
- 👦 Search for male users.
- 👧 Search for female users.
- 🎯 Filtered user matching.
- Age-based search.
- Province and city-based search.
- View matched users' profiles.
- Like other users' profiles.

### 💌 Connect to Your Crush

A dedicated anonymous messaging feature that allows users to contact someone they are interested in.

Users can:
- Enter the target person's Telegram username.
- Forward a message from the target person.
- Send messages anonymously through the bot.

### 🛡️ Moderation & Administration
- User reporting system.
- Report reason selection.
- Admin moderation tools.
- User warnings.
- Temporary user restrictions.
- Account management.
- Direct support communication with administrators.

### 🧰 Additional Features
- Interactive Telegram keyboards.
- Profile management.
- Chat request handling.
- Conversation management.
- Chat termination and confirmation.
- User blocking controls.
- Help and support system.
- Invitation links.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Telethon | Telegram Bot API interaction |
| SQLAlchemy ORM | Database management |
| Repository Pattern | Data access architecture |
| SQLite / MySQL | Database support |
| Docker | Containerization and deployment |
| Docker Compose | Multi-service management |
| Tor Proxy | Optional proxy connection |

---

## 📂 Project Structure

```text
Telegram-Anonymous-Chat-Bot/
│
├── telegram_anonymous_bot/
│   ├── __init__.py
│   ├── __main__.py
│   ├── config.py
│   ├── exceptions.py
│   ├── iran_location.py
│   ├── logger.py
│   ├── models.py
│   └── repository.py
│
├── storage/
├── Dockerfile
├── docker-compose.yaml
├── requirements.txt
├── .env
├── .gitignore
├── LICENSE
└── README.md
```

---

## ⚙️ Installation & Configuration

### 1. Prerequisites

Make sure you have installed:

- Python 3.8 or newer.
- Git.
- A Telegram account.

### 2. Create a Telegram Bot

1. Open [@BotFather](https://t.me/BotFather).
2. Create a new bot using `/newbot`.
3. Copy your bot token.

Next, obtain your Telegram API credentials from:

[https://my.telegram.org](https://my.telegram.org)

You will need:
- API ID
- API Hash

### 3. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Telegram-Anonymous-Chat-Bot.git

cd Telegram-Anonymous-Chat-Bot
```

### 4. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure Environment Variables

Create a `.env` file in the project root directory:

```env
# Telegram Configuration
BOT_TOKEN=your_bot_token
YOUR_BOT_USERNAME=@your_bot_username
API_ID=your_api_id
API_KEY=your_api_hash

# Proxy Configuration (Optional)
PROXY_PROTOCOL=socks5
PROXY_HOST=localhost
PROXY_PORT=9050

# Database Configuration
SQL_TYPE=sqlite
SQL_DATABASE=anonbotdb.sqlite3
```

Replace the example values with your actual Telegram credentials.

**Important:** Never commit your `.env` file or expose your Telegram credentials publicly.

### 7. Run the Bot

```bash
python -m telegram_anonymous_bot
```

Your bot should now connect to Telegram and initialize its database.

---

## 🐳 Docker Deployment

The project also includes Docker and Docker Compose configuration for containerized deployment.

Start the services with:

```bash
docker-compose up -d
```

Stop the services:

```bash
docker-compose down
```

The Docker Compose configuration includes services for the bot, database infrastructure, proxy, and database administration.

---

## 🔒 Security Notes

- Keep your Telegram Bot Token private.
- Never upload API credentials or database passwords.
- Keep environment files out of version control.
- Protect user data and database backups.
- Configure administrator access carefully.

---

## 📄 License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for more information.

---

<p align="center">
  <strong>Built with Python ❤️</strong>
  <br/>
  <sub>Connecting people anonymously, one conversation at a time.</sub>
</p>
