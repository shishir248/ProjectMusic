
# 🎧 Music Streaming + Social Media App — Project Plan

## 🧠 Vision
A music streaming app powered by Spotify SDKs, enriched with social features like friend connections, shared playlists, live spectating, and open playlist collaboration.

---

## 📦 Tech Stack Overview

### Frontend
- **Mobile App**: Swift + SwiftUI
- **Optional Web App**: React.js + TypeScript

### Backend
- **Primary Language**: Go (Gin/Fiber)
- **AI Services**: Python (FastAPI)
- **Database**: PostgreSQL
- **Cache**: Redis
- **Real-time**: WebSockets (Go or Node.js)
- **Event Streaming (Optional)**: Kafka

### DevOps
- Docker, GitHub Actions, AWS (EC2 + RDS), Prometheus, Grafana

---

## 🚀 MVP Features

### ✅ Core Music Features
- [ ] Spotify OAuth login
- [ ] Play/pause/skip/seek using Spotify SDK
- [ ] Display current track metadata
- [ ] Queue management

### 🧑‍🤝‍🧑 Social Features
- [ ] Friend system (add/remove, view profile)
- [ ] Spectator mode (sync playback with friend)
- [ ] Shared playlists (collaborative editing)
- [ ] Open playlists (submission + approval workflow)
- [ ] Activity feed (recent plays, playlist edits)

### 🧠 AI Features (Phase 2)
- [ ] Smart playlist generator (based on mood, genre, etc.)
- [ ] Friend-based music recommendations
- [ ] AI radio (continuous personalized stream)

---

## 🧱 Architecture Modules

### 1. **Auth Service**
- Spotify OAuth
- JWT token generation
- Role-based access control

### 2. **User Service**
- Profile management
- Friend connections
- Listening status

### 3. **Playlist Service**
- Create/edit/delete playlists
- Shared and open playlist logic
- Submission approval system

### 4. **Playback Service**
- Spotify SDK integration
- Playback sync for spectator mode
- Queue management

### 5. **Activity Service**
- Event logging (playlist edits, song plays)
- Feed generation
- Kafka integration (optional)

### 6. **AI Service**
- Python microservice
- ML models for recommendations
- Playlist generation from prompts

---

## 📅 Timeline & Milestones

### 🗓️ Month 1: Foundation
- [ ] Set up GitHub repo and CI/CD
- [ ] Build SwiftUI app skeleton
- [ ] Implement Spotify login
- [ ] Set up Go backend with PostgreSQL

### 🗓️ Month 2: Core Features
- [ ] Playback integration
- [ ] Friend system
- [ ] Playlist creation and sharing
- [ ] Redis caching

### 🗓️ Month 3: Social Expansion
- [ ] Spectator mode
- [ ] Open playlist workflow
- [ ] Activity feed
- [ ] WebSockets for real-time sync

### 🗓️ Month 4: AI & DevOps
- [ ] AI playlist generator (Python)
- [ ] Kafka event streaming (optional)
- [ ] Monitoring with Prometheus + Grafana
- [ ] Dockerize services

---

## 📚 Learning Goals

| Topic         | Goal                                  | Status |
|---------------|----------------------------------------|--------|
| Redis         | Use for caching playback state         | ☐      |
| Kafka         | Implement activity feed event stream   | ☐      |
| DevOps        | CI/CD, Docker, Monitoring              | ☐      |
| SwiftUI       | Build reactive UI                      | ☐      |
| Go            | Backend services and WebSockets        | ☐      |
| Python ML     | AI playlist generator                  | ☐      |

---

## 🧪 Testing Plan
- Unit tests for backend services
- Integration tests for Spotify SDK
- UI tests for Swift app
- Load testing for real-time features

---

## 📈 Future Enhancements
- Push notifications
- Chat/comments on playlists
- Spotify group sessions
- Web app for broader access
