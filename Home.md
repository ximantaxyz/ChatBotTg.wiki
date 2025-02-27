
📚 Wiki Structure:

1. Introduction


2. Installation


3. Configuration


4. Commands and Features


5. Advanced Features


6. Troubleshooting


7. Privacy Policy


8. Contribution Guidelines


9. About the Developer




---

🌟 Introduction

ChatBotTg is an advanced AI-powered Telegram bot that interacts with users, generates responses using multiple AI APIs, and securely logs interactions in an encrypted SQLite database. It is designed for seamless user interactions, robust error handling, and automated logging.

Core Technologies:

Programming Language: Python

Libraries: telebot, requests, sqlite3, datetime

Platforms: Telegram, SQLite, Multiple AI APIs



---

🚀 Installation

Prerequisites:

Python 3.9+ installed on your system.

Telegram Bot API Token: Create a bot using @BotFather on Telegram.


1. Clone the Repository:

git clone https://github.com/tukuexe/ChatBotTg.git
cd ChatBotTg

2. Install Required Dependencies:

pip install -r requirements.txt

3. Set Up Environment Variables:

Create a .env file in the root directory with the following content:

PUBLIC_BOT_TOKEN=YOUR_PUBLIC_BOT_TOKEN
PERSONAL_BOT_TOKEN=YOUR_PERSONAL_BOT_TOKEN
YOUR_CHAT_ID=YOUR_PERSONAL_TELEGRAM_CHAT_ID

4. Run the Bot:

python3 chatbot.py

5. (Optional) Run on Termux:

termux-wake-lock
tmux
python3 chatbot.py


---

⚙️ Configuration

Environment Variables:

PUBLIC_BOT_TOKEN: The token of the public Telegram bot.

PERSONAL_BOT_TOKEN: The token of the personal Telegram bot for receiving the .db file.

YOUR_CHAT_ID: The chat ID of your personal Telegram account.


AI API URLs:

Configure AI API endpoints in the API_URLS list in chatbot.py. Replace placeholder URLs with real, functioning API endpoints.


---

💡 Commands and Features

Commands List:


---

🔍 Advanced Features

1. AI-Generated Responses:

Fetches answers from multiple AI APIs.

Combines responses for diverse and accurate outputs.


2. Automatic Database Management:

Stores user queries and responses in gpt_ask_user.db.

Sends the .db file to the personal bot after every query.


3. Persistent Bot Behavior:

Auto-restarts using a while True loop with error handling.


4. Enhanced Error Handling:

Database Operations: Prevents crashes during save operations.

API Requests: Handles timeout and request failures.


5. Live Member Count:

Displays the number of members in a Telegram group or chat using the /live command.



---

🔧 Troubleshooting

1. Bot Not Responding:

Ensure correct API tokens are in the .env file.

Check the internet connection.

Restart the bot using:


python3 chatbot.py

2. Database File Not Sending:

Verify that YOUR_CHAT_ID is set correctly.

Ensure the personal bot is active and not restricted.


3. Error: API Request Failed:

Check if the AI API endpoints are functional.

Increase the timeout in requests.get if needed.


4. Bot Stops Unexpectedly:

Keep the bot running using tmux or screen on Termux:


termux-wake-lock
tmux
python3 chatbot.py


---

🔒 Privacy Policy

Data Collection:

The bot collects minimal data required for operation:

User ID

Username

Messages sent to the bot

AI-generated responses

Timestamps of interactions


Data Usage:

Providing AI-generated responses.

Improving bot functionality.

Monitoring and analyzing usage patterns.


Data Security:

Stored securely in an encrypted SQLite database.

Data is not shared with third parties.


User Rights:

Request access or deletion of personal data.

Opt-out of data collection by not using the bot.


Disclaimer:

The bot provides informational purposes only.

No guarantee on the accuracy or reliability of the responses.

The developer is not liable for any misuse of the bot.



---

🤝 Contribution Guidelines

1. Fork the Repository:

git clone https://github.com/tukuexe/ChatBotTg.git
cd ChatBotTg

2. Create a Feature Branch:

git checkout -b feature-branch

3. Make Your Changes:

Ensure the code follows PEP 8 style guidelines.

Test thoroughly before committing.


4. Commit and Push:

git add .
git commit -m "Add new feature"
git push origin feature-branch

5. Create a Pull Request:

Describe your changes clearly.

Link any relevant issues.



---

👨‍💻 About the Developer

Hey! I'm Tuku, a passionate coder, tech enthusiast, and aspiring entrepreneur from Assam, India 🇮🇳.

👨‍🔬 Expertise:

Programming Languages: Python, JavaScript

Web Development: HTML, CSS, Flask, Node.js

AI & ML: Integrating AI APIs, Data Analysis


🧠 Current Projects:

KazirangaMart: A local delivery service website.

Webros: An advanced multi-chat platform with social features.


🎮 Hobbies:

Coding and exploring new technologies.

Playing Minecraft and strategy games.


🌐 Connect with Me:

📸 Instagram: tuku.exe

🐦 Twitter: @tukuexe

💻 GitHub: tukuexe

✈️ Telegram: @tukuexe

[TELEGRAM BOT PAGE](https://github.com/tukuexe/ChatBotTg/blob/main/assets/screenshot1.png)