# 🌤️ Daily Weather Data Collection and Email Alert System

An automated n8n workflow that collects weather data for multiple cities, generates intelligent alerts, stores data in Supabase, and sends beautiful HTML email reports daily.

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-FF6D5A)
![OpenWeatherMap](https://img.shields.io/badge/API-OpenWeatherMap-orange)
![Supabase](https://img.shields.io/badge/Database-Supabase-3ECF8E)
![Gmail](https://img.shields.io/badge/Email-Gmail%20SMTP-EA4335)

---

## 📋 Table of Contents

1. [Project Overview](#-project-overview)
2. [Workflow Screenshot](#-workflow-screenshot)
3. [Features](#-features)
4. [Architecture](#-architecture)
5. [Prerequisites](#-prerequisites)
6. [Step-by-Step Setup Guide](#-step-by-step-setup-guide)
   - [Step 1: OpenWeatherMap API Setup](#step-1-openweathermap-api-setup)
   - [Step 2: Supabase Database Setup](#step-2-supabase-database-setup)
   - [Step 3: Gmail SMTP Setup](#step-3-gmail-smtp-setup)
   - [Step 4: n8n Workflow Import](#step-4-n8n-workflow-import)
7. [Configuration Reference](#-configuration-reference)
8. [Alert Logic Explained](#-alert-logic-explained)
9. [Database Schema](#-database-schema)
10. [Troubleshooting](#-troubleshooting)
11. [Author](#-author)

---

## 🎯 Project Overview

This project automates daily weather monitoring across multiple global cities. Every day at 8:00 AM, the workflow:

1. **Fetches** real-time weather data from OpenWeatherMap API
2. **Processes** and cleans the data
3. **Generates** intelligent weather alerts (rain, heat, frost)
4. **Stores** all data in a Supabase PostgreSQL database
5. **Sends** a beautifully formatted HTML email report

---

## 📸 Workflow Screenshot

![Workflow Overview](screenshots/workflow-overview.png)

*Successfully executed workflow showing all 9 nodes processing weather data for 5 cities (London, New York, Tokyo, Sydney, Paris)*

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| ⏰ **Scheduled Execution** | Runs automatically daily at 8:00 AM |
| 🌍 **Multi-City Support** | Monitor 5+ cities in a single run |
| 🌡️ **Real-time Data** | Live weather from OpenWeatherMap API |
| ⚠️ **Smart Alerts** | Detects precipitation, heat waves, frost |
| 💾 **Data Persistence** | Stores history in Supabase PostgreSQL |
| 📧 **Email Reports** | Professional HTML emails with styling |
| ⚙️ **Configurable** | Easy to customize cities, recipients |

---

## 🏗️ Architecture

```
┌─────────────────┐
│  Daily Trigger  │ ──── Runs at 8:00 AM daily
│   (Schedule)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Workflow     │ ──── API keys, cities, email settings
│  Configuration  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Split Cities   │ ──── "London,New York,Tokyo" → [London], [New York], [Tokyo]
│   into Items    │
└────────┬────────┘
         │
         ▼ (loops for each city)
┌─────────────────┐
│  Fetch Weather  │ ──── OpenWeatherMap API call
│ from OpenWeather│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Clean Weather  │ ──── Extract temp, humidity, wind, etc.
│      Data       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Generate Alert  │ ──── Check for rain/heat/frost conditions
│   and Summary   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Insert into  │ ──── Save to Supabase PostgreSQL
│    Supabase     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Aggregate All  │ ──── Combine all cities for email
│  City Results   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Send Daily    │ ──── Gmail SMTP → HTML email
│  Weather Email  │
└─────────────────┘
```

---

## 📦 Prerequisites

Before starting, you need:

- [ ] **n8n account** - [Sign up free at n8n.io](https://n8n.io/)
- [ ] **OpenWeatherMap account** - [Get free API key](https://openweathermap.org/api)
- [ ] **Supabase account** - [Create free project](https://supabase.com/)
- [ ] **Gmail account** - With 2FA enabled for App Password

---

## 🚀 Step-by-Step Setup Guide

### Step 1: OpenWeatherMap API Setup

OpenWeatherMap provides free weather data for any city in the world.

#### 1.1 Create Account
1. Go to [https://openweathermap.org/](https://openweathermap.org/)
2. Click **Sign Up** (top right)
3. Fill in your details and verify email

#### 1.2 Get API Key
1. After login, go to [https://home.openweathermap.org/api_keys](https://home.openweathermap.org/api_keys)
2. You'll see a default API key, or click **Generate** to create new one
3. **Copy your API key**

#### 1.3 API Details Used in This Project

| Setting | Value |
|---------|-------|
| **API Endpoint** | `https://api.openweathermap.org/data/2.5/weather` |
| **API Key** | `7eda40c9ea3d3e8131a4e6bde2d4ce72` |
| **Parameters** | `q={city}&appid={API_KEY}&units=metric` |
| **Free Tier Limit** | 1,000 calls/day, 60 calls/minute |

#### 1.4 Test Your API Key
Open this URL in your browser (replace with your key):
```
https://api.openweathermap.org/data/2.5/weather?q=London&appid=7eda40c9ea3d3e8131a4e6bde2d4ce72&units=metric
```

You should see JSON response with London's weather data.

> ⚠️ **Note**: New API keys take 10-15 minutes to activate!

---

### Step 2: Supabase Database Setup

Supabase is a free PostgreSQL database with REST API.

#### 2.1 Create Supabase Project
1. Go to [https://supabase.com/](https://supabase.com/)
2. Click **Start your project** → Sign in with GitHub
3. Click **New Project**
4. Fill in:
   - **Name**: `weather-monitoring` (or any name)
   - **Database Password**: Create a strong password (save it!)
   - **Region**: Choose closest to you
5. Click **Create new project** (takes ~2 minutes)

#### 2.2 Get Your API Credentials

After project is created:

1. Go to **Settings** (gear icon) → **API**
2. Find and copy:

| Setting | Value |
|---------|-------|
| **Project URL** | `https://kumdlouynhdgvyjhqwrj.supabase.co` |
| **API Key (anon public)** | `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Imt1bWRsb3V5bmhkZ3Z5amhxd3JqIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjYwNzUzNjMsImV4cCI6MjA4MTY1MTM2M30.m3-RmnGk4_1QXBAf6VUBeAa4ds2saw1QQGtdV3NzPDA` |

#### 2.3 Create the Database Table

1. In Supabase dashboard, click **SQL Editor** (left sidebar)
2. Click **New Query**
3. Paste this SQL and click **Run**:

```sql
-- Create weather_logs table
CREATE TABLE weather_logs (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    run_at TIMESTAMP WITH TIME ZONE NOT NULL,
    city TEXT NOT NULL,
    temperature FLOAT NOT NULL,
    temperature_unit TEXT DEFAULT 'C',
    condition TEXT,
    humidity INTEGER,
    wind_speed FLOAT,
    alert_type TEXT,
    raw_response JSONB,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Create indexes for faster queries
CREATE INDEX idx_weather_logs_city ON weather_logs(city);
CREATE INDEX idx_weather_logs_run_at ON weather_logs(run_at DESC);

-- Enable Row Level Security
ALTER TABLE weather_logs ENABLE ROW LEVEL SECURITY;

-- Allow inserts from API (required for n8n)
CREATE POLICY "Allow anonymous inserts" ON weather_logs
    FOR INSERT TO anon WITH CHECK (true);

-- Allow reads from API
CREATE POLICY "Allow anonymous selects" ON weather_logs
    FOR SELECT TO anon USING (true);
```

4. You should see "Success. No rows returned"

#### 2.4 Verify Table Created

1. Go to **Table Editor** (left sidebar)
2. You should see `weather_logs` table
3. Click on it to see the columns

---

### Step 3: Gmail SMTP Setup

Gmail requires an **App Password** (not your regular password) for SMTP.

#### 3.1 Enable 2-Factor Authentication

1. Go to [https://myaccount.google.com/security](https://myaccount.google.com/security)
2. Under "How you sign in to Google", click **2-Step Verification**
3. Follow steps to enable it (if not already enabled)

#### 3.2 Create App Password

1. Go to [https://myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)
2. You may need to sign in again
3. Under "App name", type: `n8n Weather`
4. Click **Create**
5. **Copy the 16-character password** (looks like: `abcd efgh ijkl mnop`)
6. **Save this password** - you won't see it again!

#### 3.3 Gmail SMTP Settings

| Setting | Value |
|---------|-------|
| **Host** | `smtp.gmail.com` |
| **Port** | `465` (SSL) or `587` (TLS) |
| **User** | Your Gmail address (e.g., `writeganeshhemanth@gmail.com`) |
| **Password** | Your 16-character App Password |
| **Secure** | SSL/TLS |

#### 3.4 Create SMTP Credential in n8n

1. In n8n, go to **Credentials** (left sidebar)
2. Click **Add Credential**
3. Search for **SMTP**
4. Fill in:

```
User: writeganeshhemanth@gmail.com
Password: [Your 16-character App Password]
Host: smtp.gmail.com
Port: 465
SSL/TLS: true
```

5. Click **Save**

---

### Step 4: n8n Workflow Import

#### 4.1 Import the Workflow

1. Open your n8n instance
2. Click **⋮** (menu icon, top right)
3. Select **Import from File**
4. Choose `Daily_Weather_Data_Collection_and_Email_Alert_System.json`
5. Workflow will appear in the editor

#### 4.2 Configure the Workflow

After import, update these nodes:

##### A. Workflow Configuration Node
Click on it and verify/update:
```javascript
openWeatherApiKey: "7eda40c9ea3d3e8131a4e6bde2d4ce72"
cities: "London,New York,Tokyo,Sydney,Paris"
emailRecipient: "your-email@gmail.com"  // Change to your email
```

##### B. Insert into Supabase Node
Verify the URL and headers contain your Supabase credentials:
```
URL: https://kumdlouynhdgvyjhqwrj.supabase.co/rest/v1/weather_logs

Headers:
- apikey: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
- Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

##### C. Send Daily Weather Email Node
1. Click on the node
2. Set **From Email**: `writeganeshhemanth@gmail.com`
3. Under **Credential to connect with**, select your SMTP credential
4. If no credential exists, click **Create New** and enter Gmail SMTP settings

#### 4.3 Test the Workflow

1. Click **Execute Workflow** button (play icon)
2. Watch each node turn green as it executes
3. Check:
   - Supabase Table Editor for new rows
   - Your email inbox for the weather report

#### 4.4 Activate for Daily Runs

1. Toggle **Active** switch (top right) to ON
2. Workflow will now run automatically at 8:00 AM daily

---

## ⚙️ Configuration Reference

All configurable values are in the **Workflow Configuration** node:

| Parameter | Description | Default Value |
|-----------|-------------|---------------|
| `openWeatherApiKey` | Your OpenWeatherMap API key | `7eda40c9ea3d3e8131a4e6bde2d4ce72` |
| `cities` | Comma-separated city names | `London,New York,Tokyo,Sydney,Paris` |
| `supabaseTableName` | Database table name | `weather_logs` |
| `emailRecipient` | Who receives the report | Your email |
| `maxRetries` | API retry attempts | `3` |
| `retryDelaySeconds` | Delay between retries | `5` |
| `additionalMetrics` | Extra data to collect | `visibility,feels_like,clouds,uv_index` |

### Adding More Cities

Edit the `cities` value:
```
London,New York,Tokyo,Sydney,Paris,Berlin,Mumbai,Dubai,Toronto,Singapore
```

### Changing Schedule Time

1. Click **Daily Trigger** node
2. Change `triggerAtHour` value (0-23, where 0=midnight, 8=8AM)

---

## 🚨 Alert Logic Explained

The workflow automatically generates alerts based on weather conditions:

### Alert Types

| Condition | Rule | Alert Level |
|-----------|------|-------------|
| **Precipitation** | Description contains: rain, drizzle, shower | ⚠️ Warning |
| **Heavy Precipitation** | Description contains: heavy, thunderstorm | 🔴 Critical |
| **Heat Wave** | Temperature > 30°C (86°F) | ⚠️ Warning |
| **Extreme Heat** | Temperature > 35°C (95°F) | 🔴 Critical |
| **Frost** | Temperature < 0°C (32°F) | ⚠️ Warning |
| **Severe Frost** | Temperature < -5°C (23°F) | 🔴 Critical |

### Alert Code Logic

```javascript
// Precipitation check
if (description.includes('rain') || description.includes('drizzle')) {
    alerts.push('Precipitation detected');
    alertLevel = 'warning';
}

// Heat check
if (temperature > 30) {
    alerts.push('High temperature alert');
    alertLevel = temperature > 35 ? 'critical' : 'warning';
}

// Frost check  
if (temperature < 0) {
    alerts.push('Frost alert');
    alertLevel = temperature < -5 ? 'critical' : 'warning';
}
```

---

## 🗄️ Database Schema

### weather_logs Table

| Column | Type | Description |
|--------|------|-------------|
| `id` | UUID | Primary key (auto-generated) |
| `run_at` | TIMESTAMP | When data was collected |
| `city` | TEXT | City name |
| `temperature` | FLOAT | Temperature in Celsius |
| `temperature_unit` | TEXT | Always "C" |
| `condition` | TEXT | Weather description |
| `humidity` | INTEGER | Humidity percentage |
| `wind_speed` | FLOAT | Wind speed in m/s |
| `alert_type` | TEXT | Alert type or "none" |
| `raw_response` | JSONB | Full processed data |
| `created_at` | TIMESTAMP | Record creation time |

### Example Queries

```sql
-- Get latest weather for all cities
SELECT city, temperature, condition, alert_type, run_at
FROM weather_logs
ORDER BY run_at DESC
LIMIT 10;

-- Get alerts from past week
SELECT city, alert_type, temperature, run_at
FROM weather_logs
WHERE alert_type != 'none'
  AND run_at > NOW() - INTERVAL '7 days'
ORDER BY run_at DESC;

-- Average temperature by city
SELECT city, 
       ROUND(AVG(temperature)::numeric, 1) as avg_temp,
       COUNT(*) as readings
FROM weather_logs
GROUP BY city
ORDER BY avg_temp DESC;
```

---

## 🔧 Troubleshooting

### Problem: OpenWeatherMap returns 401 Unauthorized

**Cause**: Invalid API key or key not activated yet

**Solutions**:
1. Wait 10-15 minutes for new key to activate
2. Verify key is correct in Workflow Configuration node
3. Test key in browser: `https://api.openweathermap.org/data/2.5/weather?q=London&appid=YOUR_KEY`

---

### Problem: Supabase insert fails

**Cause**: Table doesn't exist, wrong credentials, or RLS blocking

**Solutions**:
1. Run the SQL to create table again
2. Verify Project URL and API Key match your project
3. Check that RLS policies allow inserts:
```sql
-- Run this in SQL Editor
SELECT * FROM pg_policies WHERE tablename = 'weather_logs';
```

---

### Problem: Email not sending

**Cause**: SMTP credential issues

**Solutions**:
1. Verify 2FA is enabled on Gmail
2. Create new App Password (old ones may be revoked)
3. Use port 465 with SSL enabled
4. Check spam folder
5. Test credential by clicking "Test" in n8n credential editor

---

### Problem: Workflow not running automatically

**Cause**: Workflow not activated

**Solutions**:
1. Toggle **Active** switch to ON (top right)
2. Check n8n execution history for errors
3. Verify n8n instance is running (for self-hosted)

---

## 📁 Project Files

```
n8n-weather-workflow/
│
├── Daily_Weather_Data_Collection_and_Email_Alert_System.json   # Main workflow
├── README.md                                                    # This documentation
├── QUICKSTART.md                                               # 10-minute setup guide
├── LICENSE                                                     # MIT License
│
├── docs/
│   └── supabase-schema.sql                                    # Database setup SQL
│
└── screenshots/
    └── workflow-overview.png                                  # Workflow screenshot
```

---

## 👤 Author

**Ganesh Mamidipalli**

- 📧 Email: ganeshhemanth@gmail.com
- 🌐 Portfolio: [ganeshmamidipalli.com](https://ganeshmamidipalli.com)
- 💼 Role: Head of Analytics, NIAR | AI Engineer

---

## 📄 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file.

---

## 🙏 Acknowledgments

- [n8n](https://n8n.io/) - Workflow automation platform
- [OpenWeatherMap](https://openweathermap.org/) - Weather data API
- [Supabase](https://supabase.com/) - PostgreSQL database platform
- [Gmail](https://mail.google.com/) - Email delivery via SMTP

---

*Built with ❤️ for ServiceAgent Take Home Assessment*
