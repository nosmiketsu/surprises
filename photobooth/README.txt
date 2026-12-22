OUR LITTLE PHOTOBOOTH — Surprise 2

FILES
- index.html: single-page photobooth app.
- Upload this folder as: surprises/our-little-photobooth/index.html
  (or rename the folder to match your preferred URL).

GITHUB PAGES URL
https://nosmiketsu.github.io/surprises/our-little-photobooth/

HOW TO USE
1. Both people open the same HTTPS page.
2. One person selects "Create a room" and shares the 4-character room code.
3. The other enters their name and room code, then joins.
4. Both allow camera access.
5. When the remote camera appears, press "Take our 4-cut photo".
6. Download the generated PNG.

IMPORTANT TECHNICAL NOTES
- Uses PeerJS hosted signaling via its public cloud service and WebRTC for media.
- This is an initial prototype. Peer-to-peer connectivity may fail on restrictive networks or carrier NATs without a TURN relay. If that happens, a TURN service will be needed.
- Both users must keep the page open and use a current browser with camera permission.
- The app intentionally does not request microphone access.
- The photo is composed locally in each browser and is not uploaded by this app.
- This initial version has no account system or persistent room history.
- Use a private room code and do not share it publicly.
- For best reliability, test the deployed page from two separate devices and networks before the trip.
