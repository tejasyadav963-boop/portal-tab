# PortalTab (2-Window Edition) — Cross-Window Physics Handoff

Two-window physics sandbox built strictly in **vanilla HTML, CSS, and JavaScript** using the `BroadcastChannel` API, `requestAnimationFrame` delta-time physics, and window geometry APIs.

**Live Demo:** https://tejasyadav963-boop.github.io/portal-tab/

## Features
- **Checkpoint 1 — Physics & Peer Discovery:** Glowing orb rendered on HTML5 `<canvas>` with delta-time motion, viewport wall bounces, click-and-flick launching, automatic `BroadcastChannel` peer discovery, and a compact HUD showing Window ID and connection status.
- **Checkpoint 2 — Horizontal Portal Handoff & Heartbeat:** Placing two browser windows side-by-side lights up the shared portal edge with a cyan glow, seamlessly transfers the orb preserving vertical screen position, velocity, and angle, and reverts the edge to a solid wall within ~1.2 seconds (`PEER_TIMEOUT = 1200`) when a peer window closes.

## README Questions

### Question 1: Exact values sent over `BroadcastChannel` & vertical offset alignment
When the ball crosses a portal edge, the sending window posts a `handoff` message containing:
- `type: "handoff"`
- `targetId` (the neighboring window's `myId`)
- `entrySide` (`"left"` or `"right"`)
- `screenY` (`my.y + ball.y`, where `my = getWindowBounds(myId)` and `my.y = window.screenY + (window.outerHeight - window.innerHeight)`)
- `vx` and `vy` (velocity vector)

If **Window B** is placed slightly lower than **Window A** on the monitor, Window B's `my.y` is larger. In the `channel` message listener, Window B converts the shared desktop coordinate back to its own local canvas coordinate with:
```js
const localY = Math.max(BALL_RADIUS, Math.min(canvas.height - BALL_RADIUS, msg.screenY - my.y));
