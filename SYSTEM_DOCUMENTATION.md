# KSL Interpreter — Full System Documentation
### A Beginner-Friendly Guide to How Everything Works

---

## Table of Contents
1. [What Is This System?](#1-what-is-this-system)
2. [Big Picture — How the Parts Connect](#2-big-picture--how-the-parts-connect)
3. [Technology Stack](#3-technology-stack)
4. [Folder & File Structure](#4-folder--file-structure)
5. [Database Structure (MongoDB)](#5-database-structure-mongodb)
6. [Entity Relationship Diagram (ERD)](#6-entity-relationship-diagram-erd)
7. [Backend API — All Endpoints Explained](#7-backend-api--all-endpoints-explained)
8. [Frontend Pages — Every Page Explained](#8-frontend-pages--every-page-explained)
9. [Frontend Components Explained](#9-frontend-components-explained)
10. [Authentication Flow](#10-authentication-flow)
11. [Sign Detection (AI/ML) — How It Works](#11-sign-detection-aiml--how-it-works)
12. [Admin Features Explained](#12-admin-features-explained)
13. [Profile Completion Flow](#13-profile-completion-flow)
14. [Data Flow Diagrams](#14-data-flow-diagrams)
15. [Environment Variables](#15-environment-variables)
16. [How to Run the System](#16-how-to-run-the-system)

---

## 1. What Is This System?

**KSL Interpreter** is a web application that lets users communicate using **Kinyarwanda Sign Language (KSL)** through their webcam.

### What users can do:
- Sign letters and words in front of their camera
- The system detects the hand shapes and translates them into text in real time
- Users can also type text and have it shown as sign language gestures
- Admins can manage users, gestures, logs, and system settings

### Simple analogy:
Think of it like **Google Translate**, but instead of typing words, you use your hands in front of a camera, and it types the words for you.

---

## 2. Big Picture — How the Parts Connect

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER'S BROWSER                          │
│                                                                 │
│   React Frontend (KSLfinaly/)                                  │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐ │
│   │  Public Pages│  │  User Pages  │  │    Admin Pages       │ │
│   │  (Home, Auth)│  │  (Translate, │  │  (Dashboard, Users,  │ │
│   │              │  │   Profile)   │  │   Gestures, Logs)    │ │
│   └──────────────┘  └──────────────┘  └──────────────────────┘ │
│            │                │                   │               │
│            └────────────────┴───────────────────┘               │
│                             │ HTTP Requests (fetch)             │
└─────────────────────────────┼───────────────────────────────────┘
                              │
                    ┌─────────▼──────────┐
                    │  Python Backend     │
                    │  (api_server.py)    │
                    │                    │
                    │  Flask Web Server  │
                    │  + AI/ML Engine    │
                    └─────────┬──────────┘
                              │
              ┌───────────────┼────────────────┐
              │               │                │
    ┌─────────▼──────┐  ┌─────▼────────┐  ┌───▼─────────────────┐
    │   MongoDB       │  │  MediaPipe   │  │  TFLite / sklearn   │
    │   (Database)    │  │  Hand Track  │  │  Sign Classifier    │
    │                 │  │  (Camera)    │  │  (AI Model)         │
    └─────────────────┘  └─────────────┘  └─────────────────────┘
```

**Step-by-step flow:**
1. User opens browser → React app loads
2. User logs in → Frontend sends credentials to Python backend
3. Backend checks MongoDB, returns a token
4. User opens camera → Webcam frames sent to backend every ~50ms
5. Backend runs MediaPipe to find hand landmarks
6. AI model classifies the hand shape as a letter
7. Backend returns the letter → Frontend shows it as text
8. Admin manages everything from the admin panel, which also calls the backend API

---

## 3. Technology Stack

### Frontend
| Technology | What It Does |
|---|---|
| **React 18** | The JavaScript library that builds the web pages |
| **TypeScript** | JavaScript but with strict types to catch errors early |
| **Vite** | The tool that bundles and runs the frontend code fast |
| **Tailwind CSS** | A CSS framework — style using class names like `text-white`, `bg-blue-500` |
| **React Router** | Handles navigation between pages (`/`, `/translate`, `/admin`) |
| **Radix UI / shadcn** | Pre-built accessible UI components (buttons, dialogs, selects) |
| **Recharts** | Charts for the admin dashboard (bar chart) |
| **Lucide React** | Icon library |
| **TanStack Query** | For managing data fetching and caching |
| **next-themes** | Handles dark/light mode |
| **Sonner** | Toast notification system |
| **@mediapipe/tasks-vision** | Browser-side hand detection (also runs in frontend) |
| **@tensorflow/tfjs** | TensorFlow running inside the browser (optional) |

### Backend
| Technology | What It Does |
|---|---|
| **Python 3.11/3.12** | The programming language for the backend |
| **Flask** | A lightweight web framework that handles HTTP requests |
| **Flask-CORS** | Lets the frontend (on a different port) talk to the backend |
| **PyMongo** | Connects Python to MongoDB |
| **MongoDB** | The database — stores users, gestures, logs |
| **MediaPipe 0.10.21** | Detects and tracks hand landmark points from camera frames |
| **TensorFlow 2.17** | Runs the TFLite sign classification model |
| **OpenCV** | Handles image processing (resize, flip camera frames) |
| **scikit-learn** | Fallback ML model using Logistic Regression |
| **Werkzeug** | Password hashing for secure authentication |

---

## 4. Folder & File Structure

```
sign-language-interpreter/
│
├── api_server.py              ← THE ENTIRE BACKEND (Flask + AI + Database)
├── requirements.txt           ← Python packages to install
├── hand_signals.csv           ← Training data for the sklearn fallback model
├── sign_language.csv          ← Additional sign data
├── keypoint_asl_engine.py     ← TFLite-based sign classifier engine
├── hand_detector2.py          ← MediaPipe hand detector wrapper
├── letter_interpreter.py      ← Letter-level sign interpreter
├── word_interpreter.py        ← Word-level sign interpreter
├── runtime_bootstrap.py       ← Windows DLL path setup (for MediaPipe)
├── .env                       ← Secret environment variables (DATABASE_URL etc.)
├── vercel.json                ← Vercel deployment config for backend
│
└── KSLfinaly/                 ← THE ENTIRE FRONTEND
    ├── index.html             ← Single HTML file that loads the React app
    ├── vite.config.ts         ← Vite build configuration
    ├── tailwind.config.ts     ← Tailwind CSS configuration
    ├── package.json           ← Frontend dependencies list
    ├── .env.local             ← Frontend environment variables (VITE_API_URL)
    │
    └── src/
        ├── main.tsx           ← Entry point: mounts <App /> into the HTML
        ├── App.tsx            ← Root: sets up routes, theme, global components
        ├── App.css            ← Global CSS styles
        ├── index.css          ← Base Tailwind styles
        │
        ├── InterpreterPage.tsx       ← Main sign language translation page
        ├── HandSkeletonOverlay.tsx   ← Draws hand skeleton on camera feed
        ├── SignSequencePresenter.tsx ← Shows animated sign sequence
        │
        ├── lib/
        │   └── api.ts         ← All API call functions (getUsers, getLogs, etc.)
        │
        ├── context/
        │   └── LanguageContext.tsx  ← Global language state (KSL/English)
        │
        ├── utils/
        │   └── (utility helpers)
        │
        ├── components/
        │   ├── Header.tsx                ← Top navigation bar
        │   ├── Footer.tsx                ← Bottom footer
        │   ├── ProfileCompletionBanner.tsx ← Amber alert banner for profile completion
        │   ├── DemoSection.tsx           ← Interactive demo on homepage
        │   ├── HeroSection.tsx           ← Hero banner on homepage
        │   ├── FeaturesSection.tsx       ← Features list on homepage
        │   ├── AboutSection.tsx          ← About section on homepage
        │   ├── HowItWorksSection.tsx     ← Step-by-step explainer
        │   ├── ThemeToggle.tsx           ← Dark/Light mode button
        │   ├── TranslationSuggestionBar.tsx ← Typing suggestion bar
        │   ├── RecentTextSuggestions.tsx ← Shows recent typed words
        │   ├── SignAnimation.tsx         ← Animated sign display
        │   ├── PlainTextEditor.tsx       ← Text input area
        │   │
        │   ├── admin/
        │   │   ├── AdminGuard.tsx        ← Route guard (passthrough currently)
        │   │   └── AdminLayout.tsx       ← Admin sidebar + layout wrapper
        │   │
        │   ├── auth/
        │   │   └── ProfileGuard.tsx      ← Redirects unfinished profiles to /complete-profile
        │   │
        │   ├── layout/
        │   │   └── AuthPageLayout.tsx    ← Layout template for auth/profile pages
        │   │
        │   └── ui/                       ← 35 shadcn/radix UI components
        │       (button, dialog, badge, table, select, sidebar, etc.)
        │
        └── pages/
            ├── Index.tsx           ← Homepage (/)
            ├── Auth.tsx            ← Login/Signup page (/auth)
            ├── CompleteProfile.tsx ← Profile completion form (/complete-profile)
            ├── Profile.tsx         ← User profile view/edit (/profile)
            ├── Settings.tsx        ← User settings (/settings)
            ├── GestureLibrary.tsx  ← Browse sign gestures (/gesture-library)
            ├── CommunityForum.tsx  ← Community page (/community-forum)
            ├── UserGuide.tsx       ← How-to guide (/user-guide)
            ├── ApiDocumentation.tsx← API docs (/api-docs)
            ├── About.tsx           ← About page (/about)
            ├── Features.tsx        ← Features page (/features)
            ├── HowItWorks.tsx      ← How it works page (/how-it-works)
            ├── PrivacyPolicy.tsx   ← Privacy page (/privacy-policy)
            ├── TermsOfService.tsx  ← Terms page (/terms-of-service)
            ├── NotFound.tsx        ← 404 page
            │
            └── admin/
                ├── AdminDashboard.tsx    ← Admin home (/admin)
                ├── UserManagement.tsx    ← Manage users (/admin/users)
                ├── ManageGestures.tsx    ← Manage gestures (/admin/gestures)
                ├── InterpretationLogs.tsx← View activity logs (/admin/logs)
                ├── Reports.tsx           ← Charts and stats (/admin/reports)
                └── AdminSettings.tsx     ← System settings (/admin/settings)
```

---

## 5. Database Structure (MongoDB)

MongoDB is a **NoSQL database** — instead of tables and rows (like Excel), it stores data as **documents** (like JSON objects). All documents are stored in **collections** (like folders).

### Collections (like database tables):

---

### Collection: `users`
Stores every registered user account.

```json
{
  "_id": "ObjectId (auto-generated unique ID)",
  "firstName": "mia",
  "lastName": "rukundo",
  "name": "mia rukundo",
  "email": "miarukundo@gmail.com",
  "passwordHash": "hashed_password_string",
  "role": "viewer",
  "status": "Active",
  "authToken": "random_secure_token_string",
  "profileCompleted": true,
  "profileCompletionRequested": false,
  "userType": "Deaf User",
  "purpose": "Communication",
  "communicationMode": "Text",
  "institution": "University of Kigali",
  "address": "Kigali, Rwanda",
  "additionalInfo": "Any extra notes the user wrote",
  "createdAt": "2026-05-26T17:00:00Z",
  "updatedAt": "2026-05-26T18:00:00Z"
}
```

| Field | Type | Meaning |
|---|---|---|
| `_id` | ObjectId | Auto-created unique ID for each user |
| `firstName` / `lastName` | String | User's name from signup |
| `name` | String | Combined full name |
| `email` | String | Unique login email |
| `passwordHash` | String | Password stored securely (never plain text) |
| `role` | String | `"admin"`, `"moderator"`, or `"viewer"` |
| `status` | String | `"Active"`, `"Invited"`, or `"Disabled"` |
| `authToken` | String | A secret token stored client-side to identify the user |
| `profileCompleted` | Boolean | Has the user filled in profile info? |
| `profileCompletionRequested` | Boolean | Has admin asked this user to complete profile? |
| `userType` | String | `"Deaf User"` or `"Hearing User"` |
| `purpose` | String | Why they use the app (e.g., `"Communication"`) |
| `communicationMode` | String | Preferred mode (e.g., `"Text"`) |
| `institution` | String | Their school or organization |
| `address` | String | Their location |
| `additionalInfo` | String | Free-form extra notes |
| `createdAt` | DateTime | When they signed up |
| `updatedAt` | DateTime | When their profile was last modified |

---

### Collection: `gestures`
Stores the sign language gestures managed by admins.

```json
{
  "_id": "ObjectId",
  "name": "Hello",
  "category": "Greetings",
  "difficulty": "Beginner",
  "status": "Active",
  "updatedAt": "2026-05-26T12:00:00Z"
}
```

| Field | Type | Meaning |
|---|---|---|
| `_id` | ObjectId | Unique ID |
| `name` | String | Name of the gesture/sign |
| `category` | String | Category (Greetings, Numbers, etc.) |
| `difficulty` | String | `"Beginner"`, `"Intermediate"`, or `"Advanced"` |
| `status` | String | `"Active"`, `"Draft"`, or `"Archived"` |
| `updatedAt` | DateTime | Last modification time |

---

### Collection: `interpretation_logs`
Records every sign detection event or user activity.

```json
{
  "_id": "ObjectId",
  "user": "mia rukundo",
  "type": "Live Interpretation",
  "status": "Completed",
  "duration": "2m 34s",
  "createdAt": "2026-05-26T16:45:00Z"
}
```

| Field | Type | Meaning |
|---|---|---|
| `_id` | ObjectId | Unique ID |
| `user` | String | Name of the user who did the action |
| `type` | String | What happened (`"Login"`, `"Signup"`, `"Profile Complete"`, etc.) |
| `status` | String | `"Completed"` or `"Failed"` |
| `duration` | String | How long it took |
| `createdAt` | DateTime | When it happened |

---

### Collection: `text_usage_stats`
Tracks which words/phrases users type frequently (for autocomplete suggestions).

```json
{
  "_id": "ObjectId",
  "scope": "user:abc123",
  "token": "hello",
  "count": 15,
  "lastUsed": "2026-05-26T10:00:00Z"
}
```

| Field | Type | Meaning |
|---|---|---|
| `scope` | String | Who typed it (`user:ID`, `device:ID`, or `anonymous`) |
| `token` | String | The word that was typed |
| `count` | Number | How many times this word was typed |
| `lastUsed` | DateTime | Most recent use |

---

## 6. Entity Relationship Diagram (ERD)

This shows how the collections relate to each other:

```
┌─────────────────────────────────────────────────────────────────┐
│                         USERS                                   │
│  _id (PK)                                                       │
│  firstName, lastName, name                                      │
│  email (UNIQUE)                                                 │
│  passwordHash                                                   │
│  role: viewer | moderator | admin                               │
│  status: Active | Invited | Disabled                            │
│  authToken                                                      │
│  profileCompleted: boolean                                      │
│  profileCompletionRequested: boolean                            │
│  userType, purpose, communicationMode                           │
│  institution, address, additionalInfo                           │
│  createdAt, updatedAt                                           │
└──────────────────┬──────────────────────────────────────────────┘
                   │
         "user" field references user name
         (not a hard foreign key in MongoDB,
          just the name string stored in the log)
                   │
     ┌─────────────▼───────────────────────────────────────┐
     │           INTERPRETATION_LOGS                        │
     │  _id (PK)                                            │
     │  user: string (user's name)                          │
     │  type: Signup | Login | Live Interpretation | etc.   │
     │  status: Completed | Failed                          │
     │  duration: string                                    │
     │  createdAt                                           │
     └──────────────────────────────────────────────────────┘

     ┌─────────────────────────────────────────────────────┐
     │                  GESTURES                            │
     │  _id (PK)                                            │
     │  name: string                                        │
     │  category: string                                    │
     │  difficulty: Beginner | Intermediate | Advanced      │
     │  status: Active | Draft | Archived                   │
     │  updatedAt                                           │
     └──────────────────────────────────────────────────────┘
     (Gestures are standalone — not linked to a specific user)

     ┌─────────────────────────────────────────────────────┐
     │               TEXT_USAGE_STATS                       │
     │  _id (PK)                                            │
     │  scope: user:ID | device:ID | anonymous              │
     │  token: string (the word)                            │
     │  count: number                                       │
     │  lastUsed: datetime                                  │
     └──────────────────────────────────────────────────────┘
     (One document per user+word combination)
```

**Key relationships:**
- One **user** can generate many **logs** (every login, signup, interpretation creates a log)
- One **user** can have many **text_usage_stats** entries (one per unique word they type)
- **Gestures** are independent — managed by admins only
- There are no foreign key constraints (MongoDB is schema-flexible)

---

## 7. Backend API — All Endpoints Explained

The backend is a Flask server running at `http://localhost:5000` (local) or a hosted URL. All endpoints start with `/api/`.

### Health & Status

| Method | URL | What It Does |
|---|---|---|
| `GET` | `/api/health` | Returns `ok: true` if the server is running. Returns error if AI model failed |
| `GET` | `/api/status` | Returns the current state of a user's detection session (running/idle) |
| `GET` | `/api/logs` | Returns activity logs from the database |
| `GET` | `/api/pipeline-logs` | Returns raw server debug logs (in-memory) |

---

### Authentication

| Method | URL | Body | What It Does |
|---|---|---|---|
| `POST` | `/api/auth/signup` | `{firstName, lastName, email, password}` | Creates a new user account, returns token + user |
| `POST` | `/api/auth/login` | `{email, password}` | Verifies credentials, returns token + user |

**How login works:**
1. User types email + password
2. Frontend sends them to `/api/auth/login`
3. Backend finds user in MongoDB by email
4. Backend uses `check_password_hash()` to verify the password safely
5. Backend generates a new random `authToken` and saves it in the user's record
6. Returns `{token, user}` to frontend
7. Frontend saves token in `localStorage` as `ksl_token` and user as `ksl_user`

---

### User Management (Admin)

| Method | URL | What It Does |
|---|---|---|
| `GET` | `/api/users` | Returns list of all users |
| `GET` | `/api/users/:id` | Returns one user by their ID |
| `POST` | `/api/users/invite` | Creates an invited user with no password |
| `PUT` | `/api/users/:id` | Updates a user's role, status, or profileCompletionRequested |
| `DELETE` | `/api/users/:id` | Permanently deletes a user |

---

### Profile

| Method | URL | What It Does |
|---|---|---|
| `POST` | `/api/profile/complete` | User submits their profile data (userType, purpose, etc.) |

**How this works:**
1. User fills out the profile form
2. Frontend sends a POST with `Bearer <token>` in Authorization header
3. Backend calls `_extract_bearer_user()` to find user by their token
4. Updates the user document in MongoDB with the form data + sets `profileCompleted: true`

---

### Gestures

| Method | URL | What It Does |
|---|---|---|
| `GET` | `/api/gestures` | Returns all gestures |
| `POST` | `/api/gestures` | Creates a new gesture |

---

### Reports

| Method | URL | What It Does |
|---|---|---|
| `GET` | `/api/reports/stats?range=30d` | Returns statistics (total interpretations, active users, accuracy) |
| `GET` | `/api/reports/recent-users` | Returns 10 most recently joined users |

---

### Sign Detection (Camera)

| Method | URL | What It Does |
|---|---|---|
| `POST` | `/api/start` | Starts a detection session, returns a `session_id` |
| `POST` | `/api/stop` | Stops the current session |
| `POST` | `/api/frame` | Sends a webcam frame (base64 image), returns detected letter |
| `GET` | `/api/prediction` | Gets the current detected text (no frame needed) |
| `POST` | `/api/clear` | Clears the accumulated detected text |
| `POST` | `/api/backspace` | Removes last letter from detected text |
| `POST` | `/api/commit-word` | Finalizes the current word |

---

### Text Suggestions

| Method | URL | What It Does |
|---|---|---|
| `GET` | `/api/text-suggestions?prefix=he` | Returns words starting with "he" that user has typed before |
| `POST` | `/api/record-text-usage` | Records a typed word to improve future suggestions |

---

### Translation

| Method | URL | What It Does |
|---|---|---|
| `POST` | `/api/translate` | Translates text using a free online translation API |

---

## 8. Frontend Pages — Every Page Explained

### Public Pages (anyone can access)

#### `/` — Homepage (`Index.tsx` → `pages/Index.tsx`)
- Shows the landing page: HeroSection, FeaturesSection, DemoSection, HowItWorksSection, AboutSection
- Protected by `ProfileGuard` — if user is logged in but profile not complete, redirects to `/complete-profile`

#### `/auth` — Login & Signup (`Auth.tsx`)
- Shows either a login or signup form
- On successful login: saves `ksl_token` and `ksl_user` to `localStorage`, redirects to home

#### `/privacy-policy` and `/terms-of-service`
- Static text pages, accessible without login

---

### User Pages (requires login + completed profile)

#### `/translate` — Main Interpreter Page (`InterpreterPage.tsx`)
The most complex page. It:
- Opens the user's webcam
- Sends camera frames to `/api/frame` every ~50ms
- Displays the detected letter, builds up words
- Also allows typing text manually
- Shows sign animations for typed words
- Handles text suggestions and autocomplete

#### `/profile` — User Profile (`Profile.tsx`)
- Shows logged-in user's info
- Allows editing name, profile picture, etc.

#### `/settings` — Settings (`Settings.tsx`)
- User preferences (theme, language, etc.)

#### `/gesture-library` — Gesture Library (`GestureLibrary.tsx`)
- Browsable list of all sign language gestures in the database

#### `/complete-profile` — Profile Completion (`CompleteProfile.tsx`)
- A form users must fill out before using the app
- Fields: User Type, Purpose, Communication Mode, Institution, Address, Additional Info
- On submit: sends data to `/api/profile/complete` with auth token
- On success: updates localStorage and redirects to homepage

---

### Admin Pages (requires admin role)

Wrapped in `AdminLayout` which provides a sidebar navigation.

#### `/admin` — Dashboard (`AdminDashboard.tsx`)
- Shows summary stats: total interpretations, active users, new this week/month
- Bar chart of user statistics
- Real-time calendar (highlights today's date)
- Table of registered users
- Recent activity log

#### `/admin/users` — User Management (`UserManagement.tsx`)
- Lists all users with search and role filter
- Click a user → shows full profile modal including profile completion data
- Admin can: invite new users, edit roles/status, delete users, request profile completion

#### `/admin/gestures` — Manage Gestures (`ManageGestures.tsx`)
- Create, edit, and manage sign language gestures
- Filter by category, difficulty, status

#### `/admin/logs` — Interpretation Logs (`InterpretationLogs.tsx`)
- Shows all system activity (signups, logins, detections)
- Can filter, search, export

#### `/admin/reports` — Reports (`Reports.tsx`)
- Visual charts showing interpretation trends over time
- Accuracy data, user growth

#### `/admin/settings` — Admin Settings (`AdminSettings.tsx`)
- System-wide configuration options

---

## 9. Frontend Components Explained

### `App.tsx` — The Root
This is the main component that wraps everything. It sets up:
- `ThemeProvider` — dark/light mode
- `LanguageProvider` — global language context
- `QueryClientProvider` — data fetching infrastructure
- `BrowserRouter` — URL-based navigation
- `ProfileCompletionBanner` — shown globally for all pages
- All `<Route>` definitions (which URL shows which page)

### `Header.tsx`
The top navigation bar. Reads `ksl_user` from `localStorage` to show the user's name and profile picture. Has navigation links and a login/logout button.

### `ProfileGuard.tsx`
A wrapper component that checks if a logged-in user has completed their profile. If not, redirects them to `/complete-profile`. Admin users skip this check.

```
User visits page
     ↓
Is there a ksl_user in localStorage?
     ↓ YES
Is the user an admin?
     ↓ NO
Is profileCompleted === false?
     ↓ YES
Redirect to /complete-profile
```

### `ProfileCompletionBanner.tsx`
A yellow/amber banner that appears at the top of all pages when:
1. Admin has set `profileCompletionRequested: true` for this user
2. User has not yet completed their profile
3. User has not dismissed it

The banner fetches fresh user data from the server on load to check the latest status.

### `AdminLayout.tsx`
The sidebar layout wrapper for all admin pages. Shows:
- KSL logo/brand
- Navigation links: Dashboard, Users, Gestures, Logs, Reports, Settings
- Main content area where child routes render

### `AdminGuard.tsx`
Currently a passthrough (no restriction). Intended for admin-only route protection.

### `lib/api.ts`
Centralizes all fetch calls to the backend. Every API function:
1. Builds the correct URL using `VITE_API_URL` env variable
2. Attaches the `Authorization: Bearer <token>` header for protected calls
3. Returns parsed JSON or throws an error

---

## 10. Authentication Flow

### Signup
```
User fills signup form
        ↓
Frontend POST /api/auth/signup
        ↓
Backend validates fields
        ↓
Backend checks: email already exists? → error
        ↓
Backend hashes password with Werkzeug
        ↓
Backend creates user doc in MongoDB
        ↓
Backend generates random authToken
        ↓
Returns {token, user} to frontend
        ↓
Frontend saves:
  localStorage["ksl_token"] = token
  localStorage["ksl_user"]  = user JSON
        ↓
ProfileGuard checks: profileCompleted?
        ↓ NO
Redirect to /complete-profile
```

### Login
```
User fills login form
        ↓
Frontend POST /api/auth/login
        ↓
Backend finds user by email in MongoDB
        ↓
Backend verifies password hash
        ↓
Backend generates NEW authToken, saves to MongoDB
        ↓
Returns {token, user} to frontend
        ↓
Frontend saves to localStorage
        ↓
Navigate to homepage
```

### Protected API calls
```
Frontend needs to call /api/users (admin endpoint)
        ↓
Reads ksl_token from localStorage
        ↓
Adds header: Authorization: Bearer <token>
        ↓
Backend receives request
        ↓
_extract_bearer_user() looks up token in MongoDB users collection
        ↓
Returns the matching user document
        ↓
Proceeds with the request
```

---

## 11. Sign Detection (AI/ML) — How It Works

### The Two Models

The system has two AI models, tried in this order:

**Model 1: TFLite Keypoint Classifier (preferred)**
- Uses MediaPipe to detect 21 hand landmark points
- Each landmark = (x, y, z) position of a joint in the hand
- These 21 points are fed into a TFLite neural network
- The network outputs which letter it thinks the hand is showing
- File: `keypoint_asl_engine.py`, `supportbackend/`

**Model 2: sklearn Logistic Regression (fallback)**
- Older approach using raw pixel-coordinate landmarks from `hand_signals.csv`
- Uses scikit-learn's LogisticRegression with StandardScaler
- Only activated if TFLite model fails to load or `ENABLE_SKLEARN_FALLBACK=1`

### How a Frame Is Processed

```
Webcam captures frame (image)
        ↓
Frontend converts to base64 string
        ↓
POST /api/frame with base64 image
        ↓
Backend decodes base64 → pixel array
        ↓
_mirror_and_resize_bgr() → flip + resize to 640×480
        ↓
MediaPipe detects hand landmarks (21 points)
        ↓
No hand found?
  → _handle_detection_miss() → clear current letter
        ↓
Hand found → keypoint_engine.predict_frame()
        ↓
AI model returns (letter, confidence_score)
        ↓
Confidence too low (< 0.35)?
  → ignore this frame
        ↓
Letter added to stability window (last 5 frames)
        ↓
4/5 frames agree on same letter? (stable letter)
        ↓
YES → start hold timer (3 seconds)
        ↓
User holds same sign for 3 seconds?
        ↓
YES → commit letter to detected_text string
        ↓
Frontend polls and shows updated text
```

### Anti-Flicker Logic
To prevent the same letter from firing many times:
- `LETTER_COMMIT_STREAK = 3` — 3 consecutive frames must agree
- `AUTO_COMMIT_HOLD_SECONDS = 3.0` — must hold for 3 seconds
- `SAME_LETTER_COOLDOWN_SECONDS = 3.0` — same letter can't repeat within 3 seconds
- `block_repeat_until_release` — after committing a letter, system waits until hand moves away

### Session Management
Each user gets a unique `session_id` (UUID). Sessions:
- Expire after 15 minutes of inactivity
- Are cleaned up every 60 seconds by a background thread
- Up to 100 concurrent sessions allowed

---

## 12. Admin Features Explained

### Dashboard (`/admin`)
Shows a high-level overview:
- **4 stat cards**: Total Interpretations, Active Users, New This Week, New This Month
- **Bar chart**: Visual comparison of user counts
- **Calendar**: Interactive, starts on current month/year, highlights today in blue
- **User table**: Recent registered users with role badges
- **Activity log**: Last 5 system events

### User Management (`/admin/users`)

**User list view:**
- Search by name or email
- Filter by role (Admin/Moderator/Viewer)
- Paginated (6 per page)
- Action buttons per row: View Profile, Edit, Delete

**User profile modal:**
Shows complete user data including:
- Name, email, status badge, role, join date
- Profile fields: User Type, Purpose, Communication Mode, Institution, Address
- Additional Info text area
- Profile status badge (Completed / Not Completed / Requested)
- **"Request Profile Completion"** button — admin can toggle this on/off

**Request Profile Completion flow:**
1. Admin clicks "Request Profile Completion" on a user
2. Frontend calls `PUT /api/users/:id` with `{profileCompletionRequested: true}`
3. Backend saves this to MongoDB
4. Next time that user opens the app, `ProfileCompletionBanner` fetches fresh data
5. User sees the amber banner: "An admin has requested you to complete your profile"
6. User clicks "Complete Profile" → goes to `/complete-profile`
7. After submitting → `profileCompleted: true` saved, banner disappears

---

## 13. Profile Completion Flow

This is the full journey for a new user completing their profile:

```
1. User signs up at /auth
       ↓
   MongoDB stores: profileCompleted: false

2. ProfileGuard on every protected page checks localStorage
       ↓
   profileCompleted === false → redirect to /complete-profile

3. User sees the CompleteProfile form
   Fields:
   - User Type (required): Deaf User / Hearing User
   - Primary Purpose (required): Communication / Learning / Research / Other
   - Communication Mode (optional): Text / Sign / Both
   - Institution (optional): free text
   - Address (optional): free text
   - Additional Info (optional): free text area
   - Agreement checkbox (required)
       ↓
4. User submits the form
       ↓
5. Frontend POST /api/profile/complete
   Headers: Authorization: Bearer <token>
   Body: {userType, purpose, communicationMode, institution, address, additionalInfo}
       ↓
6. Backend _extract_bearer_user() finds user by authToken
       ↓
7. Backend MongoDB update:
   $set: {
     profileCompleted: true,
     userType: "...",
     purpose: "...",
     communicationMode: "...",
     institution: "...",
     address: "...",
     additionalInfo: "...",
     updatedAt: <now>
   }
       ↓
8. Backend returns updated user object
       ↓
9. Frontend updates localStorage ksl_user
       ↓
10. Navigate to homepage — ProfileGuard passes now

11. Admin opens User Management → clicks user → profile modal shows all data
```

---

## 14. Data Flow Diagrams

### Camera → Text (Live Interpretation)

```
Webcam Video
    │
    ▼
InterpreterPage.tsx
    │ (every 50ms)
    ▼
base64 encode frame
    │
    ▼
POST /api/frame   ──────────────────────────────────────────────▶ api_server.py
                                                                      │
                                                               decode base64
                                                                      │
                                                          _mirror_and_resize_bgr()
                                                                      │
                                                          MediaPipe: find 21 hand points
                                                                      │
                                                          keypoint_engine.predict_frame()
                                                                      │
                                                          stability check (5 frames)
                                                                      │
                                                          hold timer (3 seconds)
                                                                      │
                                                          commit letter to detected_text
                                                                      │
                         ◀── {letter, confidence, text} ─────────────┘

InterpreterPage shows letter on screen
    │
    ▼
User sees text being built up letter by letter
```

### Admin Requesting Profile Completion

```
Admin clicks "Request Profile Completion" button
    │
    ▼
PUT /api/users/:id  {profileCompletionRequested: true}
    │
    ▼
MongoDB: update user → profileCompletionRequested: true
    │
    ▼
API returns updated user
    │
    ▼
Admin UI updates (badge shows "Profile Completion Requested")

                    Next time USER opens the app:
                              │
                              ▼
                    ProfileCompletionBanner useEffect runs
                              │
                              ▼
                    GET /api/users/:id (fresh fetch)
                              │
                              ▼
                    profileCompletionRequested === true?
                              │ YES
                              ▼
                    Show amber banner at top of page

                    User clicks "Complete Profile"
                              │
                              ▼
                    /complete-profile page
                              │
                              ▼
                    POST /api/profile/complete
                              │
                              ▼
                    MongoDB: profileCompleted: true, all fields saved
                              │
                              ▼
                    Banner disappears, user proceeds normally
```

---

## 15. Environment Variables

### Backend (`.env` in root)
| Variable | Example | What It Does |
|---|---|---|
| `DATABASE_URL` | `mongodb+srv://...` | MongoDB connection string |
| `AUTO_COMMIT_HOLD_SECONDS` | `3.0` | How long to hold a sign before committing |
| `LETTER_COMMIT_STREAK` | `3` | Consecutive frames needed to start commit |
| `ENABLE_SKLEARN_FALLBACK` | `0` or `1` | Enable old sklearn model if TFLite fails |
| `USE_LEGACY_SIGN_MODEL` | `0` or `1` | Force use of old model |
| `MAX_ACTIVE_SESSIONS` | `100` | Max concurrent detection sessions |
| `SESSION_TIMEOUT_SECONDS` | `900` | Session expires after 15 minutes idle |
| `KSL_E2E_MOCK` | `1` | Use fake model for testing |

### Frontend (`KSLfinaly/.env.local`)
| Variable | Example | What It Does |
|---|---|---|
| `VITE_API_URL` | `http://localhost:5000` | URL of the Python backend server |

---

## 16. How to Run the System

### Step 1: Start the Backend

```powershell
# Navigate to project root
cd C:\Users\lenovo\Desktop\sign-language-interpreter

# Activate the virtual environment
.\.venv311\Scripts\Activate.ps1

# Start the backend server
python api_server.py
```

Or use the provided script:
```powershell
.\start_backend.ps1
```

The backend will start on `http://localhost:5000`.

### Step 2: Start the Frontend

```powershell
# Navigate to the frontend folder
cd C:\Users\lenovo\Desktop\sign-language-interpreter\KSLfinaly

# Install dependencies (first time only)
npm install

# Start the development server
npm run dev
```

The frontend will start on `http://localhost:5173`.

### Step 3: Open in Browser

Go to `http://localhost:5173` in your browser.

### Required: Set the API URL

Make sure `KSLfinaly/.env.local` contains:
```
VITE_API_URL=http://localhost:5000
```

---

## Summary Table — Who Does What

| Layer | File | Responsibility |
|---|---|---|
| **Entry** | `main.tsx` | Mounts React app into HTML |
| **Routing** | `App.tsx` | Defines all URL routes |
| **Auth Guard** | `ProfileGuard.tsx` | Redirects incomplete profiles |
| **API Client** | `lib/api.ts` | All fetch calls to backend |
| **Interpreter** | `InterpreterPage.tsx` | Camera + sign detection UI |
| **Admin** | `pages/admin/` | All admin management UI |
| **Backend** | `api_server.py` | Flask server, all API endpoints, AI engine |
| **Database** | MongoDB Atlas | Stores users, gestures, logs |
| **AI Model** | `keypoint_asl_engine.py` | TFLite sign classification |
| **Hand Tracking** | MediaPipe | Finds 21 hand landmarks per frame |

---

*Document generated for KSL Interpreter v1.0 — May 2026*
