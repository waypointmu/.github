<p align="center">
  <img src="logo.png" width="120" alt="WaypointMU Relay Beacon logo">
</p>

# WaypointMU

**Keep your session. Take it anywhere.**

WaypointMU is a MU\* client that feels like TinyFugue and runs like it belongs in 2027. Use it in your terminal, in a desktop window, or on a server that stays connected when you don't.

- **[wpmu](https://github.com/waypointmu/wpmu)**: a terminal client with a TinyFugue feel and 24-bit color.
- **[WaypointMU Client](https://github.com/waypointmu/waypointmu-client)**: a desktop app that connects to a relay or to a local session.
- **Relay mode**: run `wpmu --headless` in tmux or screen on a server. Your connections stay up, and any device can attach. Detach and reattach as often as you like.

**Scripting in three languages.** TinyFugue, Lua 5.1 with Mudlet package support, and JavaScript, all on one shared API. Scripts behave the same in the terminal and the desktop app.

**Modern protocols.** GMCP, MSDP, MSSP, MCCP2, MXP, Pueblo, and TLS, with clickable links and game-driven screens through CMCP 0.2.

**Coming soon: a package IDE.** Write, test, and build packages for the WaypointMU client in one place.

**Safe by default.** Scripts and packages run in a sandbox. Anything beyond it asks first. Packages are signed and checked before install, via the [package registry](https://github.com/waypointmu/waypointmu-packages).

**Download:** macOS, Linux, and Windows, from [waypointmu.net](https://waypointmu.net) and the [releases page](https://github.com/waypointmu/wpmu/releases).

Engine: [waypointmu](https://github.com/waypointmu/waypointmu).
