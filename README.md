# Restaurant Reservations Manager

Visual restaurant reservation management with Google Calendar integration and N8N backend.

## Features

- **Google Calendar sync** — imports reservations automatically via N8N
- **Visual floor plan** — 2 floors with booths and square tables
- **Auto-allocation** — smart table assignment based on party size
- **Drag & drop** — drag reservation cards onto tables to assign
- **Editable layout** — add, remove, move, and resize tables in Edit Mode
- **Offline support** — works locally via localStorage, syncs when connected

## Setup

### 1. Enable GitHub Pages

1. Go to **Settings → Pages** in this repository
2. Source: **Deploy from a branch**
3. Branch: **main**, folder: **/ (root)**
4. Save — site will be live at `https://arakov94.github.io/restaurant-reservations/`

### 2. Import N8N Workflow

1. Download `n8n-workflow.json` from this repo
2. In your N8N instance, go to **Workflows → Import from File**
3. Select the downloaded JSON

### 3. Configure Google Calendar

1. In N8N → **Credentials** → Add **Google Calendar OAuth2 API**
2. Complete the OAuth2 authorization flow
3. Open the imported workflow
4. In the **"Google Calendar — Get Events"** node, select your calendar
5. Update the credential reference

### 4. Update Frontend Config

In `script.js`, verify the `CONFIG` object matches your N8N instance:

```javascript
const CONFIG = {
    N8N_BASE_URL: 'https://n8n.simeontsvetanovn8nworkflows.site',
    ENDPOINTS: {
        reservations: '/webhook/restaurant-reservations'
    }
};
```

### 5. Activate Workflow

In N8N, toggle the workflow to **Active** so webhooks respond.

## Architecture

```
┌───────────────────┐     ┌─────────────────┐     ┌──────────────────┐
│  GitHub Pages     │────▶│      N8N        │────▶│ Google Calendar  │
│  (Frontend)       │◀────│   (Webhooks)    │◀────│  (Data Source)   │
└───────────────────┘     └─────────────────┘     └──────────────────┘
```

## Restaurant Layout

- **2 floors**, each with:
  - 6 private booths (Сепарета) — up to 5 guests each
  - 9 square tables — 4 guests each (customizable)
- Full drag-and-drop layout editing in Edit Mode
- Double-click a table in Edit Mode to change its label and capacity

## Google Calendar Format

The system parses reservations from calendar events:

| Calendar Field | Extracted Data |
|---|---|
| **Title** | Customer name + guest count (e.g., "Иванов - 4 гости") |
| **Start time** | Reservation time |
| **Description** | Phone number, notes |

Supported patterns for guest count:
- `4 гости`, `4 човека`, `4 души`
- `4x`, `4 people`, `4 pax`
- `брой: 4`, `за 4`
