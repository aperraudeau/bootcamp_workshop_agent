# Product Requirements Document: Pomodoro Timer Application

## 1. Overview

### 1.1 Product Vision
A modern, customizable Pomodoro timer web application built with Vue.js that helps users improve their productivity through the Pomodoro Technique. 

The application features user authentication, customizable settings, progress tracking, and competitive rankings.

### 1.2 Inspiration
- [Pomofocus.io](https://pomofocus.io/)
- [Pomodor.app](https://pomodor.app/)
The application features user authentication

### 1.3 Tech Stack
- **Frontend**: Vue.js 3 with shadcn-vue UI components
- **Authentication**: Simple username and 6-digit PIN (stored locally)
- **Backend**: ASP.NET Core Web API (.NET 9)
- **Database**: Azure SQL Database
- **Infrastructure**: Azure Static Web Apps, Azure App Service (Web API)
- **Environment**: Single environment

## 2. Functional Requirements

### 2.1 Timer Page (Home)

#### 2.1.1 Core Timer Functionality
- Display large, prominent countdown timer
- Three timer modes:
  - **Pomodoro** (Focus): Default 25 minutes
  - **Short Break**: Default 5 minutes
  - **Long Break**: Default 15 minutes
- Timer controls:
  - START/PAUSE button (primary action)
  - SKIP button (move to next session, save the session to the api)
  - RESET button (restart current timer)
- Visual indication of current mode (different background colors/themes)
- Session counter (e.g., "1 of 4 sessions")
- Auto-transition to break mode after Pomodoro completion
- Auto-transition to next Pomodoro after break (with user confirmation)

#### 2.1.2 Timer Behavior
- Browser notification when timer completes (if enabled)
- Audio notification with selected sound
- Browser tab title shows remaining time
- Timer continues in background
- Preserve timer state on page refresh

#### 2.1.3 Visual Design
- Clean, minimalist interface
- Large, readable timer display
- Mode-specific background colors/themes
- Smooth animations and transitions
- Responsive design (mobile, tablet, desktop)

### 2.2 Settings Page

#### 2.2.1 Profile Settings
- **Public Username**:
  - Optional text field (0-50 characters)
  - Allows spaces and multiple words
  - Used in Rankings leaderboard
  - Same as login username by default
  - Can be updated anytime to display differently in rankings
  - Preview shows how name will appear in rankings

#### 2.2.2 Timer Duration Settings
- **Pomodoro Duration**: 
  - Default: 25 minutes
  - Range: 1-60 minutes
  - Input: Number input with increment/decrement buttons
- **Short Break Duration**:
  - Default: 5 minutes
  - Range: 1-30 minutes
- **Long Break Duration**:
  - Default: 15 minutes
  - Range: 1-60 minutes
- Save button to persist changes

#### 2.2.3 Notification Settings
- **Enable/Disable Notifications**:
  - Toggle switch
  - Request browser notification permission on enable
  - Notification Sound with Dropdown selector
  - Preview button to play sound
  - Volume control slider (0-100%)

#### 2.2.4 Theme/Background Settings
- **Color Mode Selector**:
  - Three preset themes:
    - **Focus Mode**: Red/Tomato theme
    - **Short Break**: Green/Mint theme
    - **Long Break**: Blue/Sky theme
  - Each mode has customizable background color
  - Color picker for each mode
  - Preview of selected colors

#### 2.2.5 Settings Persistence
- Save settings locally (localStorage) for anonymous/guest users
- Save settings to database for authenticated users
- Sync settings across devices for authenticated users
- Guest users must create account to save settings to database

### 2.3 Profile Management

#### 2.3.1 Profile Page
- **New User (No Profile)**:
  - Display two options:
    - **Create New Profile** button
    - **Load Existing Profile** button
  
- **Create New Profile Form**:
  - Username field (required, unique, 3-50 characters, spaces allowed)
  - 6-digit PIN field (required, numeric only)
  - "Create Profile" button (primary action)
  - Validation:
    - Check username availability via API
    - PIN must be exactly 6 digits
    - Display error messages for validation failures
  
- **Load Existing Profile Form**:
  - Username field (required)
  - 6-digit PIN field (required)
  - "Load Profile" button (primary action)
  - Validation:
    - Verify credentials via API
    - Display error messages for invalid credentials

#### 2.3.2 Profile Session
- Username and session token stored in localStorage
- Session persists until user explicitly logs out or clears browser data
- Session token included in API calls for authentication
- No auto-logout (bootcamp simplification)

#### 2.3.3 Profile Management
- Once profile is loaded:
  - Username appears in navigation (replaces "Profile" link)
  - Username link is inactive (no dropdown)
  - Settings page allows changing public display name (different from login username)
- Guest mode: Users can use timer without profile (settings stored locally only)

### 2.4 Reports Page

#### 2.4.1 Navigation
- Available in main navigation menu
- Requires user authentication
- Redirect to login if not authenticated

#### 2.4.2 Tab 1: Summary
Display personal statistics and progress:

- **Daily Statistics**:
  - Total focus time today
  - Pomodoros completed today
  - Average Pomodoro duration
  - Current streak (consecutive days)

- **Weekly View**:
  - Bar chart showing focus time per day (last 7 days)
  - Total weekly focus time
  - Total Pomodoros completed

- **Monthly View**:
  - Calendar heatmap showing activity
  - Total monthly focus time
  - Most productive day of the week
  - Average daily focus time

- **All-Time Statistics**:
  - Total focus time (formatted: XXh XXm)
  - Total Pomodoros completed
  - Longest streak
  - Account age

#### 2.4.3 Tab 2: Ranking
Global leaderboard of all users:

- **Ranking Table**:
  - Columns:
    - **Rank**: Position number (#1, #2, etc.)
    - **Public Username**: User's display name (or "Anonymous {random}" if not set)
    - **Total Focus Time**: Formatted as hours and minutes
  - Sorting: Descending by total focus time (real-time calculation)
  - Highlight current user's row
  - Pagination (50 users per page)
  - **Note**: Even 1 minute of completed Pomodoro counts toward ranking

- **Time Period Filter** (optional):
  - All Time (default)
  - This Month
  - This Week

- **Search**: Find user by username

## 3. Technical Requirements

### 3.1 Frontend (Vue.js)

#### 3.1.1 Framework & Libraries
- **Vue 3** with Composition API
- **Vue Router** for navigation
- **Pinia** for state management
- **shadcn-vue** for UI components
- **Axios** for API calls (to ASP.NET Core Web API)
- **Day.js** for date/time handling
- **Chart.js** or **Recharts** for data visualization
- **Audio files**: 6 notification sounds bundled in `/src/assets/sounds/`

#### 3.1.2 Key Features
- TypeScript for type safety
- PWA capabilities (optional)
- Service Worker for timer persistence
- Web Audio API for notification sounds
- Notification API for browser notifications

#### 3.1.3 State Management
- User profile state (username, session token, isProfileLoaded)
- Timer state (current time, mode, running status)
- Settings state
- Report data cache

### 3.2 Backend (ASP.NET Core Web API - .NET 9)

#### 3.2.1 API Endpoints

**Authentication API**:
- `POST /api/auth/register` - Create new profile
  - Body: { username, pin }
  - Returns: { userId, username, sessionToken }
  - Validates username uniqueness and PIN format
- `POST /api/auth/login` - Load existing profile
  - Body: { username, pin }
  - Returns: { userId, username, sessionToken }
  - Verifies credentials and generates session token

**User Settings API**:
- `POST /api/settings` - Save user settings (requires session token)
  - Headers: Authorization (Bearer token)
  - Body: Settings object (durations, notifications, themes, publicUsername)
  - Returns: Success status
- `GET /api/settings` - Retrieve user settings (requires session token)
  - Headers: Authorization (Bearer token)
  - Returns: Settings object

**Session Tracking API**:
- `POST /api/sessions` - Record Pomodoro session (completed OR incomplete)
  - Headers: Authorization (Bearer token)
  - Body: { type, durationSeconds, isCompleted, completedAt }
  - Returns: Session ID
  - **Note**: Tracks all sessions, even if stopped/incomplete
- `GET /api/sessions` - Get user's session history
  - Headers: Authorization (Bearer token)
  - Query params: startDate, endDate, limit
  - Returns: Array of sessions

**Statistics API**:
- `GET /api/stats/summary` - Get user's statistics
  - Headers: Authorization (Bearer token)
  - Returns: Daily, weekly, monthly, all-time stats
- `GET /api/stats/ranking` - Get global leaderboard (real-time)
  - Query params: page, limit (default 50)
  - Returns: Array of users with rankings, calculated in real-time
  - Counts all focus time from completed AND incomplete sessions

#### 3.2.2 API Configuration
- Runtime: .NET 9 (ASP.NET Core)
- Controllers-based architecture
- Hosted on Azure App Service (Basic B1 tier)
- CORS: Enable for Static Web App domain
- Environment Variables:
  - `DatabaseConnectionString` (Azure SQL)
  - `JwtSecret` (for session token generation)

#### 3.2.3 Security
- **Session Tokens**: JWT-based tokens for user authentication (Authorization header)
- Input validation and sanitization
- Rate limiting middleware
- SQL injection prevention (Entity Framework Core or parameterized queries)
- Password hashing: Use BCrypt or PBKDF2 for PIN storage

### 3.3 Database (Azure SQL Database)

#### 3.3.1 Schema

**Table: users**
```sql
CREATE TABLE users (
    id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    username NVARCHAR(50) NOT NULL UNIQUE,
    pin_hash NVARCHAR(255) NOT NULL,
    created_at DATETIME2 DEFAULT GETUTCDATE(),
    INDEX idx_username (username)
);
```

**Table: user_settings**
```sql
CREATE TABLE user_settings (
    user_id UNIQUEIDENTIFIER PRIMARY KEY REFERENCES users(id),
    public_username NVARCHAR(50) NULL, -- Display name in rankings (defaults to username)
    pomodoro_duration INT DEFAULT 25,
    short_break_duration INT DEFAULT 5,
    long_break_duration INT DEFAULT 15,
    notifications_enabled BIT DEFAULT 1,
    notification_sound NVARCHAR(50) DEFAULT 'bell',
    notification_volume INT DEFAULT 80,
    theme_focus NVARCHAR(7) DEFAULT '#BA4949',
    theme_short_break NVARCHAR(7) DEFAULT '#38858A',
    theme_long_break NVARCHAR(7) DEFAULT '#397097',
    auto_start_breaks BIT DEFAULT 0,
    auto_start_pomodoro BIT DEFAULT 0,
    long_break_interval INT DEFAULT 4,
    updated_at DATETIME2 DEFAULT GETUTCDATE()
);
```

**Table: pomodoro_sessions**
```sql
CREATE TABLE pomodoro_sessions (
    id INT IDENTITY(1,1) PRIMARY KEY,
    user_id UNIQUEIDENTIFIER REFERENCES users(id),
    session_type NVARCHAR(20) NOT NULL, -- 'pomodoro', 'short_break', 'long_break'
    duration_seconds INT NOT NULL, -- actual time spent (includes incomplete/stopped)
    is_completed BIT DEFAULT 0, -- 1 if full session completed, 0 if stopped early
    completed_at DATETIME2 DEFAULT GETUTCDATE(),
    INDEX idx_user_completed (user_id, completed_at),
    INDEX idx_user_duration (user_id, duration_seconds)
);
```

### 3.4 Infrastructure (Azure)

#### 3.4.1 Azure Resources (Bootcamp - Single Environment)

**Resource Group**:
- Name: `rg-pomodoro-bootcamp`
- Location: East US

**Azure Static Web App**:
- Name: `stapp-pomodoro-bootcamp`
- SKU: Free tier
- Build configuration:
  - App location: `/frontend`
  - Output location: `dist`
  - Build preset: Vue
- Default domain: `*.azurestaticapps.net` (no custom domain)
- SSL/TLS: Automatic (Azure-managed)

**Azure App Service (ASP.NET Core API)**:
- Name: `app-pomodoro-api-bootcamp`
- Plan: Basic B1 (cheapest with always-on)
- Runtime: .NET 9
- OS: Linux
- Always On: Enabled
- CORS: Enabled for Static Web App domain
- Deployment: GitHub Actions

**Azure SQL Database**:
- Server Name: `sql-pomodoro-bootcamp`
- Database Name: `pomodoro_db`
- Service Tier: Basic (5 DTUs)
- Storage: 2 GB
- Backup: 7-day retention (included)
- Firewall: Allow Azure services

**Azure Application Insights** (Optional):
- Name: `appi-pomodoro-bootcamp`
- SKU: Free tier
- Linked to Functions and App Service
- Basic monitoring and diagnostics

#### 3.4.3 Environment Variables
Store in Azure Static Web App Configuration and App Service Settings:
- `VITE_API_BASE_URL` (Frontend - Static Web App)
- `DatabaseConnectionString` (Backend - App Service)
- `JwtSecret` (Backend - App Service)

## 4. Roadmap & Future Enhancements

### 4.1 Phase 1 (MVP) - Current Scope
- Core timer functionality
- User authentication
- Settings customization
- Basic reports and ranking

### 4.2 Phase 2 (Future)
- Task management integration
- Project tracking
- Advanced analytics
- Team/group features
- Mobile apps (iOS, Android)
- Browser extensions
- Integrations (Todoist, Notion, etc.)
- Premium features

### 4.3 Phase 3 (Future)
- Social features (friend challenges)
- Achievements and badges
- Customizable themes
- Background sounds (ambient music)
- Pomodoro templates
- Export data (CSV, JSON)

## 5. Glossary

- **Pomodoro**: A 25-minute focused work session
- **Short Break**: A 5-minute break between Pomodoros
- **Long Break**: A 15-minute break after 4 Pomodoros
- **Session**: One complete Pomodoro or break period
- **Streak**: Consecutive days with at least one completed Pomodoro
- **Focus Time**: Total minutes spent in Pomodoro mode
- **MVP**: Minimum Viable Product