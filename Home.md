
.

FTC Blocks allows playing sounds on the RC and DS phones (together).  Here's a general guide to this fun and useful feature.

A different (upcoming) tutorial will cover Text-to-Speech that plays only on the DS phone -- also a fun feature, and very useful for teams using the Control Hub (no speakers).

***

### Step 1 - Audio Files

Find or record your sound files. Blocks can play audio files in the **.wav** and **.mp3** formats. Many free websites can convert your existing audio file into those formats. Some short samples are posted [here](https://drive.google.com/drive/u/2/folders/1wSuYg5JiL2xmUVx7tfV0vUvIK-ERtv7J).

### Step 2 - My Sounds

In the top-level Blocks interface (list of Op Modes), click on "**Sounds**" at the right side of the screen. 

<p align="center">[[/Images/0100-top-menu.png|]]<p>

This open a new Chrome tab called My Sounds, where you can upload and manage sound files. Upload your .wav and/or .mp3 files from the computer. Use unique filenames; don't upload hello.wav and hello.mp3.

<p align="center">[[/Images/0120-My_Sounds-menu.png|]]<p>

### Step 3 - SoundPool Menu

Leave that tab open, return to the first Chrome tab. Open a Blocks Op Mode (old or new), look under Android, and **SoundPool**.

<p align="center">[[/Images/0130-SoundPool-menu.png|]]<p>

### Step 4 - Initialize SoundPool

**Initialize** SoundPool. Suggest doing this before waitForStart, to allow time to complete.

<p align="center">[[/Images/0140-initialize-SoundPool.png|]]<p>

### Step 5 - Preload Sound

**Optional** to preload the sound file, which theoretically improves response for larger files. This is done with a **Repeat** Loop. Change the '**while**' to '**until**', and attach one of the **preloadSound** Blocks. There's one for the SoundResource class which (in 2019-2020) contain the memorable (!) Skystone sounds, and the other is for your own previously uploaded sound files.

<p align="center">[[/Images/0150-preload-sound.png|]]<p>

Enter the exact audio filename. There's no pulldown list; check the My Sounds tab to be sure of the filename spelling.

This purple Block returns 'TRUE' when the preloading task is complete.  At that point the 'Repeat Until' loop will end, and the Op Mode will continue. 

The loop can remain empty, unless you want to include telemetry re. the preloading status. In any case you might want **telemetry** afterwards to indicate completion.

For safety and convenience, add a secondary condition to the Repeat Until loop: **OR isStopRequested**. Don't use OR NOT opModeIsActive, since you haven't yet pressed START (to make the Op Mode active).

<p align="center">[[/Images/0160-init-telemetry.png|]]<p>

### Step 6 - Play Sound

Now add the play Block where desired. This **begins** playback only; the Op Mode will continue immediately. If you require completion before moving on, determine how much **timed pause** is needed.

<p align="center">[[/Images/0170-play-one-sound.png|]]<p>

A timed pause is essential if a sound plays in a tight loop.  The audio file can start repeatedly, so fast that it sounds like static noise or an irritating staccato of continuous starts.  

Even if a gamepad button triggers playback in a repeat loop, a pause is still needed.  The loop cycles faster than a human can release the button, allowing that staccato of repeated starts.  A "backlog" of waiting playbacks can build up; the sounds may continue to play out even after the button has been released.  Eventually the queued files will all play, and the sounds will stop.

The timed pause can be done with **sleep()** as shown below, or with a **custom timer**.  A tutorial on Blocks timers is [here](https://github.com/WestsideRobotics/FTC-Timers/wiki).

<p align="center">[[/Images/0180-gamepad-loop.png|]]<p>

Windows Explorer gives an estimate of playback duration, rounded to the nearest second.

<p align="center">[[/Images/0200-audio-length.png|]]<p>

Right-click on any column heading, and choose "Length" (not "Duration").  This gives a starting point for determining the exact amount of timed pause needed by a sound clip.

### Use in Development

Sounds can be a very useful tool for programming and debugging.

### SoundPool Options

Review the **optional** green Blocks to adjust volume, rate and looping. Hover the cursor over each Block for instructions.

<p align="center">[[/Images/0190-options.png|]]<p>

Make these settings **before** playing the audio file.


### Other Notes

The sound plays back on **both** RC and DS phones.  Make sure the phone **audio** volume is set high, not just the ringtone volume.  Note that the REV Control Hub has no speakers.

The **.stop** command simply stops a currently playing sound file.  It does not permanently disable SoundPool.

<p align="center">[[/Images/0190-stop.png|]]<p>

Sound files are stored on the RC phone, in a folder named FIRST/blocks/sounds.

Special note... you may find that Android does not load or play the audio files instantly, especially not the first time. It takes some practice to determine a file's response characteristics; still there can be unpredictable system-related variation.

### Playback Limitations

FTC Blocks uses Android's SoundPool, which is intended for short audio clips, basically just sound effects. A different Android tool is the MediaPlayer class (not available in FTC Blocks) intended for longer audio files.

Two tips are posted [here](https://stackoverflow.com/questions/43060791/android-soundpool-can-only-play-6-seconds-mp3/43806349#43806349) for extending the playing time, possibly up to 30 seconds:

1. Record the audio in mono rather than stereo

2. Convert the file to OGG format, which works in native Android SoundPool but might not be supported in FTC Blocks; worth a try.

There is mention made of keeping your file size under 1 Mb, but apparently the actual limit is 1 Mb of buffer size (memory) which is not the same as file size. In any case SoundPool does **not** have any inherent time limit such as 6 seconds.

If you can't stretch the play time enough, a last resort might be to break up your recording into several sections and play them in order. With great care you could overlay this onto a completed/fine-tuned Linear Op Mode autonomous. Or you could re-write your autonomous as a state machine in an Iterative Op Mode, and play the audio clips in a timed sequence. Not so easy but maybe a good programming project! Learn about Blocks timers [here](https://github.com/WestsideRobotics/FTC-Timers/wiki).

.

<i>Questions, comments and corrections to: westsiderobotics@verizon.net</i>
