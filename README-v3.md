# CodeMafia 🕵️‍♂️💻

Welcome to **CodeMafia**, a high-performance, server-authoritative multiplayer collaborative debugging and social deduction platform. 

This repository houses a secure, scalable, and cheat-resistant platform where developers collaborate to repair broken Python code in real-time, while trying to deduce who among them is the **Impostor** secretly sabotaging their efforts.

---

## 🚀 Architectural Vision: "Server Decides, Client Renders"

Unlike traditional collaborative code editors that rely on peer-to-peer syncing (like Yjs/CRDTs) where any player can tamper with the shared state via browser developer tools, CodeMafia utilizes a strict **server-authoritative model**. 

* **The Server Owns:** Player identities, room partitions, lobbies, canonical code state, role distribution, game phases, emergency debriefs, voting tallies, and match victory conditions.
* **The Client Owns:** UI rendering, keyboard inputs, and secure local execution.

---

## 🛠️ Tech Stack

* **Backend:** Python 3.12, FastAPI (high-performance modular monolith)
* **Real-Time Networking:** WebSockets (low-latency, bidirectional JSON event payloads)
* **Frontend:** HTML5, CSS3, Vanilla ES6 JavaScript (zero React/framework overhead)
* **Code Editor:** Monaco Editor (the core engine behind VS Code)
* **Client-Side Python Engine:** Pyodide (Python compiled to WebAssembly) running inside isolated background Web Worker threads
* **Security & Concurrency:** Multi-tenant in-memory room isolation, client-side Wasm sandbox, background Web Worker thread separation, and zero-leakage role distribution

---

## 📈 Current Development Progress (Phases 1–5 Completed)

We have systematically executed the first five phases of our production roadmap, creating a fully playable multiplayer social deduction game.

### Phase 1: Local Editor Sandbox (Completed)
* **Monaco Editor Integration:** Embedded a rich code editor with syntax highlighting, auto-indentation, and a professional dark mode (`vs-dark`) layout.
* **Wasm Python Execution:** Integrated **Pyodide** to run user-submitted code directly inside the browser using WebAssembly. This establishes a **"Zero-RCE" (Remote Code Execution) posture**—malicious scripts run sandboxed in the user's tab and can never compromise the server.
* **Isolated Web Worker Threads:** Moved heavy compilation and execution tasks to a background browser worker (`pyodide.worker.js`). If a user accidentally triggers an infinite loop (e.g., `while True: pass`), the main thread stays **100% responsive**, preventing browser tab freezes.

### Phase 2: FastAPI WebSocket Room Infrastructure (Completed)
* **Lobby Isolation & Partitioning:** Programmed dynamic `GameRoom` partitions in FastAPI memory. Activity in Room A has zero performance or data overlap with Room B.
* **Automatic Host Assignment:** The first player to connect to an empty room is instantly granted administrative privileges (the Room Host).
* **Self-Healing Host Re-election:** If the Host disconnects, the FastAPI backend instantly detects the closed socket, re-evaluates the active lobby roster, nominates the next active player as the Host, and broadcasts the updated status to all clients.
* **Sanitized Unique Usernames:** Prevents connection collisions. If "Alice" is in a room and another player tries to join as "Alice", the server automatically appends a suffix (e.g., "Alice (1)") to protect state integrity.

### Phase 3: Simple Debounced Collaborative Sync (Completed)
* **150ms Keyboard Debouncer:** Clients queue and buffer edits as they type, sending updates to the server *only* after a 150ms pause in typing. This reduces network packet volume by over **90%** compared to character-by-character live sharing.
* **Echo-Free Broadcasting:** When a player updates code, the server registers it and broadcasts the change to everyone in the room **except** the typing player. This prevents cursor lag and input echo.
* **Cursor & Selection Anchoring:** Leverages Monaco's native `.executeEdits()` with `forceMoveMarkers: true` and an edit-lock mechanism. Code synchronization merges programmatically without resetting the local user's cursor position or wiping out their Monaco Undo/Redo stack.

### Phase 4: Server-Side State Machine, Secret Roles & Cyber Game HUD (Completed)
* **Authoritative Finite State Machine (FSM):** The FastAPI backend enforces server-governed room state transitions (`waiting` / Lobby ➔ `playing` / Active Debugging ➔ `waiting` / Reset).
* **Zero-Leakage Private Role Delivery:** 
  * When the match begins, the server randomly allocates 1 Impostor and designates remaining players as Developers/Citizens in server memory.
  * Secret roles are transmitted **individually and privately** over isolated WebSocket tunnels (`type: "role_reveal"`). Roles are never sent in public lobby broadcasts, making it impossible to detect the Impostor via browser dev tools or network packet inspection.
* **Cinematic Role Reveal Modal:** A full-screen sci-fi overlay visually reveals the player's identity and primary directives upon match start (pulsing crimson-red theme with sabotage directives for the Impostor; glowing cyber-cyan theme with collaborative debugging tasks for the Developer).
* **Interactive Cyberpunk HUD & Match Controls:**
  * **Room Pill with 1-Click Clipboard Copy:** Instant sharing of Room IDs across browser windows.
  * **Authoritative Countdown Clock:** Synchronized 5-minute countdown (`⏱️ 05:00`) that triggers upon game start and shifts to alert status in the final 60 seconds.
  * **Host Administrative Controls:** Dedicated `START MATCH` and `END MATCH` (Lobby Reset) workflows strictly guarded by server-side host authorization checks.
  * **Personalized Roster Badges:** Displays player cards, host crowns (👑), and individual role badges visible exclusively to the authenticated player.

### Phase 5: Interruptive Meetings, Chat, Voting & Win Conditions (Completed)
* **Panic Button ("🚨 EMERGENCY"):** Living players can convene an Emergency Meeting during active coding, shifting the room phase from `playing` to `meeting`.
* **Editor Lockdown:** Dynamically sets Monaco to `readOnly: true` during debriefs, preventing stealthy tampering or code modification during debates.
* **Encrypted Debrief Chat:** Room-scoped live messaging channel for players to accuse, interrogate, and present alibis. Messages from eliminated players are clearly badged as ghost transmissions.
* **Authoritative Server Voting & Tallying:**
  * Collects one vote per alive player (or "SKIP").
  * Tally logic handles majorities, ties, skips, and identifies whether the ejected player was the Impostor.
* **Evicted Player Lockdown:** Ejected players are permanently stripped of editing capabilities—their local editor stays locked in `readOnly: true`, and the FastAPI backend authoritatively drops any incoming edit packets from eliminated usernames.
* **Automated Match Victory & Lobby Reset:**
  * If the Impostor is ejected, the **DEVELOPERS** win.
  * If Impostors equal or outnumber alive Developers, or time expires, the **IMPOSTOR** wins.
  * Upon victory, a victory banner alerts all operatives, and the server automatically returns the room to the `waiting` (Lobby) state after 7 seconds, clearing role memory for the next round.

---

## 🗺️ Upcoming Roadmap

* **Phase 6: Persistence & CS Challenge Database:** SQLite + SQLAlchemy storage for categorized algorithm challenges, automated test assertions, and Computer Science trivia for saboteur perk unlocks.
* **Phase 7: Cybersecurity Hardening & Production Polish:** Pydantic payload validation, connection rate limiting, WebSocket heartbeat keep-alives, and visual sabotage glitches (Network Blackout, Process Freeze).

---

## 🏃‍♂️ How to Run the App Locally

Since the application is fully integrated, you can spin up the server and run multiple client tabs side-by-side to experience the complete multiplayer game loop.

### 1. Start the FastAPI Backend Server
Navigate to the root directory of your project, ensure you have Python 3.12+ installed, and run:

```bash
# Install dependencies
pip install fastapi uvicorn

# Spin up the server on port 8000
uvicorn server_main:app --reload --port 8000
```
*Verify the backend is active by opening `http://localhost:8000/` in your browser. You will see an online status confirmation payload.*

### 2. Start the Frontend Development Server
Open a new terminal window, navigate to your frontend directory, and run:

```bash
cd frontend

# Install package dependencies
npm install

# Run the local Vite dev server
npm run dev
```
*Open the provided Vite URL (typically `http://localhost:5173/`) in your browser.*

### 3. Test Multiplayer Game Loop Side-by-Side
1. Open **Tab A** (Normal window) and join Room `game-101` as **Alice**. Notice that Alice receives the Host crown (👑) and the `START MATCH` button.
2. Click the **Room Code chip** in the header to copy `game-101` to your clipboard.
3. Open **Tab B** (Incognito window) and join Room `game-101` as **Bob**. Alice and Bob will appear dynamically in each other's active roster.
4. In Alice's window, click **`START MATCH`**:
   * The server shifts state to `playing` and starts the 5-minute match clock.
   * Both tabs trigger the full-screen cinematic Role Reveal: one player receives the secret **Impostor** briefing, while the other receives the **Developer** briefing.
5. In either window, click **`🚨 EMERGENCY`**:
   * Both screens freeze the editor and pop up the full-screen **Emergency Debrief Overlay**.
   * Test typing in Monaco—notice editing is locked.
   * Chat between operatives using the real-time transmission box.
   * Cast a vote to eject a suspect.
6. Observe the server's authoritative verdict banner, automated win condition evaluation, and seamless 7-second return to the lobby!
