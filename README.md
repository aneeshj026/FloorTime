# FloorTime

**A speaker timer for meetings, panels and conferences, built by AJ.**

Keep a meeting slide on screen while the chair gives each speaker a different amount of time. The operator controls the countdown from a separate browser window or phone. The audience sees the slide and, when you choose, the timer.

[Open the presentation](https://aneeshj026.github.io/FloorTime/presentation.html) · [Open the remote](https://aneeshj026.github.io/FloorTime/)

## Run a meeting

1. Open the presentation on the laptop connected to the audience display. Press **I** to choose a PNG, JPEG or WebP, or leave the white background in place.
2. Open the remote on a phone or in a second browser window. Enter the six-digit code shown on the presentation and select **Connect**. The code disappears once paired.
3. Choose **Reset 2m**, **Reset 5m** or **Reset 10m**. A reset pauses the clock. Select **Show / Hide** to reveal it, then **Start**.
4. Add or subtract a minute as needed. The clock turns red at 30 seconds and counts into overtime with a minus sign. Hiding it leaves the countdown running.

For two windows on one laptop, extend the desktop to the projector. Mirroring can expose the remote to the audience. Test the connection before the meeting.

## Presentation shortcuts

| Key | Action |
| --- | --- |
| F | Enter or leave fullscreen |
| I | Open or close the background picker |
| R | Reveal or hide the room code |
| T, Space or either horizontal arrow | Show or hide the clock |

## How it works

The laptop keeps the finish time and sends the current state to the remote. If the remote disconnects, the laptop keeps counting. A refresh in the same tab restores the timer and room from session storage when available. Closing the tab may end the session.

The two HTML pages use [PeerJS](https://peerjs.com/) to establish a WebRTC data channel. PeerJS Cloud handles signalling. A TURN relay may carry encrypted traffic when a direct connection fails. Internet access is needed for pairing, even on one laptop. GitHub Pages serves the application files.

## Disclaimer

FloorTime is a personal project by AJ. It does not represent any employer or institution, and no institutional endorsement is implied.

FloorTime is provided free of charge, as is and without warranty under the [MIT licence](LICENSE). Timing accuracy, availability and uninterrupted connectivity are not guaranteed. Use it for ordinary meetings and presentations. Do not rely on it for safety-critical or mission-critical decisions. If a missed cue would matter, keep a backup timer.

Before use, decide whether FloorTime suits your event and complies with applicable laws and your organisation’s policies on external services and data handling.

## Privacy and troubleshooting

- FloorTime accepts one active remote. Close any previous controller, wait 20 seconds and press **R** to check the room code before reconnecting. Keep the code private. It is a pairing aid, not strong authentication.
- If the pages load but pairing stalls, the network may restrict WebRTC or signalling. Test both devices on an approved network. A successful same-laptop test does not guarantee phone connectivity.
- The app reads your slide locally. It does not send the image to the remote or upload it to the repository. The browser may retain it in local storage. On a shared computer, press **I** and choose **White background** when finished.
- The remote stores the last room code locally and offers it for 12 hours. The stored record may remain after that period. Clear site data on shared devices after use.
- GitHub Pages serves the files. PeerJS Cloud helps connect the devices and can see the room identifier and network addresses. Connection services may also see IP addresses and traffic timing. The encrypted WebRTC channel carries timer commands and status updates.

## Run from source

Clone this repository and run the following in its root directory with Python 3 installed.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [the remote](http://localhost:8000/) and [the presentation](http://localhost:8000/presentation.html) in separate tabs on that computer. No build step or package installation is required. For use on separate devices, serve the files over HTTPS.

## Development

AJ conceived, designed and developed FloorTime with assistance from generative AI tools for coding, debugging and documentation.

## Credits and licence

FloorTime by [AJ](https://github.com/aneeshj026) is released under the [MIT licence](LICENSE). The bundled [PeerJS 1.5.5](peer.js) library includes its own MIT licence and copyright notice for Michelle Bu and Eric Zhang.
