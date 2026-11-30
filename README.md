# RemoteDroid

View and control your phone from a browser on the same Wi-Fi.

- **Video**: WebRTC (screen is a video track). **Input**: WebRTC data channel `ctl`.
- **Signalling**: WebSocket on the same port (8088) that serves the web page; PIN-authenticated.

## Browser interface
The web client is built for full-screen use, similar to Chrome Remote Desktop. After you enter
the PIN, the phone screen fills the whole browser window (letterboxed to keep its aspect ratio)
and the browser goes full screen if it allows it.

All controls live behind a single **floating button**:

- **Move it**: drag it up or down; it snaps to the left or right edge and remembers its position.
  It fades when idle and wakes when the mouse moves near the edge.
- **Expand it**: click to open the control panel, click again (or press `Esc`, or click the video) to close.
- **Panel contents**:
  - *Navigation*: Back, Home, Recents
  - *System*: Notifications, Quick settings, Screenshot, Wake, Lock
  - *Send text to phone*: type in the field and press Enter or Send
  - *Session*: Full screen toggle, Disconnect

When the phone locks, a banner with a **Resume capture** button appears over the video.

### Direct input
- Click / tap = tap, hold for 0.5 s = long press, click-drag = swipe
- Mouse wheel = scroll
- Right-click or `Esc` (panel closed) = Back
- Typing, Backspace, Enter and pasted text go straight to the focused field on the phone

Taps are mapped to the actual picture area, so clicking the black letterbox bars does nothing.

## Staying alive when the phone locks
Android ends every screen-capture (MediaProjection) session when the device locks, and a
token can't be reused. RemoteDroid therefore separates the two:

- The **server** (HTTP, signalling, WebRTC, CPU + Wi-Fi wake locks, foreground notification)
  keeps running until you press Stop. Browsers stay connected.
- The **capture** pauses on lock. On unlock the app asks for a new capture approval
  (also available from the notification, the app, or the "Resume capture" button in the browser).
  Video resumes in the same browser tab without reconnecting.
- Connecting from a browser wakes the phone screen if it is off.

Setup: enable the Accessibility service, allow background running (battery), then Start sharing.
Keeping the phone plugged in avoids Doze.
