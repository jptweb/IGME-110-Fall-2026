# Activity: Audio Editing with Audacity

**IGME-110 | Week 14A | Homework that starts in class**

Turn four badly recorded clips into one clean monologue.

Each clip has a different problem: one is too quiet, one is too loud, one has a flubbed line, and
one rushes the ending. You fix each one, line them up, and export the result as one file in
three formats. These are the same fixes your Project 4 voiceover will probably need.

> **Start here: watch the tutorial.** If you haven't used Audacity before, watch
> [this 15 minute Audacity tutorial](https://www.youtube.com/watch?v=YUULn71_G74) first. The
> buttons have moved a little since it was made, but everything it shows still works. The parts
> that matter most here: the interface (0:30), the tools (7:21), adjusting volume (10:06), and
> exporting (12:36).

**In this page:** [Get set up](#get-set-up) · [Part 1: too quiet](#part-1-too-quiet) ·
[Part 2: too loud](#part-2-too-loud) · [Part 3: a flubbed line](#part-3-a-flubbed-line) ·
[Part 4: a rushed ending](#part-4-a-rushed-ending) ·
[Mix and export](#mix-and-export) · [What to hand in](#what-to-hand-in) ·
[AI Expectations](#ai-expectations)

---

## Get set up

You need sound for every step of this one, so plan to do it somewhere with headphones or
speakers.

1. **Install Audacity** from [audacityteam.org](https://www.audacityteam.org/download/). Pick the
   download **without Muse Hub**. You don't need it, and it's a big extra install. Use version 3
   or newer.
2. **Download [audacity-clips.zip](https://github.com/jptweb/IGME-110-Fall-2026/raw/main/activities/_files/audacity-clips.zip)**
   and unzip it. It has four files: `Part1.mp3` through `Part4.mp3`. The same zip is attached to
   the assignment on myCourses.
3. **Import all four.** In Audacity, **File, Import, Audio**, and select all four files at once.
   Each one gets its own track, named after its file.
4. **Save the project right away** with **File, Save Project**. Save it in the same folder as
   the clips.

All four tracks start at zero, so if you press play now you hear everyone talking at once. To
work on one track, click **Solo** on it. That mutes every other track. A muted track turns gray.

**Every effect on this page is in the Effect menu at the top of the screen.** Each track also has
an Effects button, but that opens Realtime Effects, a shorter list that only changes playback.
The volume slider on each track works the same way: it changes how loud the track plays, not the
recording, so the waveform doesn't change.

## Part 1: too quiet

Part 1 was recorded too softly. Look at the waveform: it's a thin line with lots of empty room
above and below it. That empty room is called headroom, and this clip isn't using it. Next to the
others it would sound noticeably quieter.

1. **Amplify it.** Select the whole clip, then **Effect, Volume and Compression, Amplify**. Keep
   the amount it suggests and click Apply. The waveform should now fill most of the track
   height.
2. **Trim the dead air at the start.** Select about the first second, before the voice starts,
   and press Delete.
3. **Cut the bump at the end.** After the line there's a small blip where the mic got bumped.
   Select from just before the blip to the end of the clip and delete it.

## Part 2: too loud

Part 2 went the other way. It was recorded so hot that the loudest spots got cut off flat at the
top and bottom of the track. That's clipping, and it sounds harsh and crunchy.

1. **Fix the clipping.** Select the whole clip, then **Effect, Noise Removal and Repair, Clip
   Fix**. Try a few settings until the waveform is close to the size of Part 1.
2. **Trim the start.** Delete the first second or so before the voice.
3. **Trim the end, but not all of it.** Keep about half a second of quiet after the last word
   and delete the rest.
4. **Move it into place.** Drag the clip by the bar along its top so it starts right where Part 1
   ends.

## Part 3: a flubbed line

In Part 3, one phrase comes out wrong, there's a pause, and then it's said again correctly.
Instead of re-recording the whole thing, you cut the bad take out.

1. **Find the flub.** Listen through once and watch the waveform. You'll see the bad take, a gap,
   then the retake.
2. **Delete it.** Select from the start of the bad take to the start of the retake and press
   Delete. Because there was a real pause, the cut is hard to hear.
3. **Trim the start and end** the same way you did for Part 2, then drag it into place after
   Part 2.

## Part 4: a rushed ending

Part 4 has two short lines, and the sign-off comes too fast after the first one. You want a real,
dramatic pause between them.

1. **Split the clip.** Click right before the sign-off, then press **Ctrl+I** (**Cmd+I** on a
   Mac). You now have two clips on the same track.
2. **Open a gap.** Drag the second clip to the right, about a second.
3. **Fill the gap with room tone.** Room tone is the quiet sound of the room with nobody talking.
   Pure silence in the middle of a recording sounds like a mistake, but room tone sounds like a
   pause. Select a quiet stretch from elsewhere in the clip, copy it, click in the gap, and paste.
4. **Drag the whole thing into place** after Part 3.

Play all four from the start. It should sound like one person saying one speech.

## Mix and export

You don't need a separate mix step. When you export, Audacity mixes all your tracks into one file,
and the four tracks in your project stay as they are. (Audacity 4 doesn't have a mix command yet.
It's in the Tracks menu but grayed out.)

**Before you export, turn off Solo and Mute on every track.** Export only includes what you'd hear
if you pressed play, so a track left on Solo means your file has just that one clip.

Then **File, Export Audio** three times, changing the **Format** each time:

| Format | File name |
|---|---|
| WAV | `yourlastname.wav` |
| MP3 | `yourlastname.mp3` |
| Ogg Vorbis | `yourlastname.ogg` |

**On Audacity 3 and already made a fifth track with Mix and Render?** That's fine. Mute the four
originals before you export, or every word plays twice.

Listen to all three after you export them. Then look at their sizes in your file browser. On
Thursday we said uncompressed video is enormous, and the same is true for audio.

## What to hand in

On myCourses, four files:

- **`yourlastname.aup3`**, your Audacity project, with your four fixed tracks lined up. Save it,
  then **close Audacity before you upload it**. An open project can upload incomplete.
- **`yourlastname.wav`**
- **`yourlastname.mp3`**
- **`yourlastname.ogg`**

**In the comments box**, write which of the three audio files was the largest, and roughly how
much bigger it was than the smallest.

## AI Expectations

- **Fine:** asking an AI where something is in Audacity, or what an effect does.
- **Not fine:** running the clips through an AI cleanup tool (an "enhance speech" button, for
  example). The edits are the assignment.

If you used AI for anything, add a line in the comments saying which tool and what for.
