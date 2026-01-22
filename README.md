# RemindMe - Never Miss What Matters

A modern, full-stack reminder application that delivers smart reminders via automated phone calls. Built with Next.js 14+ and FastAPI, featuring a beautiful UI with light/dark themes, live countdown timers, and timezone-aware scheduling.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Next.js](https://img.shields.io/badge/Next.js-16.1-black)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688)
![Python](https://img.shields.io/badge/Python-3.13-3776AB)

## ✨ Features

### 🎨 Beautiful User Interface
- **Modern Design:** Gradient themes with smooth animations
- **Dark Mode Support:** Styled with Tailwind dark mode classes
- **Responsive Layout:** Works perfectly on desktop, tablet, and mobile
- **Live Countdown:** Real-time countdown timers updating every second
- **Beautiful Empty States:** Contextual empty states for better UX

### 📱 Reminder Management
- **Create Reminders:** Title, message, phone number, date/time, and timezone
- **View Options:** Card view or calendar view
- **Live Countdown:** Watch time tick down with color-coded urgency
- **Edit & Delete:** Full CRUD operations on all reminders
- **Search:** Real-time search by title or message
- **Status Filters:** Filter by All, Pending, Completed, or Failed
- **Timezone Support:** Automatic detection and timezone-aware storage

### 📞 Automated Phone Calls
- **Vapi Integration:** AI-powered phone call reminders
- **Custom Messages:** Personalized greeting and reminder content
- **Natural Voice:** 11labs voice synthesis for human-like calls
- **Smart Assistant:** GPT-3.5-turbo handles conversation
- **Status Tracking:** Automatic status updates (pending → completed/failed)

### ⚙️ Technical Features
- **Background Scheduler:** Checks reminders every minute
- **Timezone Aware:** Accurate time calculations across timezones
- **Form Validation:** Client and server-side validation
- **Auto Redirect:** Navigate to dashboard after creating reminder

## 🚀 Quick Start

### Prerequisites

- **Node.js 18+** for frontend
- **Python 3.13** for backend
- **Vapi.ai account** for phone call feature (optional)

### Installation

1. **Clone the repository:**
```bash
git clone https://github.com/ExCoder999/CallMeReminder.git --recurse-submodules
cd CallMeReminder
```

2. **Setup Backend:**
```bash
cd backend
python3.13 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
# Edit .env and add your Vapi credentials
uvicorn app.main:app --reload --port 8000
```

3. **Setup Frontend (in a new terminal):**
```bash
cd frontend
npm install
npm run dev
```

4. **Open the app:**
- Frontend: [http://localhost:3000](http://localhost:3000)
- Backend API: [http://localhost:8000](http://localhost:8000)
- API Docs: [http://localhost:8000/docs](http://localhost:8000/docs)

## 📁 Project Structure

```
CallMeReminder/
├── frontend/                 # Next.js 14+ application
│   ├── src/
│   │   └── app/
│   │       ├── page.tsx                 # Landing page
│   │       ├── layout.tsx               # Root layout
│   │       ├── globals.css              # Global styles
│   │       ├── icon.tsx                 # Dynamic favicon
│   │       ├── apple-icon.tsx           # Apple touch icon
│   │       ├── favicon.ico              # Favicon file
│   │       ├── create/page.tsx          # Create reminder
│   │       ├── dashboard/page.tsx       # Dashboard (card/calendar)
│   │       └── edit/[id]/page.tsx       # Edit reminder
│   ├── public/                          # Static assets
│   ├── tailwind.config.ts               # Tailwind with dark mode
│   ├── next.config.ts                   # Next.js configuration
│   ├── tsconfig.json                    # TypeScript configuration
│   └── package.json
│
└── backend/                  # FastAPI application
    ├── app/
    │   ├── main.py                      # FastAPI app entry
    │   ├── config.py                    # Environment config
    │   ├── database.py                  # SQLAlchemy setup
    │   ├── models.py                    # Database models
    │   ├── schemas.py                   # Pydantic schemas
    │   ├── vapi_client.py               # Vapi API client
    │   ├── scheduler.py                 # Background scheduler
    │   └── routes/
    │       ├── health.py                # Health check
    │       └── reminders.py             # CRUD endpoints
    ├── requirements.txt
    └── .env.example
```

## 🛠️ Tech Stack

### Frontend
- **Framework:** Next.js 14+ (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS v4 with dark mode classes
- **State Management:** React Hooks
- **Icons:** Custom SVG icons

### Backend
- **Framework:** FastAPI
- **Language:** Python 3.13
- **Database:** SQLite + SQLAlchemy ORM
- **Validation:** Pydantic v2
- **Scheduler:** APScheduler
- **Phone Calls:** Vapi.ai API
- **Timezone:** pytz
- **Server:** Uvicorn (ASGI)

## 📸 Screenshots

### Landing Page
Beautiful gradient hero with features showcase and CTAs.

### Create Reminder
Form with validation, timezone detection, and error handling.

### Dashboard - Card View
Grid layout with status badges, live countdown, and action buttons.

### Dashboard - Calendar View
Monthly calendar with reminders displayed on their scheduled dates.

## 🔧 Configuration

### Backend Environment Variables

Create a `.env` file in the `backend/` directory:

```env
APP_NAME=RemindMe API
DEBUG=True
DATABASE_URL=sqlite:///./reminders.db

# Vapi Configuration (required for phone calls)
VAPI_API_KEY=your_vapi_api_key_here
VAPI_PHONE_NUMBER_ID=your_vapi_phone_number_id_here
```

### Vapi Setup

1. Sign up at [vapi.ai](https://vapi.ai)
2. Get your API key from the dashboard
3. Purchase/create a phone number
4. Copy the Phone Number ID
5. Add both to `.env` file

## 📚 API Documentation

Once the backend is running, access:

- **Swagger UI:** [http://localhost:8000/docs](http://localhost:8000/docs)
- **ReDoc:** [http://localhost:8000/redoc](http://localhost:8000/redoc)

### Key Endpoints

```
POST   /api/v1/reminders/        # Create reminder
GET    /api/v1/reminders/        # List all reminders
GET    /api/v1/reminders/{id}    # Get specific reminder
PUT    /api/v1/reminders/{id}    # Update reminder
DELETE /api/v1/reminders/{id}    # Delete reminder
GET    /api/v1/health            # Health check
```

## 🎯 How It Works

1. **User Creates Reminder:**
   - Fills out form with title, message, phone number, date/time
   - Timezone auto-detected from browser
   - Client and server validation
   - Stored in database with status "pending"
   - Redirected to dashboard

2. **Dashboard Display:**
   - Shows all reminders in card or calendar view
   - Live countdown updates every second
   - Color-coded by urgency (gray → indigo → orange → red)
   - Filter by status or search by text
   - Edit/delete actions available

3. **Background Scheduler:**
   - Runs every 1 minute
   - Fetches all "pending" reminders
   - Converts current UTC time to each reminder's timezone
   - Compares with reminder datetime
   - If time has passed, triggers Vapi call

4. **Phone Call:**
   - Vapi makes automated call to phone number
   - AI assistant greets and delivers reminder message
   - Status updated to "completed" or "failed"
   - Reminder stays visible in dashboard

## 🌟 Key Features Explained

### Live Countdown Timer
```typescript
// Updates every second
useEffect(() => {
  const timer = setInterval(() => {
    setCurrentTime(new Date());
  }, 1000);
  return () => clearInterval(timer);
}, []);
```

### Timezone Handling
- Frontend detects timezone via `Intl.DateTimeFormat()`
- Backend stores datetime as naive (local time)
- Scheduler converts UTC to reminder timezone for comparison
- Accurate across all timezones

### Form Validation
- Phone number regex: `+1 555 123 4567`
- Future datetime check
- Required field validation
- Real-time error display

## 🧪 Testing

### Manual Testing
1. Create a reminder 2 minutes in the future
2. Watch live countdown on dashboard
3. Wait for scheduler to trigger (check backend logs)
4. Verify status changes to "completed"

### Backend Logs
```bash
# Watch scheduler activity
tail -f backend/logs.txt  # if logging to file
# or monitor console output
```

## 🚢 Deployment

### Frontend (Vercel)
```bash
cd frontend
vercel deploy --prod
```

### Backend (Railway/Render)
```bash
# Update DATABASE_URL to PostgreSQL
# Add gunicorn to requirements.txt
gunicorn app.main:app -w 4 -k uvicorn.workers.UvicornWorker
```

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/) - React framework
- [FastAPI](https://fastapi.tiangolo.com/) - Python web framework
- [Vapi.ai](https://vapi.ai/) - AI phone call platform
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS
- [Vercel](https://vercel.com/) - Deployment platform

## 📧 Support

For issues and questions:
- Open an issue on GitHub
- Check the [frontend README](frontend/README.md) for frontend-specific details
- Check the [backend README](backend/README.md) for backend-specific details

---

**Built with ❤️ using Next.js and FastAPI**
