# Store, Promotion & Receipt Backend Module
This is my individual implementation extracted from the capstone group project.

## Scope of my work
- Nearest store lookup API
- JSON fallback data for offline support
- Promotion / offer logic
- Receipt related backend logic

Files involved:
- `server.js`
- `storage.js`
- JSON datasets inside `data/`

> Note: This was a team project. Other logic in the source code belongs to teammates. The code was merged into the main repository by another team member.

## Run
```bash
npm install
node src/server.js
```

# Kokkola Retail Store Backend (Personal Contribution)
> This is my personal backend implementation for the Capstone‑1 Software Factory group project at Centria University of Applied Sciences (Jan‑Apr 2026).
> Full group project: multi‑cultural 5‑member team, Kokkola Retail Grocery Mobile App (Expo‑React‑Native frontend + Node.js/Express backend + MongoDB Atlas).

## My Responsibility
I developed the complete store‑location subsystem:
1. Design MongoDB data‑schema for stores: address, opening hours, contact info, in‑store promotions.
2. Build RESTful API endpoints: `/api/stores`, `/api/stores/nearest` for geolocation‑driven nearest‑store distance calculation & sorting.
3. Implemented local‑JSON fallback logic: demo still works when cloud MongoDB Atlas connection fails.
4. Define API JSON contract, coordinate data format with two frontend teammates.
5. Debug cross‑device network compatibility: emulator, real physical mobile device, LAN and tunnel network access.

## Tech Stack
Node.js | Express.js | MongoDB Atlas | Mongoose | REST‑API | Git

## Notes
- Original group repository: https://github.com/nobodyhao-code/my-shopping-list
- User‑authentication, shopping‑list modules are implemented by other team‑members and not included in this repository.
- This module is part of the larger Capstone group deliverable; full group final report & timesheet are stored on Centria university internal learning platform.
