# CricketLive - Live Cricket Scores & Match Updates

## 1. Project Overview

- **Project Name:** CricketLive
- **Type:** Single-page cricket score tracking website (HTML/CSS/JS)
- **Core Functionality:** A real-time cricket score tracking website displaying live match scores, schedules, standings, and cricket news with original modern design
- **Target Users:** Cricket fans who want to follow live scores, match schedules, and cricket news

---

## 2. UI/UX Specification

### Layout Structure

**Header Section**
- Logo (left): "CricketLive" with cricket ball icon
- Navigation (center): Live Scores, Schedule, Standings, News
- Search icon and dark mode toggle (right)
- Sticky on scroll with backdrop blur

**Hero Section**
- Featured live match with large score display
- Team logos, scores, overs, and wicket info
- "Watch Live" CTA button

**Main Content Area**
- Left sidebar (20%): Upcoming matches list
- Center content (55%): Live matches and recent results
- Right sidebar (25%): News headlines and player spotlight

**Footer**
- Quick links, social icons, copyright

### Responsive Breakpoints
- Desktop: 1200px+ (3-column layout)
- Tablet: 768px-1199px (2-column, hide sidebar)
- Mobile: <768px (single column, hamburger menu)

### Visual Design

**Color Palette**
- Primary: `#1a1a2e` (Dark navy - main background)
- Secondary: `#16213e` (Deep blue - cards)
- Accent: `#e94560` (Vibrant red - highlights, live indicator)
- Success: `#00d26a` (Green - boundaries, sixes)
- Warning: `#ffc107` (Amber - wickets)
- Text Primary: `#ffffff`
- Text Secondary: `#a0a0a0`
- Card Background: `#0f3460`

**Typography**
- Font Family: "Poppins" (headings), "Roboto" (body)
- Logo: 28px bold
- Nav: 16px medium
- Match Title: 18px semi-bold
- Score Display: 32px bold
- Body: 14px regular
- Small: 12px

**Spacing System**
- Section padding: 40px
- Card padding: 20px
- Component gap: 16px
- Border radius: 12px (cards), 8px (buttons)

**Visual Effects**
- Cards: subtle gradient overlay, box-shadow
- Live indicator: pulsing red dot animation
- Score updates: fade-in animation
- Hover states: scale(1.02) with transition
- Glass morphism on header: backdrop-filter: blur(10px)

### Components

**Match Card Component**
- Team names with logos
- Score display (runs/wickets/overs)
- Status badge (Live/Completed/Upcoming)
- Tournament name
- Hover: elevation increase

**Scoreboard Component**
- Batting: Batsman name, runs, balls, fours, sixes, strike rate
- Bowling: Bowler name, overs, maidens, runs, wickets, economy

**Navigation**
- Active state: accent color underline
- Hover: text color change to accent

**Status Badges**
- Live: Red background with pulse animation
- Completed: Green background
- Upcoming: Blue background

---

## 3. Functionality Specification

### Core Features

1. **Live Match Display**
   - Show 3-4 live matches with real-time updates
   - Display team names, logos, current score
   - Show overs, runs/wickets, run rate
   - Live indicator with animation

2. **Upcoming Matches**
   - List of scheduled matches
   - Show teams, date/time, venue
   - Countdown to match start

3. **Match Results**
   - Recent completed matches
   - Final scores, winner display

4. **Scoreboard View**
   - Expandable match card showing:
   - Batting scoreboard (batsmen, runs, balls, 4s, 6s)
   - Bowling scoreboard (bowlers, overs, wickets)

5. **News Section**
   - Cricket news headlines
   - Featured article with image

6. **Standings/Points Table**
   - Tournament standings
   - Teams, matches, points, NRR

### User Interactions
- Click match card to expand details
- Hover effects on all interactive elements
- Smooth scroll navigation
- Tab switching for different sections

### Data Handling
- Static mock data for demonstration
- JavaScript objects for match data
- Dynamic rendering of scorecards

---

## 4. Acceptance Criteria

1. ✅ Page loads without errors
2. ✅ All match data displays correctly
3. ✅ Live matches show pulsing indicator
4. ✅ Responsive on mobile/tablet/desktop
5. ✅ All hover states work
6. ✅ Animations are smooth
7. ✅ Color scheme matches specification
8. ✅ Navigation works correctly
9. ✅ Scoreboard expandable functionality
10. ✅ No console errors