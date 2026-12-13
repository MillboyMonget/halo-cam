# Halo Cam

A real-time AI camera that runs in the browser and installs as a desktop app.

**Studio mode** improves your own camera:
- Auto lighting: measures the light on your face and evens out the exposure
- Auto framing: keeps your face centred and zoomed as you move
- Skin smoothing that leaves your eyes, brows and lips sharp
- Brightness, contrast, colour and warmth controls
- Background blur, a solid colour, or your own image

**Avatar mode** puts an original animated character on screen. It follows your head movement, blinks, mouth, smile and eyebrows live.

**Your own avatar:** in Avatar mode, upload a main image (transparent PNG works best). You can also add a *talking* image, used while your mouth is open, and a *blinking* image, used when your eyes close. The avatar follows your head position, tilt and turn. If you skip the talking image, it bounces when you speak instead. Your uploads are kept in the browser for next time.

Recording, clean view and saved settings work in both modes.

## Run it

It needs to be served over `https://` or `localhost` so the browser will allow the camera.

**Option A: GitHub Pages (works in the browser and installs on desktop)**
1. Make a new repo, for example `halo-cam`, and upload every file in this folder.
2. Go to Settings → Pages → Source: *Deploy from a branch* → `main` / root → Save.
3. Open `https://<your-username>.github.io/halo-cam/` in Chrome or Edge and allow the camera.
4. To install it as a desktop app, click **Install app** in the header, or use the install icon in the address bar. It then opens in its own window from the Start menu or Dock.

**Option B: on your computer only**
```
cd halo-cam
python -m http.server 8080
```
Then open `http://localhost:8080`.

## Use it in Zoom, Google Meet, WhatsApp Desktop and others
1. Install [OBS Studio](https://obsproject.com) (free).
2. In Halo Cam, click **Clean view**. Only the video is shown.
3. In OBS, add a source: **Window Capture**, then pick the Halo Cam window.
4. Click **Start Virtual Camera** in OBS.
5. In your call app's video settings, choose **OBS Virtual Camera**.

## Notes
- Chrome or Edge is recommended. Safari doesn't support some of the canvas filters that the touch-up uses.
- The first launch downloads the AI models (about 4 MB) from Google's MediaPipe servers. All processing happens on your device, and no video is uploaded.
- Built with MediaPipe Tasks Vision (Face Landmarker and Selfie Segmenter).
