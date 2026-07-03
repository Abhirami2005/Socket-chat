# Real-Time Chat Application

A polished, modern full-stack real-time chat application built using **Node.js**, **Express**, **Socket.IO**, and **React** with **Tailwind CSS** and **Framer Motion**.

---

## 🚀 Features

1. **Seamless Lobby Entrance**: Securely pick a username with automatic duplication checking.
2. **Instant Communication**: Send and receive chat messages with sub-millisecond real-time delivery.
3. **Presence System**: See who is currently online in the active sidebar.
4. **Interactive Notifications**: System alerts tell the room when a user joins or leaves.
5. **Modern Aesthetic**: Pristine responsive layout, high-contrast visual styling, and custom fluid animations.

---

## 📦 Setup and Running

Follow these simple steps to run the application locally:

### 1. Install Dependencies
Run the standard command to download all backend and frontend dependencies:
```bash
npm install
```

### 2. Run the Development Server
Start the Express server with Vite in development mode:
```bash
npm run dev
```
The application will automatically bind to port `3000`. Open your browser and navigate to:
**[http://localhost:3000](http://localhost:3000)**

### 3. Build for Production
To bundle the frontend assets and compile the TypeScript backend for optimal production deployment:
```bash
npm run build
```

### 4. Start Production Server
Launch the compiled production bundle:
```bash
npm start
```

---

## 📡 How Socket.IO Enables Real-Time Communication

Traditional web apps rely on **HTTP polling** or request-response cycles, where the client must repeatedly ask the server if new data is available. This introduces delay and unnecessary network overhead.

**Socket.IO** utilizes **WebSockets**, establishing a single persistent, bi-directional TCP connection between the client and the server. This persistent channel allows:
- **Low-Latency Push**: The server can push data to any or all connected clients immediately when an event occurs, without waiting for the clients to ask.
- **Bi-Directional Events**: Both client and server can trigger custom, structured JSON payloads directly.
- **Graceful Fallbacks**: If a user's firewall or browser doesn't fully support WebSockets, Socket.IO seamlessly falls back to HTTP long-polling, ensuring 100% connectivity.

---

## 🔄 Event Flow Explanation

Our application utilizes a structured flow of real-time events to handle user presence and messaging:

### 1. Connection Phase (`connection`)
- When a user opens the app, the Socket.IO client establishes a WebSocket connection.
- The server logs a new connection and allocates a unique `socket.id`.
- The user is placed in a "pre-join lobby" until they submit a username.

### 2. Joining Phase (`join`)
- **Client Emits `join`**: The client triggers `join` with the chosen `username`.
- **Server Validates & Reconciles**:
  - Checks if the name is empty or already taken by another active socket ID (case-insensitive).
  - Returns an acknowledgement callback indicating success or failure.
- **Server Updates State & Broadcasts**:
  - Adds the mapping `socket.id -> username` to the active users map.
  - Broadcasts `user-joined` to notify others.
  - Broadcasts `user-list` with the complete list of active usernames to refresh sidebar displays.

### 3. Messaging Phase (`message`)
- **Client Emits `message`**: When a message is sent, the client triggers `message` with the trimmed string.
- **Server Broadcasts**:
  - Checks if the user is authenticated (mapping exists).
  - Prepares a message object containing: unique ID, sender name, message body, and UTC timestamp.
  - Broadcasts `message` to all connected clients (including the sender), causing it to append instantly to the stream.

### 4. Disconnect Phase (`disconnect`)
- **Socket Disconnection**: When a user closes the window or clicks "Leave", the socket drops.
- **Server Cleans Up**:
  - Detects the disconnect, retrieves the associated `username`, and removes the mapping.
  - Broadcasts `user-left` to inform the remaining room.
  - Broadcasts an updated `user-list` to update sidebars in real time.

---

## 🛠️ Challenges Handled

- **Duplication & Clean States**: Handled duplicate username rejection on the server through a case-insensitive lookup in an in-memory active user map.
- **Self-Healing Reconnection**: Built auto-rejoin listeners on the client side. If the connection drops and reconnects, the client automatically requests a session rejoin using the active username.
- **Express / Vite Middleware Integration**: Mounted the custom Express server seamlessly with Vite's dev middleware so both local development and production bundles work together on the exact same port (3000) with no routing conflict.
