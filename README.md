# RLS FOOTBALL WORLD — first playable prototype

## Run on PC
1. Install Node.js 20+.
2. Extract this folder.
3. Open a terminal in this folder.
4. Run `npm install`
5. Run `npm start`
6. Open http://localhost:3000 in Chrome or Edge.

## Test with two devices on one Wi-Fi
Find the PC's local IP address. Open `http://PC-IP:3000` on both devices. Enter the same room code and choose CONNECT ONLINE.

## Play over the internet
Deploy this Node.js project to a host that supports persistent WebSocket connections. Use HTTPS/WSS and share the public URL with your friend.

## Controls
WASD / arrows move; Space pass; Enter shoot; Shift sprint; Q tackle; E skill. On touch screens use the joystick and action buttons.

## Prototype status
Includes a Three.js 3D stadium, stylised human-shaped players, ball, touch and keyboard controls, a local practice mode and a two-client WebSocket room relay. The multiplayer relay is a prototype, not a secure authoritative server. The project does not yet include full 11-v-11 rules, club career, national competitions, accounts, persistent leaderboards, anti-cheat or production-grade physics. Those are later development stages.
