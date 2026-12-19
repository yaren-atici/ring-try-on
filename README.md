# Ring Try-On

A browser app that puts a 3D ring on your finger in real time using the webcam.
It finds the hand, places the ring on the ring finger and hides the back of the
band behind the finger, so it looks like you are really wearing it.

**Live demo:** https://yaren-atici.github.io/ring-try-on/

![Ring Try-On demo](docs/demo.gif)

## Features

- Live hand tracking with MediaPipe Hand Landmarker
- 8 3D modelled rings: solitaire, halo, emerald cut, three-stone, pave band, oval, pear halo and princess
- Metal options: 18K yellow, 14K yellow, white gold and rose gold
- Carat control from 0.3 to 3 ct, only the stone and its setting change size
- The back of the ring is hidden behind the finger and the other fingers
- Diamond shader that follows light rays bouncing inside the stone
- The ring takes the brightness and color of the room light from the camera image
- Ring size is measured once from the finger edges in the image, then locked like a real ring

## Ring size finder

A second page (`size.html`) finds your ring size at home, because most jewellery sites still ask you to
wrap a string around your finger.

![Ring size finder demo](docs/size-demo.gif)

- **With a ring that fits:** hold any plastic card against the screen to set the scale, then lay the ring
  on a circle and match the circle to the inside edge. The page gives the inside diameter and the EU size.
- **Without a ring:** take a photo of your hand with a card, a coin or a sheet of A4 paper as the ruler.
  Hand tracking finds the spot where a ring sits and the finger edges are found from the skin colour.
  This is an estimate and can be one or two sizes off.

Tested on my own finger: the screen method, the camera method and the size from a jeweller all landed on 57 to 58 mm.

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

## License

Copyright (c) 2026 Yaren Atıcı. All rights reserved.
This project may not be copied, used or changed without written permission. See LICENSE.
