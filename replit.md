# Telegram Taxi Bot

## Overview
This is a Telegram bot-based taxi/service ordering application built with Node.js, Express, and the Telegram Bot API. The application provides a complete ecosystem for managing taxi and delivery services with real-time order matching between clients and drivers.

## Project Structure
- `server.js` - Main Express server with Telegram bot integration
- `public/client.html` - Client interface for ordering services
- `public/driver.html` - Driver interface for accepting orders
- `public/admin.html` - Admin panel with driver management and statistics
- `public/style-enhancements.css` - Enhanced animations, themes, and responsive styles
- `db.json` - JSON-based user database
- `alert.mp3` - Sound notification for new orders (drivers)
- `success.mp3` - Sound notification for successful order (clients)

## Features
- **Multiple Service Types**: Taxi, Cargo/Freight, Courier, Tow Truck
- **Role-based System**: Admin, Approved Drivers, Pending Drivers, Clients
- **Real-time Order Management**: Live order feed for drivers with skeleton loaders
- **In-app Chat**: Direct messaging between clients and drivers
- **Driver Approval System**: Admin can approve/reject driver applications
- **Telegram Web App**: Embedded web interfaces within Telegram
- **Professional Driver Badges**: ⭐Топ-водій, 🏆Легенда, 🔥Активний, 💎Премум, ⚡Ідеальний
- **QR Quick Login**: Drivers can generate QR codes for fast login via scanner
- **Admin Dashboard**: Live statistics, driver filtering (Online, Top Rated, Active), and detailed analytics
- **Dark/Light Theme Toggle**: Persistent theme preference with localStorage
- **Advanced UI/UX**: Animated cards, skeleton loading states, glassmorphism design, bottom navigation
- **Order Status Tracking**: Visual progress bar showing order journey
- **Rating System**: 1-5 star ratings with optional comments after order completion
- **Rate Limiting**: Anti-spam protection with order rate limiting per user
- **Real-time Statistics**: Animated counters on admin panel

## Technology Stack
- Node.js with Express
- Telegram Bot API (node-telegram-bot-api)
- Vanilla JavaScript (client-side)
- JSON file-based database
- CORS enabled for cross-origin requests
- Leaflet.js (prepared for future map integration)
- QRCode.js library (for QR code generation)

## Configuration
The application uses environment variables for configuration:
- `TELEGRAM_BOT_TOKEN` - **Required** Your Telegram bot token from BotFather (bot features disabled without this)
- `ADMIN_ID` - Telegram user ID of the admin (defaults to 7677921905)
- `REPLIT_DEV_DOMAIN` - Automatically set by Replit for the web app URL

## Database Structure
The `db.json` file stores:
- `users` - User profiles with roles, custom names, online status, and activity tracking
- `driverCodes` - One-time driver registration codes with usage tracking
- `orders` - Order history with complete status lifecycle
- `ratings` - Driver ratings and client feedback
- `messages` - In-app chat messages between drivers and clients
- `notifications` - Push notification history

**Note**: The application will start successfully without a bot token, but Telegram bot features will be disabled. The web interfaces (client and driver portals) will still work for testing purposes.

## Setup Instructions
1. Get a Telegram bot token from [@BotFather](https://t.me/botfather)
2. Add your bot token to Replit Secrets as `TELEGRAM_BOT_TOKEN`
3. (Optional) Add your Telegram user ID as `ADMIN_ID` in Replit Secrets
4. The application will automatically run on port 5000
5. Start chatting with your bot in Telegram using `/start`

## Bot Commands
- `/start` - Initialize the bot and show available options (personalized by role)
- `/app` - Open the web app interface
- `/generate [N]` - (Admin only) Generate N unique one-time driver codes (1-10, default 1)
- `/codes` - (Admin only) Show all unused driver codes
- `/drivers` - (Admin only) List all approved drivers with status
- `/stats` - (Admin only) View system statistics
- `/setname ID NAME` - (Admin only) Set custom name for a driver
- **One-time Code** - Send your unique 8-character code to apply as a driver

## User Roles
- **Client**: Default role, can order services
- **Driver (Pending)**: Applied to be a driver, awaiting approval
- **Driver (Approved)**: Can accept and fulfill orders, earn ratings
- **Admin**: Full access, can approve drivers, manage users, view analytics

## Recent Changes

### November 21, 2025 - Dynamic Pricing from Drivers + Admin Panel Refactor (LATEST)
- **💰 Dynamic Driver Pricing System**:
  - Removed automatic price calculation and geolocation
  - Waterfall system: Client makes order → Driver reviews → Driver sets custom price → Client accepts/rejects
  - If client rejects price → order returns to "pending" for next driver
  - `/set-driver-price`, `/accept-driver-price`, `/reject-driver-price` endpoints
  - Simple and transparent pricing negotiation model

- **📸 Telegram Photo Integration**:
  - Admin panel now shows driver profile photos from Telegram accounts
  - Beautiful circular photo display in edit modal (120x120px)
  - `/get-driver-photo/:driverId` endpoint retrieves and caches profile pictures
  - Uses Telegram Bot API `getUserProfilePhotos()` for automatic photo fetching

- **✏️ Driver Profile Editing**:
  - Admin can edit driver details: Custom name, phone, biography
  - Photo, name, phone, and bio all editable in single modal
  - Changes saved to database immediately

- **🗑️ Admin Panel Cleanup**:
  - Removed "Filter Orders by Date" section (no longer needed)
  - Removed "Action Logs" tracking panel
  - Cleaner, more focused admin dashboard
  - Kept: Statistics, Top 10 Drivers, Bonuses/Penalties, Announcements, Data Export

### November 21, 2025 - Professional Badges & QR Quick Login
- **🎖️ Professional Driver Badges** - Automatic achievement system:
  - ⭐ **Top Driver** - Earned at 4.8+ rating
  - 🏆 **Legend** - Earned at 100+ completed orders
  - 🔥 **Active** - Earned at 50+ completed orders
  - 💎 **Premium** - Earned at 20+ orders + 4.5+ rating
  - ⚡ **Perfect** - Earned at 50+ ratings + 5.0 rating
  - Badges display on admin panel with animated gradient backgrounds
  
- **🔐 QR Quick Login System** - Fast and secure driver authentication:
  - Dedicated QR button (📱) on driver panel (bottom-right corner)
  - Beautiful modal popup with animated entrance
  - QR code encodes driver ID for quick scanner login
  - Prevents manual entry errors and speeds up authentication
  - Perfect for high-turnover driver operations
  
- **🎨 Enhanced UI Components**:
  - Professional badge styling with gradient colors
  - Skeleton loaders for data fetching (shimmer animation)
  - QR modal with glassmorphism design
  - Bottom navigation bar for mobile optimization
  - Theme toggle button with persistent localStorage preference

### November 21, 2025 - Admin Panel Enhancements & UX Improvements
- **📊 Live Admin Dashboard**:
  - Animated counters for total orders, completed orders, pending orders, active drivers
  - Real-time statistics with shimmer skeleton loading
  - Driver filtering system: Все / Online / Top Rated / Active
  - Sort and group drivers by rating and activity
  - Last activity timestamps for each driver

- **🎨 Advanced Animations & Effects**:
  - SlideInUp animations for card entrances
  - Shimmer skeleton loaders during data fetch
  - Pulse-glow effects on interactive elements
  - Count-up animations for statistics
  - Smooth transitions and hover effects throughout

- **🌓 Dark/Light Theme Toggle**:
  - Theme preference saved to localStorage
  - Smooth color transitions between themes
  - Preserved styling across all pages (client, driver, admin)
  - Glassmorphism effects work in both themes

- **📱 Mobile Optimization**:
  - Bottom navigation bar for quick navigation
  - Responsive grid layouts
  - Touch-friendly button sizes
  - Vertical scrolling optimization

- **🚗 Order Status Visualization**:
  - Progress bar showing order journey stages:
    - ✓ Arrived / 🚗 In Transit / 📍 Completed
  - Visual stage indicators with active highlighting
  - ETA display for each order stage

- **⭐ Enhanced Rating System**:
  - Animated star selection with visual feedback
  - Optional comment field
  - Star animations trigger on user interaction
  - Rating data persists in database

### November 21, 2025 - One-Time Driver Codes System
- **🎫 Unique One-Time Codes** - Complete driver registration system overhaul
  - Admin generates unique 8-character codes with `/generate` command
  - Each code can only be used once by one driver
  - Codes are tracked in database with creation/usage metadata
  - `/codes` command shows all unused codes
  - Prevents code reuse and unauthorized registrations
  - Codes stored with: creation date, creator ID, usage status, and user who redeemed it

### November 21, 2025 - UX & Security Improvements
- **🔐 Secure Driver Registration** - Improved from shared secret to unique codes
  - Replaced public `/register_driver` command
  - Each driver gets their own unique registration code
- **✨ Enhanced Welcome Messages** - Role-specific personalized greetings:
  - New clients: Warm welcome with service overview
  - Approved drivers: Motivational message with call to action
  - Admin: Full command list and dual interface access
  - Pending drivers: Status update with patience message
- **🎯 Button-Only Interface** - Clients use only buttons, no manual command typing required
- **🧹 Auto Chat Cleanup** - Messages between client and driver are automatically deleted after order completion
- **🧪 Unique Test IDs** - Each browser tester gets unique localStorage-based ID (prevents test conflicts)
- **📱 Improved Keyboards** - Better button layouts and descriptions for all user roles

### November 19, 2025
- **Fixed "Finish Order" button** - Added `/finish-order` endpoint to properly complete and remove orders
- **Persistent state restoration** - Both client and driver now restore active orders on app reopen via `/current-order/:userId` endpoint
- **Modern iPhone-style UI redesign**:
  - Client interface: Purple gradient background, glassmorphism cards, smooth animations
  - Driver interface: Pink gradient background, iOS-inspired design elements
  - Both use SF Pro font family, rounded corners, soft shadows, and smooth transitions
- **Enhanced order lifecycle** - Full support for pending → accepted → completed states with proper UI updates
- **Fixed button freeze issue**:
  - Replaced `location.reload()` with dynamic UI updates to prevent app freezing in Telegram WebApp
  - Added proper error handling and loading states for "Accept" and "Finish" buttons
  - Implemented polling interval management to prevent memory leaks
  - Added HTTP response validation before updating UI state

## Deployment & Publishing
The application is fully configured for Replit deployment:
- **Deployment Type**: VM (for persistent bot polling and stateful WebApp operations)
- **Port**: 5000 (accessible to users)
- **Build**: npm install (automatic)
- **Run**: npm start (automatic via workflow)
- Ready for production deployment once `TELEGRAM_BOT_TOKEN` secret is configured

## Known Limitations & Future Enhancements
- **Orders reset on server restart** (use persistent database for production)
- **Leaflet.js library** installed and ready for real-time GPS tracking and route visualization
- **Map integration** prepared for future implementation
- **Scalability**: For production use, migrate from JSON to PostgreSQL via Replit integrations

## Architecture Notes
- The application uses a JSON file for data persistence (db.json)
- Orders are stored in-memory and reset on server restart
- Telegram bot polling is used for receiving updates (alternative: webhooks for production)
- Static files are served from the public directory
- CORS is enabled to allow cross-origin requests
- All API endpoints support real-time updates via polling

## Admin Credentials
- **Default Admin ID**: 7677921905 (configurable via ADMIN_ID env var)
- **Admin Panel URL**: `/admin.html` (accessible via `/app` command in bot)
- **Admin has exclusive access to**: Driver approval, statistics, code generation, user management
