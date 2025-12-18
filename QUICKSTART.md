# ⚡ Quick Start Guide

Get the weather monitoring workflow running in **10 minutes**!

---

## 🎯 What You Need

| Service | What to Get | Time |
|---------|-------------|------|
| OpenWeatherMap | API Key | 2 min |
| Supabase | Project URL + API Key | 3 min |
| Gmail | App Password | 3 min |
| n8n | Import workflow | 2 min |

---

## Step 1: OpenWeatherMap API (2 minutes)

### Get Your API Key

1. Go to [openweathermap.org](https://openweathermap.org/)
2. Click **Sign Up** → Create account
3. Go to **API Keys**: [home.openweathermap.org/api_keys](https://home.openweathermap.org/api_keys)
4. Copy your API key

### Your Credentials
```
API Key: 7eda40c9ea3d3e8131a4e6bde2d4ce72
```

### Test It
Open in browser:
```
https://api.openweathermap.org/data/2.5/weather?q=London&appid=7eda40c9ea3d3e8131a4e6bde2d4ce72&units=metric
```

---

## Step 2: Supabase Database (3 minutes)

### Create Project

1. Go to [supabase.com](https://supabase.com/) → Start your project
2. Create new project (any name)
3. Wait ~2 minutes for setup

### Get Credentials

Go to **Settings** → **API**:

```
Project URL: https://kumdlouynhdgvyjhqwrj.supabase.co

API Key: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Imt1bWRsb3V5bmhkZ3Z5amhxd3JqIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjYwNzUzNjMsImV4cCI6MjA4MTY1MTM2M30.m3-RmnGk4_1QXBAf6VUBeAa4ds2saw1QQGtdV3NzPDA
```

### Create Table

1. Go to **SQL Editor** → **New Query**
2. Paste and Run:

```sql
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

ALTER TABLE weather_logs ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Allow inserts" ON weather_logs FOR INSERT TO anon WITH CHECK (true);
CREATE POLICY "Allow selects" ON weather_logs FOR SELECT TO anon USING (true);
```

---

## Step 3: Gmail SMTP (3 minutes)

### Enable 2-Factor Authentication

1. Go to [myaccount.google.com/security](https://myaccount.google.com/security)
2. Enable **2-Step Verification** (if not already)

### Create App Password

1. Go to [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)
2. App name: `n8n Weather`
3. Click **Create**
4. **Copy the 16-character password** (save it!)

### Gmail SMTP Settings
```
Host: smtp.gmail.com
Port: 465
User: your-email@gmail.com
Password: [16-character App Password]
SSL: true
```

---

## Step 4: Import Workflow (2 minutes)

### Import JSON

1. Open n8n
2. Click **⋮** (menu) → **Import from File**
3. Select `Daily_Weather_Data_Collection_and_Email_Alert_System.json`

### Configure Nodes

**Workflow Configuration node:**
- Verify `openWeatherApiKey`
- Update `emailRecipient` to your email

**Send Daily Weather Email node:**
- Click node → Select/create SMTP credential
- Enter Gmail settings from Step 3

### Test & Activate

1. Click **Execute Workflow** ▶️
2. All nodes should turn green ✅
3. Check your email inbox
4. Toggle **Active** switch ON

---

## 🎉 Done!

Your workflow will now run **daily at 8:00 AM** and:
- Fetch weather for 5 cities
- Store data in Supabase
- Email you a beautiful report

---

## 📞 Quick Troubleshooting

| Problem | Solution |
|---------|----------|
| API returns 401 | Wait 15 min for key to activate |
| Supabase fails | Re-run the SQL to create table |
| Email not sending | Create new App Password |
| Workflow not running | Toggle Active switch ON |

---

## 📋 All Credentials Summary

```
=== OpenWeatherMap ===
API Key: 7eda40c9ea3d3e8131a4e6bde2d4ce72

=== Supabase ===
Project URL: https://kumdlouynhdgvyjhqwrj.supabase.co
API Key: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Imt1bWRsb3V5bmhkZ3Z5amhxd3JqIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjYwNzUzNjMsImV4cCI6MjA4MTY1MTM2M30.m3-RmnGk4_1QXBAf6VUBeAa4ds2saw1QQGtdV3NzPDA

=== Gmail SMTP ===
Host: smtp.gmail.com
Port: 465
User: [Your Gmail]
Password: [Your App Password]
```
