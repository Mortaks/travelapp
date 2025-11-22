# Travel Planner - AI-Powered Trip Planning App

A modern, full-stack web application for planning trips with AI assistance, tracking saved travel plans, and visualizing visited countries on an interactive world map.

## Features

- 🔐 **User Authentication**: Sign up, login, and logout with secure password hashing
- 👤 **Profile Management**: Setup and edit user profile with display name, avatar, and country of residence
- ✈️ **AI Trip Planner**: Generate personalized trip plans based on destination, dates, interests, and budget
- 💾 **Save Trips**: Save and manage your travel plans
- 🗺️ **Interactive Map**: Visualize visited countries based on saved trips
- 📱 **Responsive Design**: Works seamlessly on desktop and mobile devices

## Tech Stack

- **Framework**: Next.js 14 (App Router) with TypeScript
- **Styling**: Tailwind CSS
- **Database**: PostgreSQL with Prisma ORM
- **Authentication**: NextAuth.js
- **Maps**: Leaflet with React-Leaflet
- **Validation**: Zod

## Prerequisites

- Node.js 18+ and npm/yarn
- PostgreSQL database (local or remote)

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Set Up Environment Variables

Create a `.env` file in the root directory:

```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/travel_planner?schema=public"

# NextAuth
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-secret-key-here-change-in-production"

# Optional: For future AI integration
# OPENAI_API_KEY="your-openai-api-key"
```

**Important**: 
- Replace `user` and `password` with your PostgreSQL credentials
- Replace `localhost:5432` with your database host and port if different
- Generate a secure random string for `NEXTAUTH_SECRET` (you can use `openssl rand -base64 32`)

### 3. Set Up Database

```bash
# Generate Prisma Client
npm run db:generate

# Push schema to database (creates tables)
npm run db:push

# Or run migrations (alternative)
npm run db:migrate
```

### 4. Create Uploads Directory

Create a directory for profile image uploads:

```bash
mkdir -p public/uploads
```

**Note**: In production, consider using cloud storage (AWS S3, Cloudinary, etc.) instead of local file storage.

### 5. Run Development Server

```bash
npm run dev
```

The app will be available at [http://localhost:3000](http://localhost:3000)

## Project Structure

```
├── app/
│   ├── api/              # API routes
│   │   ├── auth/         # Authentication endpoints
│   │   ├── profile/      # Profile management
│   │   └── trips/        # Trip CRUD operations
│   ├── app/              # Main app pages (protected)
│   │   ├── trips/        # Trip Planner
│   │   ├── saved/        # Saved Trips
│   │   ├── map/          # World Map
│   │   └── profile/      # User Profile
│   ├── auth/             # Auth pages (login/signup)
│   ├── profile/          # Profile setup
│   └── layout.tsx        # Root layout
├── components/           # React components
├── lib/                  # Utilities and helpers
│   ├── auth.ts          # NextAuth configuration
│   ├── prisma.ts        # Prisma client
│   ├── ai-trip-generator.ts  # Mock AI trip generator
│   └── countries.ts      # Country list
├── prisma/
│   └── schema.prisma    # Database schema
└── types/               # TypeScript type definitions
```

## User Flow

1. **Sign Up**: Create a new account with email and password
2. **Profile Setup**: Complete profile with display name, avatar, and country (required after signup)
3. **Trip Planner**: Generate AI-powered trip plans
4. **Save Trips**: Save generated plans for later
5. **View Saved Trips**: Browse and manage saved travel plans
6. **Map View**: See visited countries highlighted on world map
7. **Profile**: Edit profile information and logout

## AI Integration

Currently, the app uses a **mock AI trip generator** (`lib/ai-trip-generator.ts`). To integrate with a real AI service (e.g., OpenAI):

1. Install the AI SDK: `npm install openai` (or your preferred service)
2. Update `lib/ai-trip-generator.ts` to call the real API
3. Add your API key to `.env`
4. Update the `generateTripPlan` function to use the real service

## Database Schema

### User
- id, email, passwordHash
- displayName, profileImageUrl, countryOfResidence
- profileSetupComplete
- timestamps

### TripPlan
- id, userId (FK)
- title, destinationCountry
- startDate, endDate
- interests (array)
- budget, currency
- planData (JSON - stores AI-generated plan)
- timestamps

## Production Deployment

Before deploying to production:

1. **Environment Variables**: Set all required env vars in your hosting platform
2. **Database**: Use a managed PostgreSQL service (e.g., Supabase, Neon, Railway)
3. **File Storage**: Replace local file storage with cloud storage
4. **Security**: 
   - Use strong `NEXTAUTH_SECRET`
   - Enable HTTPS
   - Set secure cookie options
5. **Build**: Run `npm run build` to test production build

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `npm run db:generate` - Generate Prisma Client
- `npm run db:push` - Push schema to database
- `npm run db:migrate` - Run migrations
- `npm run db:studio` - Open Prisma Studio (database GUI)

## Troubleshooting

### Database Connection Issues
- Verify PostgreSQL is running
- Check DATABASE_URL format
- Ensure database exists

### Authentication Issues
- Verify NEXTAUTH_SECRET is set
- Check NEXTAUTH_URL matches your domain

### Map Not Loading
- Ensure Leaflet CSS is imported
- Check browser console for errors
- Verify GeoJSON data is loading

## License

MIT

## Future Enhancements

- Real AI integration (OpenAI, Anthropic, etc.)
- Social features (share trips, follow users)
- Trip collaboration
- Export trips to PDF/calendar
- Advanced map features (markers, routes)
- Trip recommendations based on history
- Integration with booking services

