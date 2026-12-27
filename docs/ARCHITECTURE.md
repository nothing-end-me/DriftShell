# DriftShell architecture

## Core
- DriftWM IPC client
- Configuration and settings
- Theme manager
- Runtime state

## Desktop
- Bar
- Dock
- Widgets
- Control center
- Notifications
- Lock screen

## Canvas
The infinite-canvas interface is optional. DriftWM remains responsible
for window placement, camera movement, zoom and canvas state.

## Integration
Use `driftwm msg --json` or the documented local IPC socket.
Never expose the IPC socket to the network.
