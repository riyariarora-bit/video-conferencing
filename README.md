# Meetspace — Video Conferencing App

A responsive, browser-based video meeting interface with a dark theme and simple meeting controls.

## Features

- Local camera preview with permission handling
- Microphone mute and camera on/off controls
- Browser screen sharing
- In-meeting chat panel with locally rendered messages
- Raise-hand reaction, meeting timer, invite link copy, and leave/rejoin dialog
- Responsive layout for desktop and mobile

## Run locally

No build step or package installation is required. Open `index.html` in a modern browser. Camera and screen sharing require a secure context, such as `http://localhost` or HTTPS, and permission from the browser.

For a local server, from this directory run:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Note

This is a front-end prototype. The participant tiles are sample UI, and chat is local to the current browser. Multi-user calls and shared chat require a signaling service and WebRTC backend.
