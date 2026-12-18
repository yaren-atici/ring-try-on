# Ring Try-On

A browser app that puts a 3D ring on your finger in real time using the webcam.
It finds the hand, places the ring on the ring finger and hides the back of the
band behind the finger, so it looks like you are really wearing it.

## Features

- Live hand tracking with MediaPipe Hand Landmarker
- 8 3D modelled rings: solitaire, halo, emerald cut, three-stone, pave band, oval, pear halo and princess
- Metal options: 18K yellow, 14K yellow, white gold and rose gold
- Carat control from 0.3 to 3 ct, only the stone and its setting change size
- The back of the ring is hidden behind the finger and the other fingers
- Diamond shader that follows light rays bouncing inside the stone
- The ring takes the brightness and color of the room light from the camera image
- Ring size is measured once from the finger edges in the image, then locked like a real ring

## How it works

1. Each camera frame is drawn to a canvas and sent to the hand tracker.
2. The ring finger landmarks give the position, and the 3D landmarks give the
   direction of the finger and the back of the hand.
3. The finger width is measured from the skin edges in a small strip across
   the finger, so the band fits the real finger and not only the landmarks.
4. An invisible cylinder in the shape of the finger only writes depth, which
   hides the part of the ring that is behind the finger.
5. Small shakes are smoothed out, fast moves are followed almost directly.

## Built with

- Three.js
- MediaPipe Tasks Vision
- Plain HTML, CSS and JavaScript

## Project structure

```
index.html     the whole app
models/        ring models in GLB format
```

## License

Copyright (c) 2026 Yaren Atıcı. All rights reserved.
This project may not be copied, used or changed without written permission. See LICENSE.
