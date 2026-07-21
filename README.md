# Police360 AI Platform

An advanced, integrated AI-powered law enforcement management system combining citizen and police dashboards with sophisticated analytics, AI capabilities, and real-time monitoring.

## 🎯 Features

### For Citizens
- **🚨 Emergency SOS** - Instant emergency distress signals with GPS location tracking
- **📝 Complaint Filing** - Detailed crime reports with evidence upload support
- **🤐 Anonymous Tips** - Submit information safely and anonymously
- **👤 Missing Persons** - Report missing people to all police stations instantly
- **🚗 Accident Reporting** - Report traffic accidents and injuries
- **📍 Nearby Services** - Find hospitals and police stations in vicinity
- **☎️ Contact Police** - Access emergency numbers and station details
- **🔍 Case Tracking** - Real-time status updates on filed reports
- **🤖 AI Chat Assistant** - Intelligent conversational support

### For Police Officers
- **📊 Live Incident Dashboard** - Real-time visualization of all incidents
- **🗺️ Interactive Maps** - Incident, patrol, station, CCTV, and hospital locations
- **🚔 Patrol Management** - Track and manage patrol units in real-time
- **📋 FIR Management** - Create, update, and manage First Information Reports
- **🔗 Evidence Tracking** - Chain of custody management for evidence
- **📈 Crime Analytics** - Trends, heatmaps, and distribution analysis
- **🎯 Crime Prediction** - AI-driven predictive analytics for hotspots
- **📑 Case Management** - Investigation tracking and status updates
- **👥 Officer Workload** - Track assigned cases and availability

### AI & Automation Features
- **🤖 Crime Prediction** - Machine learning for crime hotspot identification
- **🔎 Suspect Pattern Analysis** - Identify matching patterns across cases
- **📄 Report Summarization** - Automated case summary generation
- **📸 OCR Technology** - Document scanning and text extraction
- **🎤 Voice Assistance** - Hands-free voice commands
- **🌐 Translation** - Multi-language support for reports
- **💬 AI Chatbot** - Intelligent assistance for both citizens and officers

## 🏗️ Architecture

### Tech Stack
- **Frontend**: Next.js 16 + React 19 + TypeScript
- **Styling**: Tailwind CSS 4
- **Backend**: Next.js API Routes
- **Database**: PostgreSQL via Drizzle ORM
- **Maps**: Leaflet.js / Google Maps
- **Charts**: Recharts
- **State Management**: Zustand
- **Real-time**: WebSockets ready
- **Icons**: Lucide React

### Database Schema

#### Core Tables
- **users** - Citizens, police officers, admins
- **incidents** - Crime reports, accidents, SOS calls
- **firs** - First Information Reports
- **evidence** - Evidence chain management
- **officers** - Police officer profiles
- **police_stations** - Station information
- **patrol_units** - Active patrol vehicles
- **cctvCameras** - CCTV camera locations
- **hospitals** - Hospital locations
- **missingPersons** - Missing person reports
- **crimeAnalytics** - Analytics and heatmap data
- **dailyStats** - Daily statistics and trends
- **aiChatLogs** - AI interaction history

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- PostgreSQL 14+
- npm or yarn

### Installation

```bash
# Clone the repository
git clone <repo-url>
cd police360

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env

# Update DATABASE_URL in .env
DATABASE_URL=postgresql://user:password@localhost:5432/police360_db

# Run database migrations
npx drizzle-kit push

# Start development server
npm run dev
```

Visit:
- **Home Page**: http://localhost:3000
- **Citizen App**: http://localhost:3000/citizen
- **Police Dashboard**: http://localhost:3000/police

## 📚 API Endpoints

### Incidents
```
GET  /api/incidents              - List incidents
POST /api/incidents              - Create incident
```

### FIR Management
```
GET  /api/firs                   - List FIRs
POST /api/firs                   - File new FIR
```

### Patrol Units
```
GET  /api/patrol                 - List patrol units
POST /api/patrol                 - Create patrol unit
PUT  /api/patrol                 - Update patrol location/status
```

### Maps Data
```
GET  /api/maps                   - Get all map data
```

### Analytics
```
GET  /api/analytics              - Crime analytics and heatmaps
POST /api/analytics              - Record analytics data
```

### AI Chat
```
GET  /api/ai/chat                - Get chat history
POST /api/ai/chat                - Send message to AI
```

### Missing Persons
```
GET  /api/missing-persons        - List missing persons
POST /api/missing-persons        - Report missing person
```

### Police Stations
```
GET  /api/stations               - List police stations
POST /api/stations               - Add police station
```

### Officers
```
GET  /api/officers               - List officers
POST /api/officers               - Add officer
```

### Users
```
GET  /api/users                  - List users
POST /api/users                  - Create user
```

### CCTV Cameras
```
GET  /api/cctv                   - List CCTV cameras
POST /api/cctv                   - Add CCTV camera
```

### Hospitals
```
GET  /api/hospitals              - List hospitals
POST /api/hospitals              - Add hospital
```

### Evidence
```
GET  /api/evidence               - Get evidence
POST /api/evidence               - Record evidence
```

## 🗺️ Pages

### Public Pages
- `/` - Landing page with feature overview
- `/citizen` - Citizen application
- `/police` - Police dashboard

## 🔐 Authentication

The system supports:
- Role-based access control (citizen, police_officer, admin)
- Anonymous reporting for sensitive cases
- Session management for officers

Ready for integration with:
- Clerk Auth
- Supabase Auth
- NextAuth.js

## 📱 Real-Time Features

Ready for implementation:
- Live patrol tracking
- Real-time incident updates
- Push notifications
- WebSocket connections

## 🤖 AI Features Available

The system includes AI endpoints for:
1. **Chat/Conversational AI** - Help citizens and officers
2. **Crime Prediction** - Identify potential hotspots
3. **Suspect Analysis** - Pattern matching across cases
4. **Report Generation** - Automated FIR summarization
5. **OCR** - Document text extraction
6. **Translation** - Multi-language support
7. **Voice Processing** - Speech-to-text and text-to-speech

Ready to integrate with:
- OpenAI GPT-4 / GPT-3.5
- Google Gemini
- Anthropic Claude
- Whisper for voice

## 📊 Analytics Dashboard

Features include:
- Daily crime trends
- Case closure rates
- Response time metrics
- Officer workload tracking
- Patrol efficiency
- Crime heatmaps
- Crime type distribution
- AI-driven predictions

## 🔄 Workflows

### Citizen Reporting Flow
1. Citizen files complaint/report
2. AI processes and categorizes
3. Assigned to nearest available officer
4. Officer acknowledges
5. Investigation begins
6. Evidence collected
7. FIR filed
8. Case tracking updates sent to citizen
9. Case resolved/closed

### Police Response Flow
1. Incident alert received
2. Geolocation analyzed
3. Nearest patrol assigned
4. Real-time tracking enabled
5. Evidence collected
6. FIR generated (AI-assisted)
7. Investigation notes recorded
8. Analytics updated
9. Case status communicated

## 🛡️ Security Features

- Role-based access control
- Anonymous reporting support
- Data encryption ready
- Audit trails
- Evidence chain of custody
- User authentication (extensible)

## 🚀 Deployment

### Vercel (Recommended)
```bash
npm run build
# Push to Vercel
```

### Docker
```bash
docker build -t police360 .
docker run -p 3000:3000 police360
```

### Manual Deployment
- Build: `npm run build`
- Start: `npm start`
- Requires PostgreSQL connection

## 📈 Performance

- Optimized database queries with Drizzle ORM
- Indexed tables for fast lookups
- Pagination support on all list endpoints
- Ready for caching layers (Redis)

## 🔮 Future Enhancements

- [ ] Real-time WebSocket updates
- [ ] Advanced ML-based crime prediction
- [ ] Voice-activated commands
- [ ] Video streaming for patrols
- [ ] Mobile native apps (React Native)
- [ ] Blockchain for evidence integrity
- [ ] Advanced biometric identification
- [ ] Integration with traffic cameras
- [ ] Automated dispatch system
- [ ] Multi-language support
- [ ] Integration with hospitals for emergencies
- [ ] Community safety reports

## 📞 Support

For issues or feature requests, please open an issue in the repository.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Contributing

Contributions are welcome! Please fork the repository and submit pull requests.

## 🎓 Documentation

### Database
- Drizzle ORM: https://orm.drizzle.team
- PostgreSQL: https://www.postgresql.org/docs

### Frontend
- Next.js: https://nextjs.org/docs
- React: https://react.dev
- Tailwind CSS: https://tailwindcss.com/docs
- Lucide Icons: https://lucide.dev

### Maps
- Leaflet: https://leafletjs.com
- React-Leaflet: https://react-leaflet.js.org

### Charts
- Recharts: https://recharts.org

---

**Police360 AI Platform** - Making law enforcement smarter, faster, and more accessible.
