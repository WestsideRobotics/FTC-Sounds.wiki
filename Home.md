
FTC Blocks allows playing sounds on the RC phone.  Here's a general guide for others who may want to try this.

Step 1. Find or record your sound files. Blocks can play audio files in the **.wav** and **.mp3** formats. Many free websites can convert your existing audio file into those formats. I've posted some short samples [here](https://drive.google.com/drive/u/2/folders/1wSuYg5JiL2xmUVx7tfV0vUvIK-ERtv7J).

2. In the top-level Blocks interface (list of Op Modes), click on "**Sounds**" at the right side of the screen. This open a new Chrome tab called My Sounds, where you can upload and manage sound files. Upload your .wav and/or .mp3 files from the computer. Use unique filenames; don't upload hello.wav and hello.mp3.

3. Leave that tab open, return to the first Chrome tab. Open a Blocks Op Mode (old or new), look under Android, and **SoundPool**.

4. **Initialize** SoundPool. Suggest doing this before waitForStart, to allow time to complete.

5. **Optional** to preload the sound file, which theoretically improves response for larger files. This is done with a **Repeat** Loop. Change the '**while**' to '**until**', and attach one of the **preloadSound** Blocks. There's one for the SoundResource class which contains this year's memorable (!) Skystone sounds, and the other is for your own previously uploaded sound files.

This block returns 'TRUE' when the preloading task is complete. The loop can remain empty, unless you want to include telemetry re. the preloading status. In any case you might want **telemetry** afterwards to indicate completion.

Enter the exact audio filename. There's no pulldown, check the My Sounds tab to be sure.

For safety and convenience, add a secondary condition to the Repeat Until loop: **OR isStopRequested**. Don't use OR NOT opModeIsActive, since you haven't yet pressed START (to make the Op Mode active).

6. Now add the play Block where desired. This **begins** playback only; the program will continue immediately. If you require completion before moving on, determine how much sleep() is needed. Hint: Windows Explorer gives an estimate of playback duration.

A **sleep()** is essential if a gamepad button triggers playback in a repeat loop, since the loop cycles faster than a human releasing the button. Otherwise you'll get an irritating staccato of continuous starts.

7. Review the **optional** green Blocks to adjust volume, rate and looping. Hover the cursor over each Block for instructions.

.

You mentioned wanting playback on the RC phone. The sound plays back on **both** RC and DS phones. Possibly this is a recent change in the FTC apps, but older versions always played on the RC phone. Make sure your RC **audio** volume is set high, not just your ringtone volume.

Special note... you may find that Android does not load or play the audio files instantly, especially not the first time. It takes some practice to determine a file's response characteristics; still there can be unpredictable system-related variation. Also, there are practical limits on **file size** or **playback length**.


***


It uses Android's SoundPool, which is intended for short audio clips, basically just sound effects. A different Android tool is the MediaPlayer class (not available in FTC Blocks) intended for longer audio files.

Two tips are posted [here](https://stackoverflow.com/questions/43060791/android-soundpool-can-only-play-6-seconds-mp3/43806349#43806349) for extending the playing time, possibly up to 30 seconds:

Record the audio in mono rather than stereo

Convert the file to OGG format, which works in native Android SoundPool but might not be supported in FTC Blocks; worth a try.

There is mention made of keeping your file size under 1 Mb, but apparently the actual limit is 1 Mb of buffer size (memory) which is not the same as file size. In any case SoundPool does **not** have any inherent time limit such as 6 seconds.

If you can't stretch your recording to 30 seconds, a last resort might be to break it up into several sections and play them in order. With great care you could overlay this onto a completed/fine-tuned Linear Op Mode autonomous. Or you could re-write your autonomous as a state machine in an Iterative Op Mode, and play the audio clips in a timed sequence. Not so easy but maybe a good programming project. Learn about Blocks timers [here](https://github.com/WestsideRobotics/FTC-Timers/wiki).

Sound files are stored on the RC phone, in a folder named FIRST/blocks/sounds.

The .stop command disables SoundPool.  It's not intended to simply 'stop' the currently playing sound file, although that is what happens when SoundPool overall is disabled.

