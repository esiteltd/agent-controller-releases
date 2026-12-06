# Agent Controller releases

Public download and auto-update channel for the eSITE Queue System doctor app
(Agent Controller). No source code lives here; the app is built in a private
repository and each release is published here by its CI.

- **Download:** [latest release](../../releases/latest) → `Agent.Controller_<version>_x64-setup.exe`
- **Auto-update:** installed apps read
  `https://github.com/esiteltd/agent-controller-releases/releases/latest/download/latest.json`
  and install newer versions after checking their signature against the
  public key built into the app. Unsigned or tampered files are refused.
- Pre-releases (`vX.Y.Z-rcN`) are for testing and are never offered as updates.
