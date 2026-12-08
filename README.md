# 🤖 Telegram Anonymous Chat Bot

<div align="center">

**Discover people. Start conversations. Stay anonymous.**

A Python-powered Telegram bot for anonymous messaging, user discovery, and connecting with new people.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Telethon](https://img.shields.io/badge/Telethon-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</div>

---

## 📌 Overview

**Telegram Anonymous Chat Bot** is an interactive Telegram bot developed with Python and Telethon, designed to help users discover new people and communicate anonymously.

The bot provides an integrated environment for creating user profiles, finding conversation partners, exchanging anonymous messages, sending direct messages, and managing user interactions.

It uses SQLAlchemy ORM for database operations and follows a repository-based architecture to organize data access.

## ✨ Features

### 👤 User Profiles
- Create and manage personal profiles.
- Add first name, last name, gender, age, province, and city.
- Write and update profile biographies.
- Upload profile pictures.
- View personal and other users' profiles.
- Display profile likes and user activity information.
- Edit profile details.
- Delete user accounts.

### 💬 Anonymous Messaging
- Generate a personal anonymous messaging link.
- Receive anonymous messages from other Telegram users.
- Send anonymous messages without directly revealing the sender's identity through the bot.
- Read incoming messages.
- Reply to anonymous messages.
- Share personal links on social media.

### 🔎 User Discovery & Matching
- Find random users.
- Search for users by gender.
- Filter users by age.
- Search based on province and city.
- Discover profiles matching selected preferences.
- View matched users' profiles.

### 🤝 Social Interaction
- Send chat requests to other users.
- Accept and manage chat requests.
- Start direct conversations.
- Send direct messages.
- Like user profiles.
- Block and unblock users.
- View user activity information.

### 💌 Anonymous Contact
- Connect with a target user through their Telegram username.
- Forward a message from a target user to check their membership.
- Send messages anonymously through the bot.

### 🛡️ Reporting & Moderation
- Report inappropriate users.
- Select a reason when submitting a report.
- Notify administrators about user reports.
- Track report counts during runtime.
- Send warnings to reported users.
- Apply temporary restrictions through moderation controls.
- Provide administrator support.

### ⚙️ Bot Interface
- Interactive Telegram keyboards.
- Inline callback buttons.
- Channel membership verification.
- User guidance and help section.
- Personal invitation links.
- Conversation management.

---

## 🧰 Technology Stack

| Technology | Description |
|---|---|
| Python | Core application language |
| Telethon | Telegram client and bot communication |
| SQLAlchemy | ORM and database management |
| SQLite | Default database configuration |
| Docker | Containerization support |
| Docker Compose | Service orchestration configuration |
| SOCKS5 Proxy | Optional proxy connectivity |

---

## 🏗️ Architecture

The project separates its main responsibilities into dedicated modules:

| Module | Responsibility |
|---|---|
| `config.py` | Environment variables, Telegram settings, database configuration |
| `models.py` | Database models and ORM relationships |
| `repository.py` | Database access and repository operations |
| `logger.py` | Application logging |
| `exceptions.py` | Custom exception definitions |
| `iran_location.py` | Iranian province and city data |
| `__main__.py` | Main bot application and event handlers |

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
├── check_users.py
├── cleanup.py
├── Dockerfile
├── docker-compose.yaml
├── requirements.txt
├── LICENSE
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Before running the project, make sure you have:

- Python 3.8 or newer.
- Git.
- A Telegram account.
- A Telegram bot token.
- Telegram API credentials.

### 1. Create a Telegram Bot

Open [@BotFather](https://t.me/BotFather) and create a new bot using:

```text
/newbot
```

Copy the generated bot token.

### 2. Get Telegram API Credentials

Visit:

[https://my.telegram.org](https://my.telegram.org)

Obtain your:

- `API_ID`
- `API_HASH`

### 3. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Telegram-Anonymous-Chat-Bot.git

cd Telegram-Anonymous-Chat-Bot
```

Replace `YOUR_USERNAME` with your GitHub username.

### 4. Create a Virtual Environment

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 5. Install Dependencies

```bash
python -m pip install --upgrade pip

pip install -r requirements.txt
```

### 6. Configure Environment Variables

Create a `.env` file in the project root:

```env
# Telegram Configuration
BOT_TOKEN=your_bot_token
YOUR_BOT_USERNAME=your_bot_username
API_ID=your_api_id
API_KEY=your_api_hash

# Optional Proxy Configuration
PROXY_PROTOCOL=socks5
PROXY_HOST=
PROXY_PORT=9050

# Database Configuration
SQL_TYPE=sqlite
SQL_DATABASE=anonbotdb.sqlite3
```

Replace the example values with your actual credentials.

**Important:** Never upload your `.env` file, Telegram session files, or private credentials to GitHub.

### 7. Run the Bot

From the project root directory, execute:

```bash
python -m telegram_anonymous_bot
```

The application will connect to Telegram and initialize its database connection.

---

## 🐳 Docker Support

The repository includes Docker configuration files:

- `Dockerfile`
- `docker-compose.yaml`

Before deployment, review the Docker Compose services and environment variables to ensure they match your database configuration.

The Docker configuration may require adjustments before it can run successfully.

---

## 🔐 Security Considerations

Security is important for any application handling user conversations and personal information.

Recommended precautions:

- Keep Telegram bot tokens and API credentials private.
- Never commit `.env` files.
- Exclude database files, session files, logs, and user-uploaded media from version control.
- Protect database credentials.
- Review administrator IDs before deployment.
- Use appropriate access controls for stored user information.
- Review data retention and privacy requirements before operating a public instance.

**Deployment note:** Some moderation state, including report counters and temporary restrictions, is maintained in application memory in the current implementation. Such state does not automatically persist across process restarts.

---

## 📄 License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Built with Python ❤️**

*Discover new connections through anonymous conversations.*

</div>
