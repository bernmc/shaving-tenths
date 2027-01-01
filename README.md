<h1 align="center">Shaving Tenths</h1>

<p align="center"><b>AI-enhanced track car data analysis: lap by lap, corner by corner.<br>Find those missing tenths.</b></p>

<p align="center">
<a href="https://github.com/bernmc/shaving-tenths/releases/latest/download/Shaving-Tenths-mac-arm64.dmg"><img src="img/download-mac.svg" height="56" alt="Download for Mac"></a>
&nbsp;&nbsp;
<a href="https://github.com/bernmc/shaving-tenths/releases/latest/download/Shaving-Tenths-win-setup.exe"><img src="img/download-windows.svg" height="56" alt="Download for Windows"></a>
</p>

<p align="center">No account. Your laps stay on your computer unless you ask an AI about them.</p>

<p align="center">It reads the .vbo files a Racelogic VBOX records, and <a href="#sim-laps">sim laps</a> from Assetto Corsa, Assetto Corsa Competizione and iRacing. <a href="#will-it-read-my-data">Will it read yours?</a></p>

<p align="center"><a href="https://youtu.be/2bcGZ2e2yo8">Watch the overview</a> · <a href="#videos">All videos</a></p>

<p align="center">Your computer may warn you the first time you install, because Apple and Microsoft have not checked the app and I don't feel inclined to make either any richer. <a href="#the-first-time-you-open-it">Here is what to click.</a></p>

![The report on a real lap](img/1-ai-on-your-lap.png)

<p align="center"><em>A real lap against an instructor's at Queensland Raceway.<br>Claude wrote the answer on the left, in the 'Pit Wall' engineer voice.<br>The other pictures show made-up laps.</em></p>

> You brake at 35 bar where the comparison lap uses 106. A granny squeezes harder at the bus stop.

The figures come from the two laps. The granny is Claude's.

Shaving Tenths reads the data and video from your track day and tells you where the time went: which corner, how much, and which pedal if your logger records them. The track map, graphs and video from both laps move together.

<p align="center"><a href="#what-you-get">What you get</a> · <a href="#ask-about-your-lap">Ask about your lap</a> · <a href="#pick-who-talks">Pick who talks</a> · <a href="#see-it-for-yourself">See it for yourself</a> · <a href="#without-an-ai">Without an AI</a> · <a href="#will-it-read-my-data">Will it read my data?</a><br><a href="#sim-laps">Sim laps</a> · <a href="#videos">Videos</a> · <a href="#download">Download</a> · <a href="#the-first-time-you-open-it">The first time you open it</a> · <a href="#tell-me-how-it-goes">Tell me how it goes</a> · <a href="#if-you-have-vbo-analyser">If you have VBO Analyser</a> · <a href="#licence-notes">Licence notes</a></p>

## What you get

- **Ask an AI about your lap.** Use your Claude or ChatGPT. Ask where you lose time, or why your mate is quicker out of T3. It answers from your figures and names the corner.
- **A coach that needs no AI.** One thing to fix next time out. Next session at the same track it tells you whether you did.
- **Both laps side by side.** Video, track map and graphs in step. Click a corner and everything goes there.
- **Any circuit.** It finds the corners from the laps you load. So far it has only seen real laps from Queensland Raceway.
- **Sim laps.** It records Assetto Corsa, Assetto Corsa Competizione and iRacing on a Windows PC as you drive.
- **Send laps to a mate.** Tick what to send and get one zip.
- **Four voices.** From plain figures to a pit wall that takes your braking personally.

<p align="center"><img src="img/0-click-a-corner.gif" width="830" alt="The report following a clicked corner"><br><em>Click a corner in the coach's words. The graphs and the map go to it.</em></p>

## Ask about your lap

Ask for the short version: what cost you the most time, and three things to fix. *"More detail"* gives the full report: braking, throttle, corner speed, line and consistency. Then ask anything. Answers are saved with the lap. *"Send to a mate"* saves one as a file your mate can open without an AI.

Use the AI you have: Claude, or any AI chat by copy and paste. Or use a key from a Claude or ChatGPT developer account, charged per answer. No AI is on until you choose one. The AI is told to work only from your figures and to say when they can't answer. The app underlines any figure in an answer that isn't in your data. It won't catch every wrong one.

What goes to the AI: the figures for the sessions you ask about, the track, the drivers' names, the car's name, your questions and, with some set-ups, notes you typed. Your video and your files don't.

<table>
<tr>
<td valign="top" width="50%"><img src="img/2-three-things.png" width="400" alt="The short answer"><br><em>Three things to work on, each with its corner.</em></td>
<td valign="top" width="50%"><img src="img/3-ask-it.png" width="400" alt="A question and its answer"><br><em>Ask it anything about the lap.</em></td>
</tr>
</table>

## Pick who talks

Same figures, different remarks. The built-in coach to a driver who should brake harder:

| Voice | What you hear |
|---|---|
| **Data&nbsp;Engineer** | Brake harder into T6. You already did it on lap 4: 91 bar at the peak against 54 on your best lap. |
| **Gentleman** | The engineers went to some trouble over those brakes. It would be polite to use them. |
| **Commentator** | And Ben is braking like there's a wedding cake on the back seat! |
| **Pit&nbsp;Wall** | My granny brakes harder than that and she's been dead ten years. |

The AI uses the same voice.

<p align="center"><img src="img/9-voices.png" width="830" alt="The coach in two voices"><br><em>Pit Wall on the left, Gentleman on the right.</em></p>

## See it for yourself

Put any two laps from the same track side by side: your best, a mate's, your instructor's, or the ideal lap made from your best corners (no video). Loop a corner on both laps, slow it down, or step through frame by frame. Sim laps and real laps can't be compared.

<p align="center"><img src="img/4-one-corner.png" width="830" alt="The graphs at one corner"><br><em>The same corner on both laps: who braked where, and how hard.</em></p>

<p align="center"><img src="img/5-track-by-speed.png" width="520" alt="The track map coloured by speed"><br><em>The wide line is your lap, the narrow one the comparison lap. "Gain / loss" shows where the time goes.</em></p>

<p align="center"><img src="img/6-add-a-track-day.png" width="830" alt="The Add a track day box"><br><em>Point it at a stick, a card, a folder or a zip. It sorts the drivers by folder name and skips what you have.</em></p>

## Without an AI

The built-in coach needs no AI and no internet. It shows how you compare with another lap and walks you round the track. From three clean laps in a session it gives you one thing to fix next time out.

<table>
<tr>
<td valign="top" width="50%"><img src="img/7-one-thing.png" width="400" alt="The coach's one thing"><br><em>One thing to fix next time out.</em></td>
<td valign="top" width="50%"><img src="img/8-track-walk.png" width="400" alt="The track walk"><br><em>The track walk, from your best lap of the day.</em></td>
</tr>
</table>

The app also shows:

- Time in hand: your best corners joined into one lap, and how far your best lap is from it.
- An estimate of what the car has left, from the grip it showed that day. It needs at least a dozen clean laps.
- Consistency: every good lap's time through each corner, and the corner that varies most.
- Progress: your best lap at a track, from one day to the next.

## Will it read my data?

It reads .vbo files from Racelogic VBOX loggers, its sim recordings (.simlap.csv) and iRacing telemetry files (.ibt).

- A .vbo file needs GPS position, speed, heading and a start/finish line set in the logger. Without a start line there are no laps.
- Throttle, brake and steering show only if your logger records them from the car under these exact names: AccelPedalPosition, BrakePressure and SignedAngle. Other names are not read yet. Speed is read as km/h and brake pressure as bar. Without the three you still get lap times, speed, line, corners and the track walk, and the app says what was not recorded.
- Video is the .mp4 your logger recorded with the .vbo, in the same folder and not renamed. Only tried with our loggers so far. Video from a separate camera can't be added. Laps with no video work.
- No track list. A new circuit becomes a new track, corners numbered T1, T2 and so on.

It does not read other CSV files, MoTeC files or AiM files. There is no version for Intel Macs, Linux or phones.

No laps yet? Click *"Try the sample laps"* when the app opens: two made-up drivers, four sessions.

## Sim laps

Shaving Tenths records your Assetto Corsa, Assetto Corsa Competizione and iRacing laps on a Windows PC. Assetto Corsa EVO may come in a later build. Switch on *"Record sim laps"*, leave the app open and drive. Your laps appear when you end the session, or in iRacing when you get out of the car. Nothing is installed in the game. A Mac reads the recordings but can't record. Same graphs, coach and AI as real laps. No video yet.

<p align="center"><img src="img/10-sim-day.png" width="830" alt="The start page on a sim day"><br><em>The "Record sim laps" switch, and the four laps Sam drove with it on.</em></p>

## Videos

- [An overview of the whole app](https://youtu.be/2bcGZ2e2yo8)
- [Record your sim laps and send them to a mate](https://youtu.be/gglXJA9FFfU)
- [Sim laps: the teaser](https://youtu.be/LqOFZ9N5UIE)

More to come. [Tell me](#tell-me-how-it-goes) what you want shown.

## Download

Click one of the buttons at the top of this readme, or:

- Mac with an Apple chip (M1 or newer) and macOS 14 or newer: [Shaving-Tenths-mac-arm64.dmg](https://github.com/bernmc/shaving-tenths/releases/latest/download/Shaving-Tenths-mac-arm64.dmg)
- Windows 11 PC (Windows 10 has not been tested): [Shaving-Tenths-win-setup.exe](https://github.com/bernmc/shaving-tenths/releases/latest/download/Shaving-Tenths-win-setup.exe)

Every version is on the [releases page](https://github.com/bernmc/shaving-tenths/releases). Ignore the other files there. The two called Source code are not the app.

## The first time you open it

- Mac: open the .dmg you downloaded and drag Shaving Tenths onto Applications. The first time you open it, your Mac blocks it. Click *"Done"*, open *"System Settings"*, then *"Privacy & Security"*, and click *"Open Anyway"* next to Shaving Tenths. Once only.
- Windows: Edge may hold the download back. Point at the file in Edge's Downloads list, click the three dots, *"Keep"*, then the arrow beside *"Delete"*, then *"Keep anyway"*. Run the Setup file. If a blue box says *"Windows protected your PC"*, click *"More info"*, then *"Run anyway"*.
- The app opens on a welcome card. Click *"Get started"*.

The app checks for a new version when it starts, at most once a day, and offers to update. Nothing about you or your laps is sent. Turn it off in *"Settings"*.

## Tell me how it goes

Built for a few mates who do track days together. It has only seen our cars and our circuit. If you try it on yours, tell me:

- what loaded and what didn't, above all from another car or VBOX
- what the coach got wrong about your lap
- what you wish it did
- which sim you want next

[Write to me here](https://github.com/bernmc/shaving-tenths/issues) or leave a comment on the [YouTube videos](#videos). I read them all. Writing here needs a free GitHub account, and anyone can read what you post. Say which car, VBOX or sim, and track, and what happened. A screenshot helps.

## If you have VBO Analyser

Shaving Tenths is its new name. Quit VBO Analyser, then install Shaving Tenths as above. The first time it opens, your laps and settings come across. On Windows, Setup replaces the old program. On a Mac, put the old VBO Analyser app in the Bin afterwards.

## Licence notes

Shaving Tenths includes FFmpeg and x264, free software under the GNU GPL version 2 or later. Their source is attached to each release.

Built by Bernard Mc Clement and his Close Personal Friend, Claude.
