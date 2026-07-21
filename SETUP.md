# Police360 AI Platform - Setup Guide

## Quick Start

### 1. Environment Setup

```bash
# Create .env file (already created with default values)
DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:5432/app_db
```

### 2. Database Initialization

```bash
# Apply database schema
npx drizzle-kit push

# Verify connection
psql postgresql://postgres:postgres@127.0.0.1:5432/app_db -c "SELECT version();"
```

### 3. Development Server

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Open browser to:
# - Home: http://localhost:3000
# - Citizen App: http://localhost:3000/citizen
# - Police Dashboard: http://localhost:3000/police
```

## Database Schema

The application uses the following PostgreSQL tables:

### Users Table
```sql
- id (UUID, Primary Key)
- email (VARCHAR, Unique)
- phone (VARCHAR)
- name (VARCHAR)
- role (ENUM: citizen, police_officer, admin)
- isAnonymous (BOOLEAN)
- profileImage (TEXT)
- createdAt, updatedAt (TIMESTAMP)
```

### Incidents Table
```sql
- id (UUID, Primary Key)
- citizenId (UUID, Foreign Key to users)
- type (ENUM: crime, accident, missing_person, sos, anonymous_tip, complaint)
- status (ENUM: reported, acknowledged, under_investigation, resolved, closed, dismissed)
- title (VARCHAR)
- description (TEXT)
- latitude, longitude (DECIMAL)
- address (TEXT)
- isAnonymous (BOOLEAN)
- attachments (JSON)
- priority (ENUM: low, medium, high, critical)
- assignedOfficerId (UUID, Foreign Key to officers)
- createdAt, updatedAt (TIMESTAMP)
```

### FIRs Table
```sql
- id (UUID, Primary Key)
- firNumber (VARCHAR, Unique)
- incidentId (UUID, Foreign Key to incidents)
- filledBy (UUID, Foreign Key to officers)
- status (ENUM: draft, filed, under_investigation, closed, dismissed)
- offences (TEXT)
- suspectInfo (JSON)
- investigationNotes (TEXT)
- evidence (JSON)
- filedAt (TIMESTAMP)
- closedAt (TIMESTAMP)
- createdAt, updatedAt (TIMESTAMP)
```

### Officers Table
```sql
- id (UUID, Primary Key)
- userId (UUID, Foreign Key to users)
- stationId (UUID, Foreign Key to police_stations)
- badge (VARCHAR, Unique)
- rank (VARCHAR)
- specialization (VARCHAR)
- isAvailable (BOOLEAN)
- createdAt, updatedAt (TIMESTAMP)
```

### Police Stations Table
```sql
- id (UUID, Primary Key)
- name (VARCHAR)
- address (TEXT)
- latitude, longitude (DECIMAL)
- phone (VARCHAR)
- capacity (INTEGER)
- createdAt, updatedAt (TIMESTAMP)
```

### Patrol Units Table
```sql
- id (UUID, Primary Key)
- unitName (VARCHAR, Unique)
- status (ENUM: available, on_duty, responding, on_break)
- latitude, longitude (DECIMAL)
- assignedOfficerId (UUID, Foreign Key)
- assignedStationId (UUID, Foreign Key)
- lastUpdate (TIMESTAMP)
- createdAt, updatedAt (TIMESTAMP)
```

### Additional Tables
- **evidence** - Evidence chain management
- **cctvCameras** - CCTV locations
- **hospitals** - Hospital locations
- **missingPersons** - Missing person reports
- **crimeAnalytics** - Crime data and heatmaps
- **dailyStats** - Daily statistics
- **aiChatLogs** - AI interaction history

## Sample Data Population

### Insert Sample Users

```sql
INSERT INTO users (id, email, phone, name, role, created_at, updated_at)
VALUES 
('550e8400-e29b-41d4-a716-446655440001', 'citizen1@example.com', '555-0001', 'John Doe', 'citizen', NOW(), NOW()),
('550e8400-e29b-41d4-a716-446655440002', 'officer1@example.com', '555-0002', 'Officer Smith', 'police_officer', NOW(), NOW()),
('550e8400-e29b-41d4-a716-446655440003', 'admin@example.com', '555-0003', 'Admin User', 'admin', NOW(), NOW());
```

### Insert Sample Police Station

```sql
INSERT INTO police_stations (id, name, address, latitude, longitude, phone, capacity, created_at, updated_at)
VALUES 
('550e8400-e29b-41d4-a716-446655550001', 'Downtown Police Station', '123 Main St', 40.7128, -74.0060, '555-1000', 50, NOW(), NOW());
```

### Insert Sample Officer

```sql
INSERT INTO officers (id, user_id, station_id, badge, rank, specialization, is_available, created_at, updated_at)
VALUES 
('550e8400-e29b-41d4-a716-446655660001', '550e8400-e29b-41d4-a716-446655440002', '550e8400-e29b-41d4-a716-446655550001', 'BADGE-001', 'Detective', 'Robbery', true, NOW(), NOW());
```

## API Testing

### Test Incident Creation

```bash
curl -X POST http://localhost:3000/api/incidents \
  -H "Content-Type: application/json" \
  -d '{
    "citizenId": "550e8400-e29b-41d4-a716-446655440001",
    "type": "crime",
    "title": "Robbery at Downtown",
    "description": "Attempted robbery at Main Street",
    "latitude": "40.7128",
    "longitude": "-74.0060",
    "address": "Main Street, Downtown",
    "priority": "high"
  }'
```

### Get Incidents

```bash
curl http://localhost:3000/api/incidents?status=reported&limit=10
```

### Test Chat API

```bash
curl -X POST http://localhost:3000/api/ai/chat \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "550e8400-e29b-41d4-a716-446655440001",
    "message": "How do I report a crime?"
  }'
```

## Integration Points

### Ready for AI Integration

1. **OpenAI/Gemini API**
   - Environment: `OPENAI_API_KEY` or `GEMINI_API_KEY`
   - Endpoint: `/api/ai/chat` (currently uses placeholder responses)

2. **Whisper for Voice**
   - Integrate at `/api/ai/voice`
   - Speech-to-text for voice reports

3. **Google Vision for OCR**
   - Integrate for document scanning
   - Store at `/api/ai/ocr`

### Ready for Maps Integration

1. **Google Maps API**
   - Configure API key: `NEXT_PUBLIC_GOOGLE_MAPS_KEY`
   - Components ready in `/police` and `/citizen`

2. **Leaflet.js**
   - Already installed
   - Can replace Google Maps anytime

### Ready for Authentication

1. **Clerk Auth** (Recommended)
   - Install: `npm install @clerk/nextjs`
   - Configure environment variables

2. **NextAuth.js**
   - Install: `npm install next-auth`
   - Already supports role-based access

## Deployment

### Vercel Deployment

```bash
# Push to GitHub
git push origin main

# Vercel automatically deploys
# Add environment variables in Vercel dashboard:
# - DATABASE_URL
# - Any API keys (OPENAI_API_KEY, etc.)
```

### Docker Deployment

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

EXPOSE 3000

CMD ["npm", "start"]
```

### Manual Deployment (VPS/Server)

```bash
# Build for production
npm run build

# Start production server
npm start

# Use PM2 for process management
npm install -g pm2
pm2 start "npm start" --name police360
```

## Performance Optimization

### Database Indexes
All tables have strategic indexes for:
- email lookups
- status filtering
- location queries
- timestamp sorting

### Frontend Optimization
- Next.js automatic code splitting
- Image optimization ready
- CSS minification
- Production build: ~200KB gzipped

### Caching Strategy
- Static pages cached at build time
- API responses cacheable with `Cache-Control` headers
- Ready for Redis integration

## Troubleshooting

### Database Connection Issues

```bash
# Test connection
psql $DATABASE_URL -c "SELECT 1"

# Check logs
tail -f .next/build.log
```

### Build Issues

```bash
# Clean build
rm -rf .next
npm run build

# Type check
npm exec tsc -- --noEmit
```

### API Errors

Check browser console for detailed error messages. All API errors return:
```json
{
  "error": "Descriptive error message"
}
```

## Next Steps

1. **Integrate Authentication** - Connect Clerk or NextAuth
2. **Add AI Services** - Integrate OpenAI/Gemini
3. **Setup Maps** - Configure Google Maps or Leaflet
4. **Real-time Updates** - Add Socket.io/WebSockets
5. **Mobile App** - Build React Native app
6. **Advanced Analytics** - Implement ML models
7. **SMS/Email Notifications** - Integrate Twilio/SendGrid
8. **Document Storage** - Setup S3/Cloud Storage

## Support & Documentation

- Next.js Docs: https://nextjs.org/docs
- Drizzle ORM: https://orm.drizzle.team
- PostgreSQL: https://www.postgresql.org/docs
- Tailwind: https://tailwindcss.com
- Recharts: https://recharts.org
- Leaflet: https://leafletjs.com

---

**Police360 AI Platform** - Ready to protect and serve with AI
