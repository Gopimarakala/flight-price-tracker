# ✈️ Flight Price Tracker

An automated[Flight_Price_Tracker copy (1).json](https://github.com/user-attachments/files/28325176/Flight_Price_Tracker.copy.1.json)
 workflow that monitors flight prices for both outbound and return trips, then sends a Gmail deal alert when prices drop below your target.

---

## Workflow Overview
Flight Price Tracker (Form)
        ↓
Generate Date Combinations
        ↓
Search Origin Airport (SerpAPI)
        ↓
Extract Origin Code
        ↓
Search Destination Airport (SerpAPI)
        ↓
Extract Destination Code
        ↓
Search Outbound Flights (SerpAPI)
        ↓
Extract Cheapest Outbound
        ↓
Search Return Flights (SerpAPI)
        ↓
Extract Cheapest Return
        ↓
Build Email HTML
        ↓
Send Deal Alert Email (Gmail)
## Features

- Tracks both outbound and return flights
- Resolves airport names to codes automatically
- Finds cheapest available price for each leg
- Sends a formatted HTML email alert via Gmail
- Powered by SerpAPI Google Flights

---

## Setup

### 1. Import the workflow

1. Open your N8N instance
2. Click **Import** → upload the `.json` workflow file
3. The full workflow will load automatically

### 2. Set up SerpAPI

1. Go to [serpapi.com](https://serpapi.com) and sign up (100 free searches/month)
2. Copy your API key
3. In N8N, open any HTTP Request node (e.g. Search Origin Airport)
4. Paste your SerpAPI key in the `api_key` query parameter

### 3. Set up Gmail

1. Go to [myaccount.google.com](https://myaccount.google.com)
2. Security → 2-Step Verification → enable it
3. App Passwords → generate one for **Mail**
4. In N8N, open the **Send Deal Alert Email** node
5. Add your Gmail credentials

---

## How to Use

1. Trigger the **Flight Price Tracker** form
2. Enter your details:
   - Origin city or airport (e.g. Nashville or BNA)
   - Destination city or airport (e.g. Miami or MIA)
   - Travel date range
   - Max price per ticket
   - Your email address
3. The workflow runs automatically and emails you when a deal is found

---

## Workflow Nodes

| Node | Description |
|---|---|
| Flight Price Tracker | Form trigger — collects user input |
| Generate Date Combinations | Creates all dates in the range |
| Search Origin Airport | Looks up origin airport code via SerpAPI |
| Extract Origin Code | Pulls the IATA code from the response |
| Search Destination Airport | Looks up destination airport code via SerpAPI |
| Extract Destination Code | Pulls the IATA code from the response |
| Search Outbound Flights | Fetches outbound flight prices via SerpAPI |
| Extract Cheapest Outbound | Finds the lowest outbound price |<img width="962" height="673" alt="workflow" src="https://github.com/user-attachments/assets/28e5fc17-bea0-42a1-b4cc-b249e65c975f" />

| Search Return Flights | Fetches return flight prices via SerpAPI |
| Extract Cheapest Return | Finds the lowest return price |
| Build Email HTML | Formats the deal into a nice HTML email |
| Send Deal Alert Email | Sends the alert via Gmail |

---

## Important Notes

- SerpAPI free plan gives **100 searches/month** — keep date ranges short (7 days max)
- Each search uses multiple API calls (origin lookup + destination lookup + outbound + return)
- Gmail App Password is different from your regular Gmail password — generate one in Google account settings

---

## Tech Stack

- [N8N](https://n8n.io) — workflow automation
- [SerpAPI](https://serpapi.com) — Google Flights data
- Gmail — email alerts
