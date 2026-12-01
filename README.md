# VoyageIQ — Complete Working Smart Tourism Website

This package is a self-contained hackathon demo based on the supplied VoyageIQ screenshots.

## Run directly in VS Code
1. Extract the ZIP.
2. Open the `VoyageIQ` folder in VS Code.
3. Make sure Node.js 20+ is installed.
4. Open Terminal in the folder.
5. Run `npm install`.
6. Run `npm start` (or `npm run dev`).
7. Open **http://localhost:5000**.

## Demo admin login
- Email: `admin@voyageiq.com`
- Password: `admin123`

## Optional Groq itinerary recommendations
The itinerary generator can use Groq to add current famous attractions and lesser-known local spots. Keep the key on the server by setting `GROQ_API_KEY` before starting Node:

PowerShell:
```powershell
$env:GROQ_API_KEY="your-groq-api-key"
npm start
```

The default model is `llama-3.3-70b-versatile`; override it with `GROQ_MODEL` if needed. Without a key, the app continues using verified businesses and its built-in destination recommendations.

## Main end-to-end demo
**Business → Admin → Traveller → Booking → My Bookings → Itinerary**

1. Go to **For Businesses** and register a new hotel/restaurant/activity/local experience.
2. Go to **Admin Login**.
3. The new submission appears under **Pending Review**.
4. Click **Verify & Publish**.
5. The business is now returned by the verified traveller APIs and appears in Explore/Hotels/Restaurants/etc.
6. Open its listing and reserve a room/table/pass.
7. The reservation is persisted in `data/db.json` and immediately appears in **My Bookings**.
8. Cancel a booking; its inventory becomes available again.
9. Open **Complete Trip Planner**, enter the same destination and generate an itinerary. The generator only uses admin-verified businesses and prioritizes hidden gems.

## Features from the hamburger menu
- Home
- Explore Destinations
- Smart Tourism Map
- Hotels & Homestays
- Restaurants & Cafes
- Travel Agencies
- Activities & Tours
- Discover Local Business
- My Bookings & Reservations
- AI Tourism Assistant (rule-based demo, no API key)
- Complete Trip Planner

## Persistence
The demo intentionally uses a local JSON database so it can run without MongoDB, Firebase, Gemini, Groq, or API keys. Delete `data/db.json` to reset the seeded demo data.
