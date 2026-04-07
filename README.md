# Alertoid 🤖🚨

Welcome to **Alertoid**, a completely automated, powerful Discord bot crafted specifically for the **PlanetSide 2** community. 

## 🌟 Overview

In the massive, persistent continental warfare of PlanetSide 2, timing and information are everything. Faction commanders, outfit leaders, and dedicated players need to know exactly when a continent locks, when a major alert triggers, and what the current server population looks like.

**Alertoid** sits quietly in your Discord server, constantly parsing the official Daybreak Game Company API (Census API) to bring you real-time notifications about in-game events directly into your designated Discord channels. Never miss an important tactical alert or a prime-time armor battle again!

## ✨ Key Features

- **🚨 Real-Time Alert Notifications:** Get instant ping announcements as soon as a continent alert (Meltdown, Outfit Wars, etc.) starts, ends, or hits a critical timer on your specified PlanetSide 2 server.
- **📊 Server Population Tracking:** Quick commands to check the current online population, faction balance (Vanu Sovereignty, New Conglomerate, Terran Republic), and queue statuses for each continent.
- **⚙️ Highly Configurable:** Server administrators can easily customize which ping roles are mentioned, select the specific PS2 server (Miller, Cobalt, Emerald, Connery) to track, and designate the target announcement channels.
- **🛡️ Outfit Tracking (Optional):** Monitor your outfit's base captures and leaderboard progress without ever logging into the game.

## 🛠 Tech Stack

Alertoid is built to be lightweight, responsive, and reliable 24/7:

- **Environment:** Node.js 
- **Discord API:** discord.js (or equivalent library)
- **Data Source:** Daybreak Games Census API (PlanetSide 2)
- **Deployment:** Ready to be containerized via Docker or run natively on a VPS.

## 🚀 Getting Started

Want to run your own instance of Alertoid?

1. Clone the repository: `git clone https://github.com/Jiri-Slaby/Alertoid.git`
2. Install dependencies via your package manager (e.g., `npm install` or `yarn`).
3. Set up your `.env` file with your Discord Bot Token and (optional) your Daybreak API Application ID.
4. Invite the bot to your Discord server and configure its channels.
5. Run the bot: `npm start`.

---
_See you on Auraxis! Developed by Jiří Slabý._
