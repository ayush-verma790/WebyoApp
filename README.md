# WebToApp - Website to Android App Converter

A full-stack SaaS platform that converts any website into a native Android application using WebView technology.

## Features

- **User Authentication**: Secure sign-up and login with Supabase Auth
- **Project Management**: Create and manage multiple app conversion projects
- **Custom Branding**: Configure app name, package name, icons, and colors
- **Automated Builds**: Docker-powered build system for generating APKs
- **Build History**: Track all builds with detailed logs and status
- **Instant Downloads**: Download compiled APKs immediately after build completion
- **Real-time Updates**: Live build status updates in the dashboard
- **Row Level Security**: Secure data isolation with Supabase RLS

## Tech Stack

### Frontend
- **Next.js 16** - React framework with App Router
- **TypeScript** - Type-safe development
- **Tailwind CSS v4** - Utility-first styling
- **shadcn/ui** - Beautiful UI components
- **Lucide Icons** - Icon system

### Backend
- **Supabase** - PostgreSQL database with RLS
- **Supabase Auth** - Email/password authentication
- **Next.js API Routes** - Serverless API endpoints

### Android Build System
- **Docker** - Containerized build environment
- **Android SDK** - APK compilation
- **Kotlin** - Android app development
- **WebView** - Web content rendering

## Database Schema

### projects
- Stores app conversion project configurations
- Fields: name, website_url, app_name, package_name, icon_url, splash_url, primary_color, status, apk_url
- RLS policies ensure users only access their own projects

### builds
- Tracks build history and status
- Fields: project_id, status, build_logs, error_message, apk_url, apk_size, build_duration
- RLS policies based on project ownership

## Android WebView Template

The platform uses a native Android template that:
- Wraps websites in a WebView with full JavaScript support
- Handles navigation with back button support
- Enables local storage and DOM storage
- Supports custom branding (colors, icons, splash screens)
- Builds production-ready APKs with proper permissions

## API Endpoints

- `POST /api/projects` - Create new project
- `GET /api/projects` - List user's projects
- `POST /api/projects/[id]/build` - Start build process
- `GET /api/projects/[id]/builds` - Get build history

## Build Process

1. User creates project with website URL and app configuration
2. Click "Start Build" to trigger Docker build worker
3. Docker container:
   - Clones Android WebView template
   - Injects website URL and branding
   - Compiles APK with Android SDK
   - Uploads to storage
4. User downloads compiled APK

## Security

- Row Level Security (RLS) on all tables
- Supabase Auth for secure authentication
- Email verification for new accounts
- Protected API routes with auth checks
- Secure cookie management for sessions

## Getting Started

1. Clone the repository
2. Install dependencies: `npm install`
3. Set up Supabase integration (database and auth)
4. Run database migration scripts in `/scripts`
5. Start development server: `npm run dev`
6. Build Docker image: `docker build -t webtoapp-builder ./docker`

## Environment Variables

All environment variables are automatically configured through Supabase integration:
- SUPABASE_URL
- SUPABASE_ANON_KEY
- POSTGRES_URL
- (and other Supabase-related variables)

## Production Deployment

Deploy to Vercel with one click. The platform automatically:
- Sets up Supabase integration
- Configures environment variables
- Deploys serverless API routes
- Enables real-time database updates

## Future Enhancements

- Custom icon and splash screen uploads
- iOS app support
- Firebase integration options
- Advanced WebView configurations
- App store submission assistance
- Progressive Web App (PWA) conversion
