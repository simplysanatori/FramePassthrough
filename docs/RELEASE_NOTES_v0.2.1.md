# FramePassthrough 0.2.1

### Fix

- The gestures work in Home again on SteamOS beta 20261201. A SteamVR session there can stop updating the setting I used to see passthrough in Home, so the gestures never turned on. Home now also goes by XRService's room view mode, whichever changed last.

## Install

**By hand.** Download `framepassthrough-0.2.1-linux-arm64.tar.gz`, unpack it into a folder and run `./install.sh` from it. It updates 0.2.0 in place.

## Reporting problems

Open an issue with what you did, what happened, and `application.log` from `~/.config/frame-passthrough-shortcuts`.
