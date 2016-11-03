Artists working on the animation or visual effects for shots in a sequence often want to view their in-progress work in the context of a current cut of the film. This could be accomplished by importing their latest renders into the editing system, but that often involves many steps (e.g. transcoding, cutting the clips into the editing system, etc.) Instead, the artists would like to preview the cut with their latest work spliced in at their desk.

## Workflow:
* In Editorial:
1. Export an EDL from the editorial system (Media Composer, Final Cut Pro X, etc.)
2. Export a QuickTime audio/video mixdown that matches that EDL
3. Send the EDL + QuickTime to the animators or visual effects artists
* At the Artist's Desk:
1. Open the EDL+QuickTime in a video player tool (RV, etc.)
2. A plugin or feature in the video player tool uses OpenTimelineIO to:
** Read the EDL into memory
** Link the shots to segments of the supplied QuickTime movie
3. The artist can now play the sequence and see exactly what the editor saw.
4. The artist can now relink any or all of the shots to the latest renders (either via OpenTimelineIO or features of the video player tool)

## Features Needed in OTIO:

- EDL reading
    - Single video track
    - Clip names
    - Source range for each clip
    - Transitions
- Relinking
    - Relinking the whole EDL to segments of the full sequence QuickTime movie.
    - Relinking of individual clips to renders of those shots.
