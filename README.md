# 🌤️ Automated Weather Email Workflow (n8n)

An automated weather reporting system built using **n8n**, **OpenWeatherMap API**, and **Gmail**.

This workflow automatically sends a formatted 5-day weather forecast email every morning at 9 AM.

---

## 🚀 Features

- ⏰ Scheduled daily execution (9 AM)
- 🌍 Fetches 5-day weather forecast
- 🎨 Generates clean HTML email with:
  - Weather emojis
  - Temperature & "feels like"
  - Wind speed
  - Humidity levels
  - Daily averages
- 📧 Automatically sends email via Gmail
- 💻 Custom JavaScript formatting inside Code node

---

## 🏗 Workflow Architecture

Schedule Trigger (9 AM)
        ↓
OpenWeatherMap (5 Day Forecast)
        ↓
Code Node (HTML Formatting + Emoji Logic)
        ↓
Gmail Node (Send Email)

---

## 🛠 Technologies Used

- n8n
- OpenWeatherMap API
- Gmail OAuth2
- JavaScript (Code Node)

---

## 📌 How It Works

1. The Schedule Trigger runs daily at 9 AM.
2. OpenWeatherMap fetches 5-day forecast for the configured city.
3. A JavaScript Code node:
   - Filters daytime hours (6 AM – 8 PM)
   - Adds weather emojis
   - Calculates daily averages
   - Generates formatted HTML
4. Gmail node sends the formatted weather report email.

---

## 📧 Email Output Includes

- Time-based forecast rows
- Weather condition with emoji
- Temperature & feels-like value
- Wind speed (km/h)
- Humidity level description
- Daily average statistics

---

## 📦 Setup Instructions

### 1️⃣ Import Workflow

1. Open n8n
2. Click **Import Workflow**
3. Upload the JSON file
4. Save & Activate

---

### 2️⃣ Configure Credentials

You must add your own credentials:

#### ✅ OpenWeatherMap API
- Create account at: https://openweathermap.org/api
- Generate API key
- Add credential in OpenWeatherMap node

#### ✅ Gmail OAuth2
- Connect your Gmail account inside n8n
- Authorize email access

---

## 📂 Project Structure

Weather-Email/
│
├── weather-email-workflow.json
└── README.md


---

## ⚙️ Configuration

- Default city: **San Francisco**
- Schedule: **9:00 AM daily**
- Email subject: "Weather Update"

You can modify:
- City name
- Email recipient
- Schedule time
- Email formatting

---

## 🔐 Security Note

API keys and Gmail credentials are NOT included in this repository.
Please configure your own credentials inside n8n.

---

## 🎯 Use Cases

- Daily personal weather updates
- Automation portfolio project
- Learning n8n workflows
- Email automation demo

---

## 🚀 Future Improvements

- Multi-city support
- Dynamic city selection
- Weekly summary email
- Telegram/WhatsApp integration
- Dark-mode email template

---

## 👩‍💻 Author

Built using n8n automation platform  
Weather automation project
