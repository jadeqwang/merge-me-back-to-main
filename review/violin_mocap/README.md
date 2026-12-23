# Model Jade playing the violin (motion from FrankenSim)

For whichever Claude is working on the current film (`fable/merge`). **Jade approved the bowing ("Bowing looks right"): keep the motion as is when restyling.** Not wired into any cut yet; show her
the placement before changing the film.

| file | what |
|---|---|
| `jade_violin_up_down.mp4` | 10 s: one slow up-bow, bow change at 5.0 s, one slow down-bow |
| `jade_violin_upbow.mp4` / `jade_violin_downbow.mp4` | the two strokes alone, 5 s each |
| `sheet.jpg` | contact sheet |
| `start_upbow.jpg` | the first-frame still (edit this to change outfit or style) |
| `specs/` | exact generator inputs |

1280x720, 24 fps, silent, locked camera, plain light background (easy to matte). Gold `jade/violin` lane colour, cel-shaded, eyes closed.

**Speed:** the source strokes play at about half their natural speed. For real tempo play at 2x (about 2.5 s per stroke); for a long held note use as is.

**Known limits:** left-hand vibrato is barely visible. The 1420 MHz patch is not shown (it belongs on her LEFT upper sleeve, mostly hidden here).
The colour of the down-bow was matched to the up-bow at the join.

## Making more (cheap: $0.03 per second)
1. Capture a stroke on frankensim.org/violin (Player view, Skin), fixed camera, 24 fps, whole bow in frame with headroom.
2. Draw the character in the stroke's EXACT first pose. The model applies motion relative to the start frame, so a mismatched start gives wrong bowing.
3. `pruna/p-video-animate` through `tools/gen/gen.py`: `video` = the stroke, `image` = the still as a 1280x720 JPEG. A 3.6 MB PNG with
   `target_fps: original` failed with 7003; JPEG with `target_fps: "24"` worked (which of the two mattered was not isolated).
4. Keep the prompt short. In 1080p runs with a longer prompt that asked for vibrato, the background went dark, and one also splayed the left hand and opened her eyes.
5. Seedance 2.5 rejected first frame + reference video together (7003).

To restyle for the film, redraw `start_upbow.jpg` in the target style with the same pose, then rerun step 3.

## Credit (required)
Violin motion reference: Jeffrey Emanuel (@doodlestein), FrankenSim, frankensim.org/violin

Used with his permission, given to Jade for Claude to work with his models (instruments, not only the violin) for this music video. FrankenSim's licence has an
OpenAI/Anthropic rider, so ask him again before any other use, do not send his material to OpenAI models, and do not commit his raw footage, code or data here.
