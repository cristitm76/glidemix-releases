<p align="center">
  <img src="assets/banner.jpg" alt="GlideMix" width="100%">
</p>

<h1 align="center">GlideMix</h1>

<p align="center">
  <b>Build DJ mixes on a timeline. Every transition perfect, every beat in place.</b><br>
  For DJs who prepare mixtapes, radio shows and sets, on macOS and Windows.
</p>

<p align="center">
  <a href="https://glidemix.com"><b>🌐 glidemix.com</b></a>
  &nbsp;·&nbsp; <a href="../../releases/latest"><b>⬇ Download the latest version</b></a>
  &nbsp;·&nbsp; <a href="https://discord.gg/EvWwBAvfuE"><b>💬 Join us on Discord</b></a>
  &nbsp;·&nbsp; <a href="https://www.reddit.com/r/GlideMix/"><b>r/GlideMix on Reddit</b></a>
  &nbsp;·&nbsp; Beta · free demo · €49 one-time (Beta price, normally €89)
</p>

---

## What is GlideMix?

GlideMix is a DJ mixing studio. Instead of mixing live on two decks, you lay your songs
out on a timeline, like in a DAW, and shape every transition at your own pace:
when the next song comes in, how long the blend lasts, which effects ride on it.
Then you play it back, perform it live, or export the finished mix.
Since 2.0 there is a **Live** tab too: two or four DJ decks for playing live, next to the timeline.

It knows your music the way DJ software does: tempo, beat grid, key and the song's
structure (intro, chorus, drop, outro). Drop a song after another and GlideMix
beatmatches it, locks it to the bar and lines up its **IN** with the previous song's
**OUT**, so the mix is in time from the first drop. Songs that drift (a live drummer,
disco, old records) are bent onto the grid beat by beat, so they stay locked all the way through.

<p align="center">
  <img src="assets/mix.jpg" alt="A mix in GlideMix: each song on its own lane, beatmatched, with its phrases, IN and OUT, and the energy of the whole mix on top" width="100%">
  <br><i>A mix: each song beatmatched, locked to the bar and linked IN → OUT, the energy of the whole mix on top.</i>
</p>

## Features at a glance

1. **Automatic beatmatching and sync:** songs are matched to the mix tempo and bar as you drop them, and songs with changing tempo or live-drummer drift are bent onto the grid beat by beat.
2. **Your DJ library, as it is:** reads the libraries and metadata of rekordbox, Lexicon, Serato, Engine DJ, Traktor, VirtualDJ and djay, plus rekordbox XML and playlists.
3. **Music analysis:** BPM, beat grids and beat maps, key, phrases, energy, colour waveforms and sound similarity. Reanalyze with a constant or a variable tempo.
4. **Beat grid and phrase editing:** move beats, set bar 1, tap or halve/double the tempo, use other apps' grids, lock grids, edit phrases, and check it all with a metronome that follows the song.
5. **Timeline mixing:** a DAW-style timeline counted in bars and beats, with the grid running through the songs, named sections and bar numbers on every song, IN/OUT markers, linked songs, five mix styles with Best fit, and a Project tab to reorder them.
6. **Tempo across the mix:** a tempo lane with smooth or straight glides.
7. **Transitions and fades:** Volume Fade or DJ-style crossfades, bass swaps, EQ fades, filters, risers, echo and reverb, with your own fade shapes and automated controls.
8. **DJ mixer:** two channels with EQ, kills, filters, channel faders, crossfader curves and beat effects; record your knob moves into the transition.
9. **Automation and effects:** draw or record volume, tempo and effect changes; built-in effects plus VST3 and Audio Unit plug-ins.
10. **Stems:** split songs into drums, bass, vocals and other; mute, fade, move or process stems, split or change just the part you select, or save stems as samples.
11. **Samples:** scan your own sample folders, browse and preview loops and one-shots, and place them on a song's sample line.
12. **Beat sequencer:** drum patterns from your one-shots with swing, triplets, accents, fills, per-step controls and genre beat starters, rendered as loops.
13. **Sample and clip tools:** find similar sounds, add compatible samples, resample, make variations, reverse, consolidate, export or disable clips.
14. **Library tools:** search and filter by BPM, key and tags; find duplicates; smart playlists; tags, ratings, colours and cue points.
15. **Harmonic mixing:** browse by key with the Key Wheel and find songs with keys and tempos that mix.
16. **Export and sharing:** the mix in common audio formats or **each track separately (stems)**, tracklists and cue sheets, a loudness report, and broadcasting to Shoutcast or Icecast.
17. **Play it live:** perform the mix while you preview another spot, with separate audience and headphone outputs; tempo and play shared over Ableton Link.
18. **A DJ clock:** time left in the song, bar and beat, phrase and bars left, countdown to the next mix, tempo and stretch, key, energy, CPU, disk and memory, flashing before the end like a deck; the mix at a glance in the bottom bar.
19. **DJ controllers, Stream Deck and OSC:** over 130 controllers supported with ready-made mappings, import from VirtualDJ, djay, rekordbox, Serato, Traktor and Mixxx, and MIDI learn for anything that sends MIDI; two decks, the transition mixer and the effects from your controller; Stream Deck shortcuts and OSC apps (TouchOSC, Open Stage Control).
20. **Your workspace:** waveforms, see-through song backgrounds, track colours, lane heights, toolbars, themes, shortcuts and library columns.

## What it does

**Fast analysis**
- A new song is ready in about **a second**: beat grid, phrases, key, energy and colour waveforms. The beat grid comes from the **GlideMix Beat Detector**, our own beat model trained further on DJ music (bar 1 right on 96.5% of 370 test EDM songs), the same on Mac and Windows; on a Mac it runs on the graphics chip (Core ML).
- 288 songs in **4 min 42 s** on our test Mac (rekordbox 7 on the same songs: about 20 minutes). The same tempo as rekordbox on 98% of 200 test songs.
- A **status line** at the bottom shows what GlideMix is doing ("Analysing 7 of 20 · about 1 minute left", with a progress bar and Stop), explains any button you hover over, and tells you when a new version is out.

**New in 2.5.0: your Live layout, your decks, your controller**

- **Three new Live layouts:** 2 decks vertical, 4 decks vertical and Browse, with one player and a tall music library.
- **Any two of four decks** on screen, the others play on. **Crossfader sides** for every deck, a click on the crossfader moves it, and **eject** empties a deck.
- **Controllers answer sooner,** and most ready-made ones now play the Live decks with their tempo faders, crossfader, jog wheels and hot cue pads.
- **Fixed:** tempo faders on ready-made controllers ran the wrong way round.

**New in 2.4.4: Mix Now is saved the way you left it**
- **Fixed:** after Mix Now, the OUT marker stays where the mix happened when you save and open the project again. It used to go back near the end of the song, and removing the next song then left a silent gap.

**New in 2.4.3: a platter you can scratch**
- **Live platter:** the needle turns with the song. Turn the centre to scratch, turn the rim to push the song a little faster or hold it back. Two fingers on a trackpad scratch too.
- **Beats under beats:** with SYNC on, the beats of both songs stay under each other in the waveforms.
- **Use for Mix Now** (Preferences > Transitions) uses the transition as you see it: your changes are saved first.
- **Fixed on Windows:** a Live waveform could flash back to the last cue for a moment.
- The platter and the waveform drawing are based on [openDJ](https://github.com/openwave-studio/opendj) by DJ Nahuel and the openDJ contributors.

**New in 2.4.2: your sound device comes back by itself**
- **Windows:** when your sound device disconnects and comes back, GlideMix goes back to it. If you choose another device yourself, GlideMix keeps your choice.
- **Fixed:** Audio settings could show the wrong Host when devices changed while the page was open.

**New in 2.4.1: plug something in and GlideMix tells you**
- **Popups for your gear:** connect or disconnect headphones, speakers, a microphone or a DJ controller, and a popup names it.
- **New headphones without a restart:** they are in the lists at once, or as soon as the music stops.
- **Master and Cue volume in Preferences**, side by side, with Apply and Cancel for a new sound device and a Done button on every page.
- **Changed:** if your cue headphones are not connected, Play stays silent during Perform, so your preview never reaches the room.

**New in 2.4.0: take a song out and the mix closes up**
- **Heal mix:** remove a song, and the later songs move up and its two neighbours get a transition. On shared lanes, click Heal mix at the bottom left or right-click any gap. One Undo brings everything back.
- **Export Tracklist:** as text, CUE sheet, YouTube chapters or for 1001Tracklists, without exporting the mix. Every audio export still writes the text and CUE files beside it.
- **How much too loud:** a red number at the Master meter tells you how many dB to lower the fader.
- **Fixed:** songs no longer vanish from the timeline after you remove one, and a project opens also while new songs are being scanned.

**New in 2.3.1: plug-in windows stay at 100 %**
- **Fixed:** plug-in windows are no longer cut off when the Interface size is not 100 %, and plug-ins with thousands of parameters, such as Pro-Q 4, open at once in the plain view.
- **Delete all points of this line** with a right-click, and the line you picked with B, M, T or C lights up under its knob.

**New in 2.3.0: new buttons, your own groups, and a window that changes size while you work**
- **New toolbar buttons in your own groups:** click the gear and drag groups or single buttons where you want them.
- **Interface size without a restart:** 50 to 200 %, in steps of 1 % if you like, while the music plays.
- **A shorter right-click menu** in clear groups, and **stems for just the part of a song you select**.
- **Fixed:** after a crash, No to Restore session could delete a saved project GlideMix could not read. It now always stays.

**New in 2.2.4: a fix for a crash on the Mac when a drive appears (USB stick, SD card, or an update)**

**New in 2.2.3: the next song from its first beat, or a mix you draw yourself**
- **Volume Fade, early start:** the next song is heard from its first beat, nearly full after one bar and full on its IN. Pick it from the transition label or make it your default.
- **Draw your own mix:** drag, add and remove points on the two volume lines in the Preview (Preferences > Transitions), and save it under your own name.
- **The next song plays from its start, before its IN:** a checkbox for your own transitions.

**New in 2.2.2: better section names, on every phrase**
- **A name on every phrase:** the ribbon says DROP DROP DROP instead of a name and bar counts, and a new GlideMix model that listens bar by bar picks the names. Songs you analysed before get them too.
- **The same names on GlideMix's cue points and in the Beatgrid editor**, where renaming one phrase changes only that one.
- **The transition label steps aside**, so the next song's BPM and title stay free to click.

**New in 2.2.1: two things a DJ asked for**
- **One song's tempo from the tempo line:** with Follow tracks on, drag a point of the TEMPO line up or down (or right-click it > Set tempo) and only that song changes. Follow tracks stays on and the next song keeps its own tempo.
- **Track view and waveform colours in Legendary:** the MixMeister half waveform is now View > Track view > MixMeister wave, where Legendary starts. Pick Waveform, Single wave or any waveform colour and Legendary shows it.

**New in 2.2.0: mix by phrases, and Related that listens**
- **Sections on every song:** the ribbon under each song names its sections (Intro, Buildup, Drop, Groove, Breakdown, Outro); zoom in and every bar gets its number.
- **Mix styles:** right-click the song coming in and pick Intro over Outro, Intro over Chorus, Drop swap, Chorus into Buildup or Chorus into Chorus. GlideMix lines up the sections, sets IN and OUT and writes the fade, the cut on the drop or the filter and echo out. Undo takes it back step by step.
- **Best fit:** GlideMix picks the style from where the energy goes, whether the keys fit and, with the stems engine, where both songs sing at once. Or ask for energy up, keep or down.
- **Sections catch each other:** with Snap on, a drop lands on a drop.
- **Related by sound:** inside your BPM and key rules, the songs that sound most alike come first, with One version per song, Closest keys first and One change at a time first in the cog.

**New in 2.1.1: two things a DJ asked for on the timeline**
- **BPM on every song:** each song on the timeline shows the tempo it plays at, next to its key. Click it, type a tempo and press Enter to give that one song a tempo of its own; the tempo still glides to and from the songs next to it.
- **Track names that keep up:** the name on the left of a row shows the song at the playhead, not the first song you ever dropped there. A name you typed yourself stays.

**New in 2.1.0: Live, ready for the gig**
- **Automix:** put songs on the Automix list and press AUTOMIX. GlideMix syncs each song and mixes it in on the phrase with TRANSITION, and pauses the moment you touch a deck.
- **Slip mode:** scratch, loop or hold a hot cue while the song keeps its place underneath (Hercules DJControl MIX: SHIFT + VINYL).
- **Phrase meter** under the waveforms: both decks' bar and section side by side, with a mark when they are in phrase.
- **Fix the beat grid while playing:** nudge it or set bar 1 at the playhead with no jump in the sound; save it to the library only if you want.
- **Crash recovery:** the decks come back paused where they were.
- **Played songs:** a tick in the library after 30 seconds on air, every set kept in History, and a track list export for Mixcloud or 1001Tracklists.
- **Booth output**, a Live audio buffer, and on Windows WASAPI exclusive or ASIO.
- **Ready-made Live controls** for the Pioneer DDJ-FLX4 and DDJ-400, Hercules DJControl Inpulse 300 and 500, and Numark Mixtrack Pro FX.
- **Mix points from your own mix** on the Live deck, and **your DJ apps in the collection:** import Engine DJ, Traktor, Serato, VirtualDJ, djay, Lexicon or Mixed In Key and load their cue points.

**New in 2.0.0: Live, DJ decks next to your timeline, and the FX RACK**
- **Live tab:** two or four DJ decks with a platter you can scratch, SYNC, key lock and KEY match, hot cues, loops, beat jumps and a slicer, a mixer with trim, EQ and filter, and a crossfader with its own effects and TRANSITION. It plays the songs of your GlideMix library, with their beat grids, keys and sections.
- **Big waveforms you can drag like a record**, with bar numbers and sections; a tempo dial on each deck shows the section and the bars left.
- **Deck effects:** three FX slots per deck, Pad FX on the pads, and an FX pad: hold and move for a Loop Roll or an effect, up for high-pass, down for low-pass.
- **Stems on the decks:** vocals, melody, bass and drums, separated on your computer in the background. Mute, solo, ACAP and INST.
- **Record your set** as WAV, FLAC or M4A with a track list (.cue and .txt), ready for Mixcloud or SoundCloud.
- **A finished mix on a deck:** Render for Live, then load it from Arrangements in the library.
- **Controllers, keys and Stream Deck** play the decks; crossfader curves and Split cue are in Preferences > Live.
- **Main FX:** one FX RACK replaces Filter, Echo, Reverb, Roll, Build/Drop and Release. MANUAL gives three slots (Filter, Echo, Reverb, Roll or Flanger), INSTANT eight held one-shots (Echo out, Brake, Backspin, Riser, Filter up, Spiral, Filter down, Crush). Saved racks and recorded moves carry over.
- **Your licence covers it:** every Beta version is included.

**New in 1.4.29 (quick fix): Windows starts again**
- **Windows:** 1.4.28 closed by itself at every start once the setup wizard had saved your waveform choice. 1.4.29 reads that setting correctly; your library, projects and settings are kept.

**New in 1.4.28: over 30 fixes, the second round from the full test**
- **Transitions stay as you made them:** a bass swap keeps its type when you drag it, and a cut song (Split, Cmd+D) keeps its transitions on the right pieces.
- **Legendary never rearranges your mix:** switching to it changes the view only; songs move onto lanes only when you pick a number in Lanes.
- **Cleaner MP3s:** MP3s under 192 kbps are limited a little lower so the file stays under 0 dB, and an exported MP3 carries the mix's own tags.
- **Perform:** the time readout shows what the room hears; on a 2-output device the headphone preview never reaches the room.
- **Undo and History:** Main FX plug-ins, transition on/off, presets and S.O.S. extend are one step each, named for what you did.
- **Follow tracks tells you why** it turned on, and double-time matching only happens within 8% of the mix tempo.
- **Each workspace keeps its own waveform look and track view.** Collapse all tracks moved to Cmd+Option+C (Ctrl+Alt+C); Windows Redo also on Ctrl+Y.

**New in 1.4.27: about 50 fixes from a full test of every feature**
- **Crashes and freezes fixed:** quitting with an effect window open, resizing or scrolling songs with cue flags, opening some projects, and a freeze in the library sidebar.
- **Your work comes back after a crash:** the newest session reopens with its Main FX; older unsaved sessions wait at the top of File > Open Recent.
- **Mix Now tells you why** when it can't mix, and a song gets its beat grid as soon as its analysis is done.
- **Songs opened from Finder or Explorer** join your Music Collection and are analysed for the mix.
- **Undo and Redo** bring back transition effects and names, Match keys, the master fader and volume points.
- **Windows:** file pickers open in Documents, and analysis frees its memory when it is done.

**New in 1.4.26 (quick update): Preferences opens at once, rekordbox's own mappings on Windows**
- **Preferences opens at once:** it used to freeze for 10 to 20 seconds while the Controllers page searched for DJ app mappings; that search now runs in the background (0.3 s on our test Mac, 0.5 s on Windows).
- **Windows:** Preferences > Controllers > Import from DJ apps now lists the controller mappings that come with rekordbox (69 on our test PC).

**New in 1.4.25: two decks, a Stream Deck and OSC**
- **Two decks, like a DJ app:** the songs of your mix take turns on Deck 1 and Deck 2. PLAY on the other deck brings its song in from its CUE point, the crossfader fades between the two decks inside a transition, the tempo faders write the TEMPO line, MASTER and HEADPHONES set what the audience and your headphones hear; hot cues A to H, loops and jog wheels too. The Hercules DJControl MIX mapping has all of it, with its lights.
- **The transition mixer from your controller:** each deck's channel fader, HI, MID, LOW, COLOR and KILLs write the transition under the playhead, recorded as you move while the mix plays.
- **Effects from your controller:** transition FX 1 to 4, the first three DJ effects on each deck's song, and Main FX.
- **Stream Deck:** every deck control has a keyboard shortcut; on a Mac, Preferences > Controllers > Stream Deck installs a ready-made Stream Deck+ layout.
- **OSC:** Preferences > Controllers > OSC > Receive OSC (UDP port 8000). Learn your OSC app's faders and buttons like a MIDI controller's, or send to fixed /glidemix/ addresses. Step by step: [glidemix.com/stream-deck-osc-dj-control](https://glidemix.com/stream-deck-osc-dj-control)

**New in 1.4.24: over 130 DJ controllers supported, and S.O.S. hold in Perform**
- **123 ready-made controller mappings:** Preferences > Controllers > Supported controllers, search for yours, click Install and plug it in. Play, Cue, Sync, channel faders, EQ, filter, hot-cue pads, sampler pads (stems) and Reloop drive your mix. Deck 1 is lane 1, deck 2 lane 2. Full list: [glidemix.com/compatible-dj-controllers](https://glidemix.com/compatible-dj-controllers). More controllers are coming.
- **Import your mapping from another DJ app:** VirtualDJ, djay, rekordbox, Serato DJ, Traktor and Mixxx. With rekordbox installed, 38 more Pioneer DJ and AlphaTheta controllers work through rekordbox's own mappings.
- **MIDI learn for any controller, pad box or keyboard:** click MIDI in the toolbar, click a button or knob on screen and move the control. Soft takeover, 14-bit faders, your own Shift.
- **The volume fader moves the song's volume line**, so your moves stay in the mix; each move is one undo step.
- **S.O.S. hold in Perform:** press S.O.S. (Alt+S) while Perform plays: the song's S.O.S. bars repeat until you press it again, then the mix goes on.
- **Cue points:** click a cue's letter in the library to preview from there; Forget my cue points can be undone.
- Thanks to the Mixxx project and its mapping authors: 122 ready-made mappings come from Mixxx's controller library (GPL-2.0-or-later), each naming its authors in GlideMix.

**New in 1.4.23: your own cue points, and adding a song keeps your lanes**
- **Your own cue points on the timeline:** right-click a song > Add cue point here, or select part of it > Add loop cue from selection. Drag a cue's flag to move it (on the beat while SYNC is on), double-click to rename it, right-click it for Hot cue A to H, Memory cue, Color and Delete. Every edit can be undone.
- **Hot cue pads in the Beatgrid editor:** HOT CUES A to H and MEMORY, like a DJ deck, with loop cues when LOOP is on. In the library: right-click a song > Edit Beat Grid and Cues….
- **Your cues belong to the song:** every mix, the library's waveforms, the DAW exports and the rekordbox XML export show them; your DJ app's library is never changed. Beat grid > Forget my cue points goes back. A new **Cues** button hides or shows every cue flag.
- **Adding a song keeps your lanes:** in a mix where songs share lanes, only the new song moves now. Thanks to Marcel for the report.
- **No pause when rekordbox finishes loading:** 653 ms → 21 ms on a small Windows PC with 32,743 songs.

**New in 1.4.22: your mix in Ableton Live, Bitwig Studio and Logic Pro, cue points for every song, an S.O.S. loop on every song**
- **Round trip with Ableton Live and Bitwig Studio:** File > Export to DAW sends the whole mix to Live (a Live Set) or to Bitwig (DAWproject): every song on its own track, warped on every beat, at its place in the mix, with its volume line and the tempo line. Fix beats, bar 1, places or the tempo there, then File > Import from DAW: GlideMix lists what changed and applies it only when you click Apply.
- **Export to Logic Pro:** one 24-bit WAV per track and a tempo file, so Logic's bar lines are GlideMix's bar lines through every tempo change (one way).
- **GlideMix's own cue points:** songs without cue points from your DJ app get up to 8 hot cues, A to H, at the start of their phrases, named and coloured like the phrase ribbon. Your DJ app's cues still win.
- **Cue points go along:** DAW exports carry every song's cue points as markers, and a marker you drag in Live or Bitwig comes back as that song's cue point. The rekordbox XML export and the library waveforms show GlideMix's cues for songs without their own.
- **An S.O.S. loop on every song:** a stretch near the end that loops cleanly, for when you need more time. Right-click a song > Loop S.O.S. to hear it, or Extend with S.O.S. loop to play it once, twice or four times more, on the beat.

**New in 1.4.21 (quick update): bar 1 on close calls, clicks that land where you click, a cleaner volume line**
- **Bar 1 on close calls:** when two places could both be bar 1, almost equally likely, GlideMix now picks the one where the song's first downbeat lands, the way DJ apps count bars. On 164 songs where most of eight DJ apps agreed on a different bar 1 than ours, 52 now match them; on 1,126 other songs 4 got better and none got worse. Songs you already analysed keep their grid until you choose Reanalyze.
- **Clicks land where you click:** zoomed in, with Snap on, a click between two bars used to jump to the nearest bar line. Now the playhead goes exactly where you click, in every workspace. Snap still lines songs up when you move or trim them.
- **Volume line:** dragging a point you added on a flat volume line no longer leaves an extra point at the start of the line.

**New in 1.4.20 (quick update): GlideMix project files, and projects open when you drop or import them**
- **GlideMix projects are .glidemix files:** new projects are saved as .glidemix, so a double-click always opens GlideMix, even with Audacity installed. Your .aup4 projects still open and save as they are.
- **Dropping or importing a project opens it:** drop a project on the window, or pick one in File > Import, and it opens as a project (it asks to save your open one first).
- **Windows: the window keeps its size:** opening a project while GlideMix was already open made a full-size window small and half off the screen. It now stays as it was.

**New in 1.4.19 (quick update): our own beat detector, and projects in folders with accents save again on Windows**
- **GlideMix Beat Detector:** songs are now analysed with our own beat model, trained further on DJ music. In our test on 370 EDM songs it put bar 1 in the right place on 96.5% of them (before: 95.1%), with fewer half or double tempos. Mac and Windows give the same grid. Songs you already analysed keep their grid until you choose Reanalyze.
- **Windows: projects in folders with accents:** a project saved in a folder like "Músicas" failed to save (the file disappeared) or failed to open. Fixed.

**New in 1.4.18 (quick fix): the same beat grid on Windows and Mac, and a GlideMix icon for your projects**
- **Windows analyses like the Mac:** Windows now uses the same full beat model as the Mac, so a song gets the same beat grid and the same bar 1 on both (20 of 20 test songs came out identical). Analysis on Windows takes about 1.5x longer than before. Songs you already analysed keep their grid until you choose Reanalyze. Want the old speed? Turn off Accurate beat analysis in Preferences > Music library.
- **Project icon on the Mac:** saved GlideMix projects (.aup4) show a GlideMix icon in Finder instead of the old Audacity one. Finder may keep the old icon until you restart.

**New in 1.4.17: playlists in your own order, and Keylock saved with the project**
- **Track # shows the place in the playlist:** in a playlist Track # reads 1, 2, 3 in playlist order, with no gaps, also while you search or sort by another column. Click Track # to see the playlist in its own order, up or down. Works for your own playlists and for rekordbox, Lexicon and DJ-app playlists; the tag in the file is never changed.
- **Reorder songs in a playlist:** drag songs up or down (a line shows where they land), or press Cmd+Up / Cmd+Down (Ctrl+Up / Ctrl+Down on Windows). Several selected songs move together; a locked playlist stays as it is.
- **Keylock is saved with the project:** opening a project switches Keylock back to how you made the mix, and the export dialog shows Keylock, so a mix always exports the way you made it.
- **Lexicon playlists in Lexicon's order:** they opened upside down; now they open as Lexicon shows them.
- **Smaller fixes:** a playlist's count updates as soon as you drop songs on it, and Remove from Collection and Library inside a playlist no longer takes other songs out of it (thanks to Marcel for the Track # and Keylock ideas and for testing).

**New in 1.4.16: keylock off on a tempo ramp, and Join**
- **Keylock off follows the tempo line:** with keylock off a song plays like a record on a turntable, speed and pitch together, exactly as the tempo line asks, ramps included. Before, under a ramp it ran ahead of the beat (about 3 s after 5 minutes on a 120 → 130 BPM ramp) and its pitch rose about twice as far as it should. Now every beat lands within 1 ms. Keylock on plays exactly as before.
- **Join keeps your transitions:** join the parts of a split song and its transitions keep their names, so applying them again uses the same transition. Undo, redo, save and reopen keep them too.

**New in 1.4.15 (quick fix): songs stay in sync on a tempo ramp**
- **Tempo ramps stay locked:** when the tempo line ramps (say 125 to 128 BPM over a long mix), two songs in a transition no longer drift apart. Before, each stretched song wandered up to 25 ms around the beat and back, so a transition could be up to about 45 ms out of sync. Now they stay within about 1 ms, in the export and in playback. Mixes without a ramp play exactly as before (thanks to Marcel, who found it and sent click-track test projects).

**New in 1.4.14 (quick fix): same-named songs and the sidebar**
- **Songs with the same file name stay apart:** two songs called "01 - Intro.mp3" on two albums no longer swap beat grid, BPM, key or their name in the exported tracklist. Older projects match such songs by their length when you open them; check bar 1 of those songs and listen through before you export an old mix again (thanks to Marcel for the patch).
- **Playlist changes show at once:** delete, create, rename, lock or move a playlist, folder, crate or smart playlist, and the sidebar shows it right away (thanks to Marcel for the patch).

**New in 1.4.13 (quick fix): library totals for big lists**
- **Every list shows its length:** a list of more than 2,000 songs (the whole Music Collection, a big search, a playlist or a crate) now shows its total length next to the count.
- **Select All:** shows how many songs are selected and how long they play, for the whole list; picked songs read "12 songs selected, 1:23:45" (thanks to Marcel for the patch).

**New in 1.4.12: ten new waveform looks, and M3U playlists both ways**
- **Ten new looks:** View > Waveform colours now also has 3-Band Deck, 3-Band Flat, Spectrum RGB, Spectrum Blue and Spectrum Green, plus five looks drawn in your song's own colour: Detailed, Wiggle, Bars, Cupertino and Sonic Cirrus. All 18 side by side: [glidemix.com/customize](https://glidemix.com/customize).
- **Import M3U from the File menu:** File > Add to Library > Import M3U/M3U8 Playlist…. A song moved since the list was made is found by its artist, title and length (only when exactly one song fits); a song that can't be found stays in the playlist, marked missing (thanks to Marcel, who wrote it).
- **Export your mix as M3U8:** File > Export Songs as M3U8 Playlist… saves the mix's songs in the order they play.
- **Missing songs show:** a song whose file is gone has a warning sign and dimmed text in every list.
- **Library totals:** long totals read in days, and selected songs show how many and how long.
- **Did you know?** On our test Mac, GlideMix fully analyses 288 songs in 4 min 42 s.

**New in 1.4.11: pick your waveform colours, bring in playlists from other apps, samples that stay with their song**
- **Waveform colours:** View > Waveform colours picks the look: Classic, RGB, 3-Band, Spectrum, Blue, Amber, Mono or Pastel. The Music library's overview follows it ("Same as timeline"), or pick its own look in Preferences.
- **Import M3U / M3U8 playlists:** right-click Playlists > Import M3U/M3U8 Playlist…, or drag the files onto the library. Missing files are skipped and counted.
- **Samples follow their song:** delete a song and its sample line goes too (one Undo brings both back); move a song in time or onto another lane and its samples move with it (thanks to Marcel).
- **No more hidden samples:** an older project with a hidden sample line left over from a deleted song opens with it shown, so you can find it and delete it.
- **Did you know?** Every coloured waveform look is drawn from the same bass, mids and highs, measured 150 times for every second of music, so switching looks needs no new analysis.

**New in 1.4.10: undo every effect change, and a timeline that zooms where you look**
- **Every effect change is its own undo step:** a knob, a typed value, a preset, the power button, adding or removing an effect. Undo puts back exactly that change, and the effect window stays open.
- **Redo of an added effect no longer crashes:** undo past an effect you added, then redo, and its knobs work again.
- **The first song fits the screen:** drop the first song on an empty timeline and you see all of it, from bar 1.
- **Zoom keeps the playhead still:** buttons, Cmd/Ctrl + and -, the slider, Cmd/Ctrl + wheel and pinch all zoom around the playhead when it is on screen.
- **Steadier lanes:** changing the lane height keeps the selected song's lane in place, and dragging a song near the top or bottom edge scrolls the lanes.
- **Legendary workspace:** zoomed in deep, songs show their real waveform instead of flat blocks.
- **Did you know?** Four songs playing at once through the fine time-stretcher use about 13 % of one CPU core on our small Windows test PC.

**New in 1.4.9: type a knob's value, and the lines on your songs answer the mouse again**
- **Set a DJ effect knob exactly:** right-click any knob in a DJ effect window and choose "Set value…" to type the number the knob shows (commas and dots both work), or "Reset to default" (thanks to Marcel).
- **FX button follows the effects panel:** the FX button lights up on the song or the Master whose effects the panel shows.
- **Lines on songs work with the mouse again:** hover cursors and the value label are back, and a point you click stays lit (thanks to Marcel).
- **Plug-in check asks once:** a plug-in reported twice no longer brings the validation window back at every start.
- **Did you know?** Opening a rekordbox XML with 35,054 songs takes about 3 seconds on our Windows test PC.

**New in 1.4.8: talk over your mix live, stems that show themselves, shortcuts that warn you**
- **Voice Over MIC during Perform:** press MIC on the Main FX tab while you perform and your voice goes out of the audience outputs 1 to 13 ms behind the mic (in our tests), with the music dipped by the MUSIC knob. Each take lands on the Voice Over track where you spoke.
- **Stems show their own waveform** in the Legendary workspace (Drums, Bass, Vocals and Other).
- **Shortcuts warn you:** a key that another command already uses now always asks first (thanks to Marcel); Reset to default keeps keys two commands share on purpose, like Shift+Left.
- **Did you know?** "Sounds like" scores a 38,500-song library against the selected song in about 15 ms on our Mac.

**New in 1.4.7: effects while the music plays, an export that checks itself, a library that keeps up**
- **Effects while the mix plays:** add, replace, remove or switch an effect on or off on a song, a stem or the Master; it fades in over 10 ms, no click, no gap. Master effects that are on light up purple.
- **Every export is checked** for dropouts and broken samples; "Check the saved file" reads the file back and compares it with the mix.
- **Analysis stays out of your way:** two songs at a time while the mix plays; Analyze on a 38,000-song library no longer freezes the window; Lexicon DJ lookups about 100 times faster.
- **Quicker:** a double-clicked or dragged song goes in at once; switching workspace takes about 0.6 s instead of 1 s; effect windows open about 0.1 s sooner.
- **Shift+S / Shift+M** work everywhere, also right after typing in the library.
- **Fixed:** no freeze when you change an effect while the mix is paused; a narrow Tracks column fits its buttons and knobs; undo in the middle of the track list no longer reloads every track (thanks to Marcel).
- **Did you know?** GlideMix exports a 6-hour, 105-song mix in about 9 minutes on our Mac, around 40 times real time, through its true-peak limiter.

**New in 1.4.6: smooth playback on big mixes, faster drops, no crash on Quit**
- **Big mixes play smoothly:** the Master row draws only the part you see, in the background, and after an edit only what changed (it used to redraw the whole mix after every edit, and the playhead jumped).
- **No dropouts:** the songs' audio is read before it is needed and the sound runs ahead of everything else on the computer.
- **Drag many songs onto the timeline:** they go in like Load to Project, with progress and Cancel, about three times faster.
- **The view after loading** shows the songs you loaded.
- **Master row:** shown while the Master has a plug-in; its eye hides the lane, and a new **Master** button in the toolbar hides the whole row on small screens.
- **No crash on Quit** while the Master row was drawing.

**New in 1.4.5: DJ effects with their own windows, a Master row, knobs that follow automation**
- **DJ effects with windows of their own:** big knobs, lit buttons and a screen that shows what each effect does. New: DJ Filter, DJ Echo, Chorus and Limiter.
- **BuildDrop and LiftLab by GlideMix Studio** as DJ effects: build-ups, drops, drum pads and risers that follow the mix's tempo.
- **Master row:** the whole mix as one waveform under your tracks, with the Master effects' lines to draw and bend.
- **Knobs follow their automation** in DJ effects, VST3 and Audio Units, while playing and when stopped.
- **Editing while the music plays:** a lane click can mark the spot; Shift+S / Shift+M solo or mute the song under the mouse; Duplicate puts the copy under its song.
- **Big mixes play smoothly again:** the playhead and meters no longer stutter on mixes with many songs and EQ lines (a 1.4.4 slowdown).
- **Thank you, Marcel Moch** (Marc Mont on Discord), for the testing and fixes behind many of these.

**New in 1.4.4: consolidation, a cleaner, steadier GlideMix**
- **Fixes the bugs in the app** found in a full review: shortcuts, undo and redo, menus, start-up and more.
- **A big clean-up under the hood:** old unused code removed, a quicker start.
- **Mac:** macOS 13 or later.

**New in 1.4.3: songs that stay on the beat, smarter key matching**
- **SYNC keeps every song on the beat**: dragged songs move by whole beats (Snap off) or lock to the Snap grid; a song off the beat shows "120 ms off the beat" in its header, and one click fixes it.
- **The next song, by energy**: Match and Related can hold the energy, lift it or calm it down, list safe keys first, and with Keylock off judge keys as they will really sound at the mix's tempo.
- **Key advice in every transition** (safe, a lift, careful or a clash), and the **Beatgrid editor tells you when your DJ apps disagree** on tempo, bar 1 or offset, with one click to take theirs.
- **Serato cue points** straight from your music files; Mixed In Key found on Windows; **Preferences redone** (sidebar, search, every setting explained, changes apply at once); Main FX modules and plug-ins in any order; no more freeze on start/stop on the Mac; big mixes load about twice as fast.

**New in 1.4.2: Main FX and tighter grids**
- **Main FX**, a new tab for the whole mix: filter, echo, reverb, roll, a Scene pad, Isolate, Build/Drop, Release and Pads, your own VST3/AU plug-ins and a mic for voice over. Press REC and play: your moves go into the mix and the export. For everyone, the demo too.
- **Click anywhere in the lanes** to move the playhead, also while the mix plays; it lands on the lines you see.
- **Beat grid from**: GlideMix's own analysis (the default) or your DJ app: rekordbox, Serato, Lexicon, Traktor, Engine DJ, VirtualDJ or Mixed In Key. **Mixed In Key** joins the DJ apps in the Library (key, energy, grids, cue points, even from the music files alone); **cue points** come from your DJ app.
- **One tempo level** for every grid (hip-hop, R&B and reggae at the half tempo DJs count); sections sit exactly on the bars; Serato grids from FLAC, M4A, AIFF and WAV; on small Windows PCs stretched songs now sit exactly on the beat.

**New in 1.4.1: big mixes, fast**
- **Delete many songs at once** without the wait: all 200 songs of a mix in under a second (it took over half a minute); Undo brings them back at once.
- **Adding songs to a long mix** is about three times faster (20 songs onto 237 in 8 s instead of 26), and removing one closes the gap quickly.
- **Fixed:** a crash on File > New followed by File > Open recent; File > Open recent on the Mac now fills during the session.
- **New projects start at 120 BPM** instead of the last mix's tempo; Legendary's Load to offers 2, 4, 6 or 8 lanes.

**New in 1.4.0: the Legendary workspace, and a whole crate on the timeline in seconds**
- **Legendary workspace** for everyone who misses MixMeister: half waveforms with beat stripes, songs dealt over 2-8 lanes (Lanes button), Snap from 8 measures to a sixteenth on the beats of the song under the mouse, and Fade and cue next while performing.
- **Load to > Project** puts every song on the timeline at once; the sound fills in within moments. Each song is decoded once into the **song cache** (Preferences > Music library > Song cache, 10/30/100 GB), so loading it again is instant and project files stay small.
- **Load to > 2-10 lanes**, every song joining the mix IN on the previous OUT, a Building your mix card with Cancel, and no long freezes on slower PCs.
- **Project tab** works like a playlist (multi-select, drag, Delete closes the gap); rate with the number keys 1-5; transitions keep the lines you drew.
- No click on stop or pause; messages open on GlideMix's screen; the microphone opens only for recording, input monitoring or the record meter.

**New in 1.3.14: big mixes load without freezing, lines like MixMeister**
- Loading 100-200 songs at once comes in at a steady pace instead of freezing the app longer with every song.
- Volume, EQ and plug-in lines: no dot under the mouse; an up-down arrow with the value; drag moves the stretch between two points, a click moves the playhead, a double-click adds a point that stays.
- Join no longer crashes; plug-ins work straight after Validate; removing an effect removes its lines; VST3 wet/dry lines ramp instead of stepping.
- Deleting a piece of a song no longer shifts the rest of the mix; undo keeps your zoom and scroll.

**New in 1.3.13: GlideMix Studio, fast editing and a new workspace look**
- GlideMix is now **GlideMix Studio**. Library, settings and licence stay as they are.
- **Editing is fast again** in big libraries: a library lookup now uses an index (edits froze for seconds with 100k songs). Backups are written when you pause; covers load in the background.
- **Studio grid:** bars, beats and finer lines in three strengths, phrase shading in 16 / 4 / 1 bar blocks (inside the songs too), a ruler in bars, one calm Charcoal canvas, rows that light up under the mouse.
- **Waveform size** button next to Reset view (20-150 %, picture only).
- **Creative set:** 43 new colours; new tracks get them round the colour wheel. Inter font, new faders, knobs that grow with the track.
- **Search** in Add effect and in Preferences. **No stray points**: add with a double-click, right-click or V / B / M / T / C. **Undo** for tempo points, volume and pan. **Snap off** means free.
- Fixes: solo after deleting a track, tracklist times after a muted intro, stars in Related.

**New in 1.3.12: a second window no longer crashes GlideMix on the Mac**
- Opening a second window on a Mac could close GlideMix without warning in 1.3.10 and 1.3.11. Fixed.
- The note about text expanders now waits until Getting started is closed, and **Library scan finished** shows once after you add a folder.

**New in 1.3.11: a click on a line adds a point again**
- A click on the volume line or on the Low, Mid, High and Color lines adds a point, also when the song is selected (in 1.3.10 it often left only a tiny dot). Press and drag still moves the line; a small wobble of the mouse no longer counts as a drag.
- Every volume point stays visible, also one on a flat stretch.

**New in 1.3.10: EQ lines the MixMeister way**
- **LOW, MID and HIGH boost too:** the knobs run from **−50 dB to +10 dB**, straight up = no change, and pointing at a knob shows its value. Old mixes sound exactly as before.
- **Points with a key:** point at a song and press **B** (Low), **M** (Mid), **T** (High), **C** (Color) or **V** (Volume). The point lands under the mouse and that line comes to the front. With the mouse only: right-click the line > **Add point here**.
- **Every point has its menu:** Set value in dB, straight or S-curve line, Delete. Drag the line between two points to move that stretch; Delete removes the point you just clicked. Click a name under a knob for that line alone.
- **Text expanders** (Typinator and friends) can no longer delete a song with their Backspace on a Mac; GlideMix tells you once when one is running.
- **Fixed:** Delete on a song header could quit GlideMix. New songs open a little taller, so the knob names fit.

**New in 1.3.9: EQ knobs on every song**
- **LOW, MID, HIGH and COLOR knobs** in every song's header, ringed in their line's colour. In the middle nothing changes; turn one and that band's whole line on the song moves, keeping its shape. COLOR: low-pass to the left, high-pass to the right. Double-click a knob to put it back in the middle.
- **All four lines at once:** the automation button in front of LOW shows the Low, Mid, High and Color lines on the song together, and you drag any of them straight away, like the volume line. The line nearest your click is the one you grab.
- The shading shows what each line takes away (**Preferences > Waveforms** turns it off). **HIGH is blue** now, so it never looks like the volume line.
- With the effects panel open, the song header keeps every button visible.

**New in 1.3.8: keys that mix, and a mix you can rate**
- **Match keys.** A button next to Follow tracks (and **KEYS** in the toolbar): a song whose key clashes with the song before it moves to a compatible key, at most 1 semitone (2 in **Preferences > Transitions**). It flashes amber when a song you place clashes. Songs you transposed yourself are left alone.
- **Rate mix.** Open a playlist and click **Rate mix** in the library: every song gets stars for how well it flows into the next one (keys, tempo change, energy, intro and outro, vocals) and the reason why.
- **Auto-Keylock:** with Keylock off, songs played far from their own tempo can keep their pitch (**Preferences > Transitions**, off by default).
- **Honest keys with Keylock off:** a song sped up 6 % sounds a semitone higher, and the key on the clip now says so.
- **Beat window:** the loop no longer crackles, and a new pattern or Random takes over at the end of the loop while it keeps playing.

**New in 1.3.7: loops, colours and your workspace**
- **Cmd+D loops, Ableton style.** Drag over a beat, a bar or a phrase and press **Cmd+D** (**Ctrl+D** on Windows): it repeats right after itself and the rest of the mix moves later, so your next transitions stay in place. Inside a transition the next song moves with it.
- **Workspace background:** Charcoal or Grey behind your songs, whatever the theme (**Preferences > Appearance**).
- **Any colour:** a bright row on every palette, a **+** button for your computer's own colour picker, and palettes stay open so you can try colours one after another.
- **Intensity works again,** also with Transparent clip background on: fade a song's colour box, the dark waveform stays. See-through works with the Color waveform.
- A hidden sample line stays hidden when you zoom the lanes.

**New in 1.3.6: your anchors, your timeline, your toolbar**
- **IN and OUT anchors belong to the mix.** Moving an IN or OUT in one mix no longer moves that song in your other mixes. Right-click an IN or OUT flag and choose **Use these anchors in new mixes** to make them the song's starting point; **Reset anchors** goes back to them. Saved mixes play exactly as before.
- **Transition pills on or off.** The new **PILLS** toolbar button (or **Preferences > Transitions**) gives a clean, MixMeister-style timeline; transitions and their volume fades keep working.
- **Your toolbar, your way.** Right-click a button > **Remove from Toolbar**; **Customize Toolbar** shows every button, in any order, or start from an empty toolbar.
- **Stems engine on Windows:** the install no longer stops on a folder link left by an earlier install.

**New in 1.3.5: fixes from your reports**
- **No more slow-motion mixes.** A song whose beat map went double time in one spot (a breakdown) no longer plays that part at half speed: the bad stretch is evened out, and the Beatgrid editor tells you where and how far off it was. Mixes saved with an earlier version play exactly as before; new mixes, and songs you add to an old one, get the fix.
- **Stems engine on Windows with OneDrive:** the install no longer stops at step 3 of 4.
- **Samples stay on their sample line** when you drag them.
- **Reverse on many clips:** no error per clip, Cancel stops at once and undoes it all, and with 4 or more whole songs it asks first.

**New in 1.3.4: fixes and small improvements**
- **Fixed a crash** that could happen a few seconds after the first start following an update.
- **Double-time songs: your choice.** A song matched double-time (125 BPM in a 174 BPM set) no longer turns Follow tracks on by itself: Follow tracks blinks and the bottom bar explains how to play it at its own tempo.
- **The DJ clock makes room for your project's name** at big interface sizes and on narrow screens.

**New in 1.3.3: polish and fixes**
- **Your project's name is on the Project tab.** Click it (or right-click) for Save, Save as, Rename and Delete. On the Mac the title bar no longer repeats it.
- **A DJ clock that keeps still:** a new phrase (Intro to Chorus) or 10 to 9 bars no longer pushes the other readouts around.
- **No lag after a beat grid edit:** only the edited song is re-read, not the whole library.
- **Adjust BPM reaches your project:** halving or doubling a song's BPM in the library updates its grid in the open project right away.

**New in 1.3.2: bugfixes and UI improvements, better stems for Mac and Windows**
- **Stems install on Windows works**, also with OneDrive running (it stopped at step 2/4 or at the very end before).
- **When a stems install can't finish, GlideMix says why:** no internet connection, not enough disk space, or OneDrive in the way. A half-done install left by quitting is cleaned up at the next start.
- **The view stays put after Separate stems** and Split into stems: the stem lanes appear under the song, no jump.
- **A steady DJ clock:** the readouts and the bottom bar no longer wobble while they count.

**New in 1.3.1: a proper welcome, any size you like**
- **Getting started, done right:** the first start walks you through how your songs look (transparent single wave, single wave on colour, dual, colour waveform), your music folder and analysis speed, the stems engine, Keylock, key notation and the DJ clock, and your plug-ins (your own VST3 folders and a scan). Skip setup on any page; **Help > Show onboarding** opens it again with your current settings.
- **Interface size 50-200 %:** View > Interface size, or the slider in Preferences > Appearance (100 % in the middle). Restart now applies it.
- **Long mixes don't lag any more:** the DJ clock works out the songs once instead of twenty times a second.
- **Real tempos:** a song mixed double-time (125 into 175) reads 125 on the tempo line, the clock and the bottom bar.
- **The tempo line and Follow tracks are saved with the project.**
- Fixed: transition names lost on save; the DJ clock now fits the header at any size; "1 bar left".

**New in 1.3.0: every kick on the beat**
- **Songs stay on the beat all the way through:** songs that drift (live drummers, disco, old records, edits) are bent onto the grid beat by beat while they play, like Logic's Smart Tempo. GlideMix takes the best beat map it can find (Serato's, its own, Lexicon's), and the waveform is drawn bent so the kicks sit on the lines. Nothing to do: just drag songs in.
- **Bars and beats:** the ruler counts bars and beats, and the grid runs inside the songs. **View > Transparent clip background** (or right-click > Color > See-through) shows it behind the waveform.
- **Export each track separately:** File > Export audio > Type, one file per track, all the same length, ready for any DAW.
- **A DJ clock:** song time left, bar and beat, phrase and bars left, countdown to the next mix, tempo and stretch, mix length and memory. It follows the audience during PERFORM and flashes red before the next mix. The small arrow next to the clock > Show picks what you see.
- **The mix at a glance** in the bottom bar: tempo, your selection in bars, songs and tempo range, and how many transitions are in keys that mix.
- **Reanalyze** in the library (plain, constant BPM or variable BPM) uses GlideMix's own grid instead of your other apps'.
- Tighter grids from rekordbox and Lexicon on MP3s, a fix for a crash when zooming in, and Show in Explorer on Windows.

**New in 1.2.9: make your own beats**
- **Beat:** press BEAT on a sample line for a step sequencer of your own one-shots: 16 steps a bar (or 32, or triplets), 1 to 16 bars, MPC swing, choke groups and a per-step graph for velocity, pitch, pan, timing, rolls, length, reverse, drive, filter and reverb. Put on sample line renders it as one loop that follows the song tempo; Edit beat opens it again.
- **Beat starter:** 18 genres or Random fill the rack from your own samples with the genre's groove and tempo; dice, lock, new groove, tune to the song's key, save your own patterns.
- **Right-click a sample or song on the timeline:** Show similar sounds, Add compatible sound, View pack, Resample, Send to Beat, Create variations, Split into stems, Show in Finder, Export audio, Consolidate, Disable.
- **Hide the sample line completely** with the eye inside the SAMPLES button.
- **Library:** every Lexicon column (remixer, label, danceability, popularity, happiness...) and the file's own dates and size on the drive.

**New in 1.2.8: samples and stems**
- **Samples tab:** add your sample and sound-effect folders; find samples by category, pack, BPM and key; loops preview at the tempo of your mix.
- **A sample line under every song:** press SAMPLES on a song and drag samples onto the line under it. Loops land on the bar and follow the song tempo, one-shots land where you drop them, nothing already there gets cut.
- **Save as sample:** select part of any song, right-click, and keep it as a WAV named with bars, BPM and key.
- **Stems of a selection:** save the drums, bass, vocals or other of just that part as samples, or change the mix itself: remove a stem from that part only, or split it onto four stem lanes. One undo brings it all back.

**New in 1.2.7: the MixMeister fade**
- **Volume Fade** is the new default transition: the playing song stays full up to its OUT, slides to half volume over 8 bars and cuts; the next song starts on its IN at half volume and rises to full.
- **Move an anchor, the mix follows:** drag an OUT or IN and every song after it moves along; the fade is redrawn from the new spot.
- **Right-click an IN or OUT flag** to switch between Volume Fade and the GlideMix transition (crossfade + bass swap), or turn it off.
- **See the silent part:** before the IN and after the cut the song is drawn faintly, so you see where you are while you move the IN.
- **Sounds like in the main library:** sort any list by how much it sounds like the song under the playhead.
- **Fixed:** Del / Backspace delete a song every time and take its empty lane with it; new lanes come in at the same height.

**New in 1.2.6: songs that sound alike**
- **Sounds like:** every song gets a small sound fingerprint when it's analysed (its tone, brightness, bass and groove, from the main part of the song, not the intro).
- **Related** compares the song **under the playhead** with all the others: among the songs whose key and BPM mix, the ones that sound most alike come first. The new **Sounds like** column says how alike: 85 % means more alike than 85 % of your library. Move the playhead to another song and the list follows.
- Songs analysed before get their fingerprint once in the background (a few hours for a big library); it waits while music plays.
- **LED meter** above the clock: a light show of what the audience hears, red lows to violet highs. Right-click to hide it.
- **Loops live under the ruler:** drag in the strip under the time numbers to loop, click the loop to turn it on or off. A click on the numbers just moves the playhead.
- **Audio setup** and **Music library** moved to the top right, beside the Workspace picker.

**New in 1.2.5: edit like in your DAW**
- **Ableton keys:** **Z** zooms to the selection and **X** goes back step by step, **⌘/Ctrl+E** splits, **⌘/Ctrl+L** loops the selection, **R** reverses, **⌘/Ctrl+1–4** narrow, widen, triplet and snap the grid. Some keys moved: Split was ⌘I, Record is now **F9**, Rename is **⌘/Ctrl+R**.
- **Tidier right-click menus** in Ableton's order: edit, zoom, split, loop, crop and reverse, **Cut / Paste / Delete time**, and a **Grid** section (1 bar to 1/32).
- **Thin automation lines** like Logic's, with the value beside each point: dB on volume, % on effects, BPM on the tempo line.
- **Icon toolbar:** icons only, grouped by job in capsules; hover a button to read what it does.
- **⌘/Ctrl+A** selects all songs while you're in the library, the whole timeline when you're there.
- **Fixed:** a crash when zoomed in close enough to see single samples.

**New in 1.2.4**
- Library preview fixes.

**New in 1.2.3: no more freezes, plus a few wishes**
- **No more long freezes** after a beat grid change, adding songs or at start, with a big library and many smart playlists: the smart playlist counts now run in the background.
- **IN and OUT from the keyboard:** select a song, put the playhead there and press **⌥/Alt+I** or **⌥/Alt+O**.
- **Rename a project** from its … menu on Home; the **Related tab's search box** narrows the related songs; on Windows, Task Manager shows the real version.

**New in 1.2.2: your plug-ins play along**
- **Tempo-synced plug-ins follow the beat:** loopers, tape stops, beat gates and beat FX now get the tempo (tempo lane glides too), the beat and the bar from GlideMix, VST3 and Audio Unit, on Mac and Windows.
- **AIR plug-ins no longer crash GlideMix** (AIR Compressor, AIR Enhancer and others that bring their own Qt, Serato Hex FX too; Mac).
- **No crash when quitting** with plug-ins like TimeStop or Hyperlift loaded.

**New in 1.2.1: your own toolbar**
- **Customize the toolbar like Safari:** right-click the toolbar (or click its gear) and drag buttons in, out and along it. Space and Flexible Space, a default set to go back to, and the choice of icon and text, icon only or text only, with new GlideMix icons.
- **Key column your way:** plain text, coloured text or coloured badges (Preferences > Music library).
- **Fixes:** tooltips show their text again, submenus open as you point at them, the transition dot at a clip's edge moves the line's start or end instead of adding dots, track headers line up with the timeline, no flashing in the library while songs are analysed.

**New in 1.2.0: a new look**
- **Modern and rounded:** every panel is its own rounded card, buttons are pills that turn purple when on, menus and lists are slightly see-through with a soft blur behind them.
- **A display at the top:** the clock, plus the key, energy and place in the mix (song 2 of 4) of the song under the playhead, processor and disk use, and a light that is green while playing.
- **Toolbar in groups:** play controls, editing tools, SYNC/TEMPO/ENERGY/KEYLOCK, LINK/PERFORM and MIX NOW/ARM each in their own capsule.
- **New knobs and faders:** flat knobs with a thin arc in the channel's colour, slim faders with see-through glass caps.
- **Library toolbar on top:** New, All, Select All, Analyze, Match and Related in one row with the Key Wheel; the search below them.
- **Light theme in GlideMix purple.**

**New in 1.1.33: Match, Related and Charcoal**
- **Match:** a button in the library. The Key cell turns green for songs that mix with the song under the playhead (BPM within a few percent, keys that fit), in every list, and it follows the playhead.
- **Related:** a tab with the songs that go with the song under the playhead, every column there, same key first, then the closest BPM.
- **One set of rules for both** (the gear next to Match): BPM ± %, half and double tempo, key, energy, year, date added, history, same artist, genre, composer, remixer, label or colour, rating stars, comment, any tag column, file format.
- **Charcoal:** a darker look. With Follow system theme on, a dark Mac or PC gets it by itself; the previous dark theme is now called Grey.
- **Sorting:** a third click on a column header goes back to the list's own order. New projects open on the Music library tab.

**New in 1.1.32: a faster library**
- **Your whole collection in the song list,** not 2000 songs at a time: scroll to the end, sort and search without waiting, even with 40,000 songs. The same for rekordbox XML, Lexicon and your other DJ apps.
- **Select All means all:** Analyze and the other actions reach every song; never-analysed songs go first and the Analyze count goes down as they finish.
- **Import from Rekordbox XML** shows a small window with its progress and what it found.

**New in 1.1.31: no more freezes with network drives**
- **Windows:** a mapped network drive that was offline or not ready made GlideMix freeze for up to 40 seconds, again and again. Drives are now checked in the background, and only local ones (internal, USB, SD card).

**New in 1.1.30: crash fix**
- **Mac:** hovering a track's volume fader no longer closes GlideMix; the fader's value tip shows again above the cap and follows it while you drag.

**New in 1.1.29: waveforms like the Beatgrid editor**
- **Waveforms:** the timeline and the library draw every song with the same colours and shape as the Beatgrid editor: pink and red kicks, blue hi-hats.
- **Your DJ apps on every drive:** Engine DJ, Serato and VirtualDJ libraries on an SD card or USB drive are read too.
- **Preferences > Library:** show or hide each DJ app, and add a folder if an app keeps its library somewhere else.
- **Stems:** a song split into stems has one transition pill; every change reaches the song and all its stems.

**New in 1.1.28: Ableton Link and your other DJ apps**
- **Ableton Link:** the LINK button shares your mix's tempo, beat and play/stop with Resolume, TouchDesigner and other Link apps.
- **Engine DJ, Traktor, Serato, VirtualDJ and djay** show in the library, and their beat grids and keys are used instead of analysing again. Mixed In Key's key and energy are read from the comment.
- **Low, Mid, High and Color** buttons in every track header: a quick bass cut anywhere in a song is one click away.
- **Library:** past 2,000 songs, Back after Show in Library, saved searches as smart playlists, columns for any file tag, Export as M3U8.
- **Automation:** type an exact value for a point, and move several points at once.

**New in 1.1.24: your mix wears your artwork**
- **Artwork**: choose a photo in the Metadata editor and it goes into your exported file, together with the title and artist tags.

**New in 1.1.22: big mixes stay usable**
<p align="center">
  <img src="assets/project-tab-library.jpg" alt="The GlideMix Project tab with the library's columns: cover art, waveform, artist, key, BPM with stretch, energy, duration and rating, with the transition pinned on the right" width="100%">
</p>

- **The Project tab looks like the library**: cover art, waveform, key, genre, energy, duration and rating for every song in your mix, with the transition pinned on the right.
- **Load a whole range**: Shift-select songs in the library, right-click, Load to > Project. They join the end of the mix in the same order, each one blended into the next.
- **Reset view** in front of the zoom sliders puts lanes back at their default height with the first songs readable. Lanes and headers stay together at 30 songs and more, and you keep your place when lanes change height.
- **What's new** after each update: GlideMix tells you what changed the first time it starts.

**Your mix as a playlist**
<p align="center">
  <img src="assets/project-tab.jpg" alt="The GlideMix Project tab: the songs of a mix listed in order with BPM, key and transition, above them the songs on the timeline, each IN on the previous OUT" width="100%">
</p>

- The **Project tab**, next to Music library, lists your mix in order, with the transition into the next song on every row.
- **Drag a row to reorder**: every song snaps in, IN on the previous OUT, the lanes follow, and one Undo puts it all back.
- **A song added from the library always lands linked**, and deleting a song closes the gap. **Click a row** and the timeline zooms to that song.
- **Smooth blends by default**: the new song fades in and is at full volume on its IN, the old one leaves after its OUT, and the bass changes hands right there.

**Your music, analysed like a DJ app**
- **Tip for rekordbox and Lexicon users:** analyse your whole library there first (rekordbox: BPM/Grid, KEY and Phrase on), then open it in GlideMix. Those songs come with their beat grids, keys, cues and phrases and need no analysis at all; GlideMix only analyses songs those apps don't know.
- Tempo, beat grid, musical key (key wheel) and song phrases (intro, chorus, drop, outro), shown right on each song.
- Uses the analysis you already have: songs analysed in **rekordbox** or **Lexicon** take their beat grids and keys from there, in seconds.
- Reads your **rekordbox XML** and your **Lexicon** library, with their playlists.
- **Energy 1–10** for every song, like Mixed In Key and Lexicon (Lexicon songs keep Lexicon's own), shown as LED blocks in the library.
- Keys as **coloured badges** in the key wheel's colours, and five-star ratings like rekordbox.
- **Watch folders**: copy or download a song into your music folder and it appears in the library a few seconds later, already analysed.
- **Cue points** on the library waveforms, like rekordbox.
- **Find Duplicates** (best copy first) and a **Smart Playlist generator** (one per genre, key or energy level).
- **Ratings, colors and Edit Tags** like in rekordbox: stars, rekordbox's 8 track colors, and right-click → **Edit Tags…** for one song or many. Tags are saved into the music files, so rekordbox and Lexicon see them after re-reading the tags.
- **Smart Playlists**: playlists that fill themselves from rules (genre, BPM, key "mixes with", rating, color, date added…), from your collection, Lexicon or rekordbox, like rekordbox's Intelligent Playlists and Lexicon's Smartlists.
- **Export** any playlist to a folder (songs in order, a track list and an .m3u8), or your whole collection to a **rekordbox XML** for rekordbox and Lexicon. Songs without cue points get hot cues where their phrases start (Intro, Chorus, Outro…), ready for CDJs.
- **Key wheel**: click a key on the wheel and the library shows only the songs in that key; click more keys to add them. Perfect for harmonic mixing.

<p align="center">
  <img src="assets/library-detail.jpg" alt="The GlideMix library: key wheel, colour waveforms with cue points, key badges, energy blocks and star ratings" width="100%">
  <br><i>The library: colour waveforms with cue points, key badges, energy blocks and ratings.</i>
</p>

<p align="center">
  <img src="assets/keywheel.jpg" alt="The GlideMix key wheel: 8A selected, the library showing only songs in 8A" width="100%">
  <br><i>Click 8A on the key wheel: only songs in 8A are left.</i>
</p>

**Find the next song fast**
- **Search terms** in the search box: `bpm:128`, `~bpm:128` (near 128) and `key:8A`, in any key notation (8A, 1m, Am).
- **Search related Tracks:** right-click a song and search by its artist, album, title or key. The search shows on the key wheel or in the search box, and one click clears it.
- **Preview without loading:** hover the cover art and click play, click the waveform to jump.

<p align="center">
  <img src="assets/search-related.jpg" alt="The GlideMix library: the right-click menu on a song, with Search related Tracks at the top" width="100%">
</p>

**Mixing on a timeline**
- Drag songs from the library onto the timeline, or double-click to add them at the end of the mix.
- **Sync**: every song stretched to the mix tempo and locked to the bar. **Keylock** keeps the pitch.
- **Songs that jump off their beat grid** (stitched demos, edits, mashups): right-click the song → **Split at grid jumps**, and it is cut where the beats move with the later part slid back onto the bar, so the metronome and your other songs stay on the kicks.
- **IN / OUT** markers snap the next song into the previous one's outro.
- A **tempo line** for tempo changes across the mix; songs follow it. Tempo changes glide in an **S-curve**, smooth at both ends like a hand on the pitch fader (or straight, your choice per point).
- **Energy of the mix** drawn like a row of level meters behind the tempo line: green when calm, yellow as it builds, red at the peak. See how your set builds and where it drops.
- **Mix Now** pulls the next song in at the next bar.
- **Loops and repeats like Logic and Ableton**: drag across the top of the ruler to loop a section, right-click a selection for **Loop** or **Split**, and press **Cmd+D** (Ctrl+D) to repeat the selection right after itself, in whole bars with Sync on.
- **Transitions** you build yourself: crossfade, fade, bass/mid/high swap, filter sweeps, risers, echo or reverb outs, each fade with its own shape (equal power, linear, S-curve, early, late).
- **Transition effects** added in the transition panel act inside the transition only, each with its own on/off, amount and remove. **Right-click a transition's pill** to switch it off (grey) and back on.

<p align="center">
  <img src="assets/energy-view.jpg" alt="The energy of a GlideMix mix as level-meter bars above the songs, with the yellow tempo line on top" width="100%">
  <br><i>The energy of the whole mix, green to red, with the tempo line on top.</i>
</p>

<p align="center">
  <img src="assets/legendary.jpg" alt="The GlideMix Legendary workspace: twenty songs dealt over eight lanes, each a half waveform with beat stripes" width="100%">
  <br><i>The Legendary workspace: a long mix dealt over eight lanes.</i>
</p>

**Colour waveforms**
- **HD colour waveforms** on the timeline and in the library: **bass red, mids green, highs blue**, each drawn as its own layer. A drop shows red and pink, a breakdown blue, vocals and leads green.
- Zoom in to single beats: the grid, the phrases and the cue points stay on the song.
- **DJ style** (RGB on black) or **Classic** in the track colour. New songs open in **single wave**: one waveform in half the height, so more of the mix fits on screen.
- **View → Track view** shows every song at once as Waveform, Spectrogram, Multi-view, Half-wave or Single wave (also in Preferences → Waveforms); right-click a song or its track name for **Color** and **Track visualization** of that track.

<p align="center">
  <img src="assets/waveform-detail.jpg" alt="A GlideMix colour waveform close up: kicks in red, a breakdown in blue, vocals in green, with phrases underneath" width="100%">
  <br><i>Close up: the chorus in red and blue, the breakdown, then the vocal part in green.</i>
</p>

**A DJ mixer for every transition**
- Open a transition as a **2-channel mixer laid out like a Pioneer DJM**: CH 1 is the song going out, CH 2 the song coming in.
- **HI / MID / LOW with KILL**, a **COLOR** filter knob and a **channel fader** per channel; a **crossfader** with **Smooth / Constant / Cut** curves.
- **BEAT FX**: Echo, Reverb, Roll, Brake, Tape stop, Riser and Sweep, with **LEVEL/DEPTH** and a big **ON/OFF**.
- Press **REC**, play, and ride the knobs: every move is written into the transition as automation.
- Pick it in **Preferences → Transitions → The transition pill opens: The DJ mixer**. The classic transition window stays.
- Or keep the **classic transition window**: its knobs and VOL fader change the sound while you turn them, record the move while the mix plays, and each move is one undo step.

<p align="center">
  <img src="assets/mixer.jpg" alt="The GlideMix transition mixer: two channels with EQ, kills, COLOR and faders, a crossfader and BEAT FX, open over a mix" width="100%">
  <br><i>The transition as a DJ mixer: kill the bass of the song going out, set the crossfader, switch on an echo, and REC it into the mix.</i>
</p>

**Effects and automation, the Ableton way**
- Built-in DJ effects: filter, echo, reverb, risers, sweeps and more.
- **Automation for any knob of any plugin**, drawn right on the song: click to add a point, drag it; new ramps glide in an **S-curve** (right-click a point for straight), hold **Option** to bend a ramp into a curve. Each knob has its own colour, and all of a song's lines show at once.
- **Arm** and record: move a knob while the mix plays and GlideMix writes the move into the line. Let go, and the line plays on as it was.
- Optional **own lane** per parameter under the track, as in Ableton.

<p align="center">
  <img src="assets/auto.jpg" alt="Automation in GlideMix: a volume line drawn as smooth curves on a song, with the waveform following it" width="100%">
  <br><i>A volume line drawn as S-curves: the waveform follows it.</i>
</p>

**Your plugins: VST3 and Audio Unit**
- Use the plugins you already own: **VST3** on macOS and Windows, **Audio Unit** on macOS.
- Put them on a song, on a stem or on the whole mix, with as many in a row as you like.
- Open the plugin's own window, or tweak its knobs inside GlideMix. Every knob can be automated and recorded like the built-in effects.

<p align="center">
  <img src="assets/plugins.jpg" alt="Plugins in GlideMix: FabFilter Pro-Q 4 and Sugar Bytes Turnado open on a song" width="100%">
  <br><i>FabFilter Pro-Q 4 and Sugar Bytes Turnado open on a song, each knob ready to automate on the clip.</i>
</p>

**Stems**
- **Separate stems** splits a song into **drums, bass, vocals and other**, each on its own lane under the song, named and coloured by stem.
- Mute, fade, filter or automate each stem on its own: drop the vocals of one song over the beat of the next, or bring in the bass only on the drop.
- Runs on your own computer: nothing is uploaded. The stems engine (Demucs) downloads once, the first time you use it. Choose standard or high quality in Preferences.

<p align="center">
  <img src="assets/stems.jpg" alt="Stems in GlideMix: a song split into drums, bass, vocals and other, each on its own coloured lane" width="100%">
  <br><i>One song split into stems: drums, bass, vocals and other, each on its own lane.</i>
</p>

**Samples**

<p align="center">
  <img src="assets/samples.jpg" alt="The GlideMix Samples tab: your sample folders sorted into loops, kicks, claps and more, with a song's sample line on the timeline above" width="100%">
  <br><i>Your own sample folders, sorted and previewed, and loops placed on a song's sample line.</i>
</p>

**Beat grid editor**
- When a beat grid is off, fix it like in rekordbox: the whole song's colour waveform, a zoomed beat view with bar numbers, and the song's phrases underneath.
- Move the grid beat by beat, set bar 1 (**1.1**), halve or double the tempo, **tap** it, or take rekordbox's grid (**RB**). **Lock** a grid once it's right.
- Edit phrases (intro, chorus, drop, outro): cut, rename, fill, delete.
- Play, cue, loop and a metronome click to check the grid by ear.

<p align="center">
  <img src="assets/grid.jpg" alt="The GlideMix beat grid editor: full-song colour waveform, zoomed beat view with bar markers, BPM, key, grid and phrase tools" width="100%">
  <br><i>The beat grid editor: the whole song on top, the beats close up below, with grid, phrase and loop tools.</i>
</p>

**Play it, perform it, share it**
- **Two playheads, like a DJ mixer with cue**: **Perform** plays the mix to the audience (outputs 1–2, red playhead) while the white playhead previews any other part of the mix on your headphones (outputs 3–4). Check the next transition while the crowd hears the current one.
- **Broadcast live** to your radio: **Shoutcast** (v1 and v2) and **Icecast** servers, straight from GlideMix, with the song titles sent to your listeners.
- **Export** the finished mix (WAV, AIFF, MP3, FLAC…) exactly as it sounds, through a **true-peak limiter** (-1 dBTP), so it never clips, not even as an MP3.
- **Tracklist** with every export: a timestamped list for Mixcloud and show notes, plus a .cue sheet.
- **Loudness report** after every export: LUFS, true peak and peak, and what Spotify, YouTube and Apple Music will do with your mix.

<p align="center">
  <img src="assets/perform.jpg" alt="GlideMix in Perform mode: a red audience playhead and a white headphone cue playhead" width="100%">
  <br><i>Perform: the red playhead plays to the room, the white one is your headphone cue.</i>
</p>

<p align="center">
  <img src="assets/stream.jpg" alt="GlideMix live broadcasting: the Broadcast window over the Icecast server settings" width="100%">
  <br><i>Broadcast live to Icecast or Shoutcast.</i>
</p>

## Main FX: effects for the whole mix

A tab for shaping the whole mix: filter, echo, reverb, roll, a Scene pad, build and drop modules, your own plug-ins, and a mic for voice over. Press REC and play, and every move is written into the mix and the export. New in 1.4.2, for everyone.

<p align="center">
  <img src="assets/main-fx.jpg" alt="The GlideMix Main FX tab under a mix: reverb, voice over, isolate, Scene pad, build and drop, release and pads, with the Master lane above" width="100%">
  <br><i>The Main FX tab under a mix in the Legendary workspace, with the Master lane on top.</i>
</p>

## Download and install

Would you like the **ready-to-run program** or the **source code**?

### Ready-to-Run Program

Just download and run GlideMix on your Mac or PC, from **[Releases](../../releases/latest)**:

| | File |
|---|---|
| **macOS** (Apple Silicon, macOS 13 or later) | `GlideMix-Beta-v….dmg` |
| **Windows** 10 / 11 (64-bit) | `GlideMix-Beta-v…-x64-setup.exe` |

Every download starts as the **free demo**: everything works, but every 2 minutes a voice says "Glide Mix demo"
over the music, and exports are MP3 at 96 kbps, up to 20 minutes.
A licence removes the limits for good — **[GlideMix – €49](https://buy.polar.sh/polar_cl_4uiOdwpksKcRSApaB9BWrDJ0Scu1AFet9FgtC4ZQyQJ)** ~~€89~~: everything unlocked, stems included. One-time payment, 3 computers, all 1.x updates.

**Beta price: €49 instead of €89** while GlideMix is in Beta; the normal price of €89 starts when the Beta ends. After buying, open **Access purchase** in the order email to see your key, then enter it in GlideMix under **Help → Licence…**.

**macOS:** open the DMG and drag GlideMix to Applications. GlideMix is not yet signed by Apple,
so the first time: open it once, then go to **System Settings → Privacy & Security** and click **Open Anyway**.

**Windows:** run the setup. If SmartScreen warns, click **More info → Run anyway**.

### Source Code

Every release also has the complete source code (`GlideMix-…-source.tar.xz`, GNU GPL).
You'll need to build it yourself. That can be a challenging and complex process, especially on macOS and Windows.
We don't provide help for this process and can't support the end result. If you just want to use GlideMix, choose the ready-to-run program.

### Updates

GlideMix checks for new versions by itself and shows what's new.
You can also use **Help → Check for update**. On the Mac, updates install with one click.

## Community

The full **[Manual](https://glidemix.com/manual)** and answers to common questions (**[FAQ](https://glidemix.com/help)**) are on glidemix.com.
Questions, bug reports, ideas, or a mix you made with GlideMix? Join the **[GlideMix Discord](https://discord.gg/EvWwBAvfuE)** to chat, or post in **[r/GlideMix](https://www.reddit.com/r/GlideMix/)** on Reddit.

## Beta

GlideMix is in beta: it's tested and improved every week, and you may still find bugs.
Every release lists its changes on the [Releases](../../releases) page, and the whole story since the first build (13 September 2026) is in the **[development history](CHANGELOG.md)**. Found a bug? Tell us in `#bug-reports` on [Discord](https://discord.gg/EvWwBAvfuE).

GlideMix is built on [Audacity](https://www.audacityteam.org/) (GPL v3).
It works with **rekordbox** and **Lexicon** libraries (read-only). rekordbox is a trademark of AlphaTheta Corporation; Lexicon is a product of Lexicon DJ. GlideMix is not affiliated with or endorsed by them.
This repository holds the installers, the source code archives and the release notes.

## Licence and security

GlideMix Studio is free software under the [GNU General Public License v3](LICENSE); the full source code is attached to every release.
The name "GlideMix" and the GlideMix logo are not covered by the GPL: a build you share must use another name and icon.
Found a security problem? See [SECURITY.md](SECURITY.md) -- please don't post it publicly.
