# SPC Palaro App

**SPC Palaro** is a web application designed to manage and track school events during the SPC Palaro. It allows administrators to organize sports competitions and cultural night contests, manage participants, judges, facilitators, and display real-time results to the public.

---

## Features

### User Roles

The app has four roles, each with distinct permissions:

**Admin**

- Add and manage colleges and participants.
- Create sports competitions and cultural night contests.
- Assign facilitators for sports events and tabulators for cultural night.
- Define scoring and points system for both sports and cultural events.
- Add judges and set judging criteria for cultural contests.
- Monitor and tally scores for both sports and cultural events.
- Configure real-time public results display.

**Facilitator (Sports only)**

- Update match results.
- Record which team won or is currently competing.
- Manage scores and progress of each sports competition bracket.

**Judge (Cultural Night only)**

- Score participants based on assigned criteria.
- Automatically view the current active competition in real-time.
- Submit scores directly to the system.

**Tabulator (Cultural Night only)**

- Control the real-time competition panel.
- Switch the running competition so judges’ views update automatically.
- Tally scores per competition and update live leaderboard.

---

### Sports Section

- Admin can create sports competitions and define match brackets.
- Admin assigns facilitators for each sport.
- Facilitators update:
  - Match results
  - Who won
  - Who is currently competing
- Points are automatically calculated per event and contribute to overall standings.

**Public View Shows:**

- Recent fights
- Winners
- Current matches

---

### Cultural Night Section

- Admin creates multiple contests (e.g., singing, dancing, etc.).
- Defines judging criteria with percentages for scoring.
- Adds judges who evaluate performances across competitions.
- Tabulator manages the real-time panel, switching the current active competition automatically.
- Scores are tallied per competition, winners are determined, and points contribute to overall standings.

**Live Leaderboard Shows:**

- Ongoing results to the public

---

### Points System

- Admin configures points awarded for different placements (1st, 2nd, 3rd, etc.).
- Scores from sports and cultural events are combined to determine overall winners.
- Real-time leaderboard highlights top-performing colleges.

---

### Real-Time Features

- Live updates for ongoing sports matches and cultural contests.
- Judges’ panels automatically switch to the current active competition.
- Public scoreboard displays recent results, current matches, and top colleges.

---

### Technology Stack

- **Frontend:** Next.js (React framework)
- **Backend & Database:** Self-hosted Supabase (PostgreSQL + Realtime)
- **Hosting:** Self-hosted on SPC servers
- **Realtime Updates:** Supabase Realtime
- **Authentication & Roles:** Managed via Supabase Auth
- **Deployment:** Next.js server deployed on SPC server, connects to local Supabase instance
