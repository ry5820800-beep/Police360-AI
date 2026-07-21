# Police360 AI Platform - API Documentation

## Base URL
```
http://localhost:3000/api
```

## Authentication
Currently, the API endpoints accept requests without authentication. For production, integrate:
- Clerk Auth
- NextAuth.js
- Custom JWT implementation

## Response Format

### Success Response
```json
{
  "success": true,
  "message": "Operation completed",
  "data": {}
}
```

### Error Response
```json
{
  "error": "Error description"
}
```

---

## Incident Management

### Get All Incidents
```
GET /api/incidents
```

**Query Parameters:**
- `status` - Filter by status (reported, acknowledged, under_investigation, resolved, closed, dismissed)
- `type` - Filter by type (crime, accident, missing_person, sos, anonymous_tip, complaint)
- `limit` - Number of results (default: 50)

**Example:**
```bash
curl "http://localhost:3000/api/incidents?status=reported&type=crime&limit=20"
```

**Response:**
```json
[
  {
    "id": "uuid",
    "citizenId": "uuid",
    "type": "crime",
    "status": "reported",
    "title": "Robbery at Downtown",
    "description": "Attempted robbery",
    "latitude": "40.7128",
    "longitude": "-74.0060",
    "address": "Main Street",
    "isAnonymous": false,
    "priority": "high",
    "assignedOfficerId": "uuid or null",
    "createdAt": "2024-01-15T10:30:00Z",
    "updatedAt": "2024-01-15T10:30:00Z"
  }
]
```

### Create New Incident
```
POST /api/incidents
```

**Request Body:**
```json
{
  "citizenId": "uuid",
  "type": "crime",
  "title": "Robbery",
  "description": "Details of the incident",
  "latitude": "40.7128",
  "longitude": "-74.0060",
  "address": "123 Main St",
  "isAnonymous": false,
  "priority": "high",
  "attachments": ["url1", "url2"]
}
```

**Response:**
```json
{
  "success": true,
  "message": "Incident reported successfully"
}
```

---

## FIR Management

### Get All FIRs
```
GET /api/firs
```

**Query Parameters:**
- `status` - Filter by status (draft, filed, under_investigation, closed, dismissed)
- `limit` - Number of results (default: 50)

**Example:**
```bash
curl "http://localhost:3000/api/firs?status=filed"
```

**Response:**
```json
[
  {
    "id": "uuid",
    "firNumber": "FIR-2024-00001",
    "incidentId": "uuid",
    "filledBy": "uuid",
    "status": "filed",
    "offences": "Robbery, Assault",
    "suspectInfo": {
      "name": "Unknown",
      "description": "Male, 30s"
    },
    "investigationNotes": "Initial investigation notes",
    "evidence": ["url1"],
    "filedAt": "2024-01-15T10:45:00Z",
    "createdAt": "2024-01-15T10:45:00Z"
  }
]
```

### File New FIR
```
POST /api/firs
```

**Request Body:**
```json
{
  "firNumber": "FIR-2024-00001",
  "incidentId": "uuid",
  "filledBy": "uuid",
  "offences": "Robbery, Assault",
  "suspectInfo": {
    "name": "Unknown",
    "description": "Tall, male, 30s"
  },
  "investigationNotes": "Investigation started"
}
```

**Response:**
```json
{
  "success": true,
  "message": "FIR filed successfully"
}
```

---

## Patrol Management

### Get All Patrol Units
```
GET /api/patrol
```

**Response:**
```json
[
  {
    "id": "uuid",
    "unitName": "Unit-01",
    "status": "available",
    "latitude": "40.7128",
    "longitude": "-74.0060",
    "assignedOfficerId": "uuid or null",
    "assignedStationId": "uuid",
    "lastUpdate": "2024-01-15T15:30:00Z",
    "createdAt": "2024-01-15T10:00:00Z",
    "updatedAt": "2024-01-15T15:30:00Z"
  }
]
```

### Create Patrol Unit
```
POST /api/patrol
```

**Request Body:**
```json
{
  "unitName": "Unit-02",
  "latitude": "40.7128",
  "longitude": "-74.0060",
  "assignedOfficerId": "uuid",
  "assignedStationId": "uuid"
}
```

### Update Patrol Location/Status
```
PUT /api/patrol
```

**Request Body:**
```json
{
  "id": "uuid",
  "latitude": "40.7150",
  "longitude": "-74.0080",
  "status": "responding"
}
```

---

## Analytics & Crime Data

### Get Crime Analytics
```
GET /api/analytics
```

**Query Parameters:**
- `days` - Number of days to retrieve (default: 7)

**Response:**
```json
{
  "heatmapData": [
    {
      "id": "uuid",
      "date": "2024-01-15T00:00:00Z",
      "latitude": "40.7128",
      "longitude": "-74.0060",
      "crimeCount": 5,
      "crimeType": "Robbery",
      "severity": "high"
    }
  ],
  "stats": [
    {
      "id": "uuid",
      "date": "2024-01-15T00:00:00Z",
      "totalIncidents": 24,
      "resolvedIncidents": 12,
      "avgResponseTime": "4.2",
      "patrolsActive": 14,
      "caseClosure": "85.00"
    }
  ],
  "period": {
    "startDate": "2024-01-08T00:00:00Z",
    "endDate": "2024-01-15T23:59:59Z"
  }
}
```

### Record Analytics Data
```
POST /api/analytics
```

**Request Body:**
```json
{
  "date": "2024-01-15",
  "latitude": "40.7128",
  "longitude": "-74.0060",
  "crimeCount": 5,
  "crimeType": "Robbery",
  "severity": "high"
}
```

---

## Maps Data

### Get All Map Data
```
GET /api/maps
```

**Query Parameters:**
- `type` - Specific data type (incidents, patrols, stations, cctv, hospitals, missing)

**Examples:**
```bash
# Get all map data
curl "http://localhost:3000/api/maps"

# Get only incidents
curl "http://localhost:3000/api/maps?type=incidents"

# Get patrol units
curl "http://localhost:3000/api/maps?type=patrols"

# Get stations
curl "http://localhost:3000/api/maps?type=stations"
```

**Response (Full):**
```json
{
  "incidents": [...],
  "patrols": [...],
  "stations": [...],
  "cctv": [...],
  "hospitals": [...],
  "missingPersons": [...]
}
```

---

## AI Chat

### Get Chat History
```
GET /api/ai/chat
```

**Query Parameters:**
- `userId` - User ID (required)
- `limit` - Number of messages (default: 20)

**Example:**
```bash
curl "http://localhost:3000/api/ai/chat?userId=uuid&limit=10"
```

**Response:**
```json
[
  {
    "id": "uuid",
    "userId": "uuid",
    "message": "How do I report a crime?",
    "response": "I can help you with crime reporting...",
    "context": {},
    "createdAt": "2024-01-15T10:30:00Z"
  }
]
```

### Send Message to AI
```
POST /api/ai/chat
```

**Request Body:**
```json
{
  "userId": "uuid",
  "message": "How do I report a missing person?",
  "context": {}
}
```

**Response:**
```json
{
  "success": true,
  "message": "For missing persons, I can help you file a report...",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

---

## Missing Persons

### Get Missing Persons
```
GET /api/missing-persons
```

**Query Parameters:**
- `isFound` - Filter by status (true/false)
- `limit` - Number of results (default: 100)

**Response:**
```json
[
  {
    "id": "uuid",
    "name": "Jane Doe",
    "age": 25,
    "description": "5'6\", brown hair, blue eyes",
    "photoUrl": "url",
    "lastSeenLocation": "Downtown Park",
    "latitude": "40.7128",
    "longitude": "-74.0060",
    "reportedBy": "uuid",
    "isFound": false,
    "createdAt": "2024-01-15T10:30:00Z",
    "updatedAt": "2024-01-15T10:30:00Z"
  }
]
```

### Report Missing Person
```
POST /api/missing-persons
```

**Request Body:**
```json
{
  "name": "Jane Doe",
  "age": 25,
  "description": "5'6\", brown hair, blue eyes",
  "photoUrl": "url",
  "lastSeenLocation": "Downtown Park",
  "latitude": "40.7128",
  "longitude": "-74.0060",
  "reportedBy": "uuid"
}
```

---

## Police Stations

### Get All Stations
```
GET /api/stations
```

**Response:**
```json
[
  {
    "id": "uuid",
    "name": "Downtown Police Station",
    "address": "123 Main St",
    "latitude": "40.7128",
    "longitude": "-74.0060",
    "phone": "555-1000",
    "capacity": 50,
    "createdAt": "2024-01-15T10:00:00Z",
    "updatedAt": "2024-01-15T10:00:00Z"
  }
]
```

### Add Police Station
```
POST /api/stations
```

**Request Body:**
```json
{
  "name": "Downtown Police Station",
  "address": "123 Main St",
  "latitude": "40.7128",
  "longitude": "-74.0060",
  "phone": "555-1000",
  "capacity": 50
}
```

---

## Officers

### Get Officers
```
GET /api/officers
```

**Query Parameters:**
- `stationId` - Filter by station
- `limit` - Number of results (default: 100)

**Response:**
```json
[
  {
    "id": "uuid",
    "userId": "uuid",
    "stationId": "uuid",
    "badge": "BADGE-001",
    "rank": "Detective",
    "specialization": "Robbery",
    "isAvailable": true,
    "createdAt": "2024-01-15T10:00:00Z",
    "updatedAt": "2024-01-15T10:00:00Z"
  }
]
```

### Add Officer
```
POST /api/officers
```

**Request Body:**
```json
{
  "userId": "uuid",
  "stationId": "uuid",
  "badge": "BADGE-001",
  "rank": "Detective",
  "specialization": "Robbery"
}
```

---

## Users

### Get Users
```
GET /api/users
```

**Query Parameters:**
- `role` - Filter by role (citizen, police_officer, admin)
- `email` - Filter by email
- `limit` - Number of results (default: 100)

**Response:**
```json
[
  {
    "id": "uuid",
    "email": "user@example.com",
    "phone": "555-0001",
    "name": "John Doe",
    "role": "citizen",
    "isAnonymous": false,
    "profileImage": "url",
    "createdAt": "2024-01-15T10:00:00Z",
    "updatedAt": "2024-01-15T10:00:00Z"
  }
]
```

### Create User
```
POST /api/users
```

**Request Body:**
```json
{
  "email": "user@example.com",
  "phone": "555-0001",
  "name": "John Doe",
  "role": "citizen",
  "isAnonymous": false,
  "profileImage": "url"
}
```

---

## CCTV Cameras

### Get CCTV Cameras
```
GET /api/cctv
```

**Query Parameters:**
- `stationId` - Filter by station
- `limit` - Number of results (default: 200)

**Response:**
```json
[
  {
    "id": "uuid",
    "name": "Downtown-Camera-01",
    "latitude": "40.7128",
    "longitude": "-74.0060",
    "address": "Main St & 5th Ave",
    "isActive": true,
    "stationId": "uuid",
    "createdAt": "2024-01-15T10:00:00Z",
    "updatedAt": "2024-01-15T10:00:00Z"
  }
]
```

### Add CCTV Camera
```
POST /api/cctv
```

**Request Body:**
```json
{
  "name": "Downtown-Camera-01",
  "latitude": "40.7128",
  "longitude": "-74.0060",
  "address": "Main St & 5th Ave",
  "stationId": "uuid"
}
```

---

## Hospitals

### Get Hospitals
```
GET /api/hospitals
```

**Query Parameters:**
- `limit` - Number of results (default: 100)

**Response:**
```json
[
  {
    "id": "uuid",
    "name": "City General Hospital",
    "address": "456 Park Ave",
    "latitude": "40.7150",
    "longitude": "-74.0080",
    "phone": "555-2000",
    "beds": 200,
    "createdAt": "2024-01-15T10:00:00Z",
    "updatedAt": "2024-01-15T10:00:00Z"
  }
]
```

### Add Hospital
```
POST /api/hospitals
```

**Request Body:**
```json
{
  "name": "City General Hospital",
  "address": "456 Park Ave",
  "latitude": "40.7150",
  "longitude": "-74.0080",
  "phone": "555-2000",
  "beds": 200
}
```

---

## Evidence Management

### Get Evidence
```
GET /api/evidence
```

**Query Parameters:**
- `firId` - Filter by FIR ID
- `limit` - Number of results (default: 100)

**Response:**
```json
[
  {
    "id": "uuid",
    "firId": "uuid",
    "type": "CCTV Footage",
    "description": "Video from downtown camera",
    "location": "Evidence Room A",
    "fileUrl": "url",
    "chain": [
      {
        "officer": "John Smith",
        "timestamp": "2024-01-15T10:45:00Z",
        "action": "Collected"
      }
    ],
    "createdAt": "2024-01-15T10:45:00Z",
    "updatedAt": "2024-01-15T10:45:00Z"
  }
]
```

### Record Evidence
```
POST /api/evidence
```

**Request Body:**
```json
{
  "firId": "uuid",
  "type": "CCTV Footage",
  "description": "Video from downtown camera",
  "location": "Evidence Room A",
  "fileUrl": "url",
  "chain": []
}
```

---

## Error Codes

| Code | Message | Description |
|------|---------|-------------|
| 400 | Bad Request | Missing required parameters |
| 404 | Not Found | Resource not found |
| 500 | Server Error | Internal server error |

## Rate Limiting

Currently no rate limiting is implemented. For production, add:
- IP-based rate limiting (10 requests/second)
- User-based rate limiting (100 requests/minute)
- Use packages like `express-rate-limit`

## CORS

Currently CORS is open. For production, restrict to:
```javascript
{
  origin: process.env.ALLOWED_ORIGINS,
  credentials: true
}
```

---

**Last Updated:** January 2024
**API Version:** 1.0.0
