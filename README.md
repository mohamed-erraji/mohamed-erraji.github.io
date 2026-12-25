# Mohamed Erraji, portfolio

**[mohamed-erraji.github.io](https://mohamed-erraji.github.io/)**

[![The home screen split in two, then the red thread, then the investigation game](apercu.webp)](https://mohamed-erraji.github.io/)

One portfolio, two ways in. The home screen is split in half:

- **Follow the thread** ([pro.html](pro.html)), on the white side. A red wool thread runs across the page, and each scroll takes you to the next stop: my story, a few questions, what I'm up to, my projects, how to reach me.
- **Solve the case** ([jeu.html](jeu.html)), on the black side. You play the investigator, and I'm the case. Turn on the light, read the board, open the lockers, boot the computer. The phone might ring too.

## How it's made

**The home screen** ([index.html](index.html))
- The colour spreads from the point you click, then the chosen version loads underneath.

**The red thread**
- **Blender:** the thread is a rope simulation covered in real wool fibres. The camera moves between stops are rendered at 60 fps, once for wide screens and once for phones.
- **Text in the scene:** the Blender camera is exported to [camera.json](camera.json) and replayed in the browser, so the HTML text sits on the paper in true perspective. Links stay clickable.
- **Small physics:** the ball bounces off the cubes, and the microphone and the dumbbell keep swinging even when nothing else moves.

**The investigation**
- **WebGL2 without a library:** the room is a 300° panorama, with the desk, the board and the lockers drawn on top from the same point of view.
- **Real 3D doors:** the locker doors are meshes modelled in Blender, with baked lighting for several opening angles.
- **Real sounds:** every sound is a CC0 recording.

Plain HTML, CSS and JavaScript, no framework and no build step. Fonts, sounds and logos are listed in [credits.txt](credits.txt).

The site is in French.
