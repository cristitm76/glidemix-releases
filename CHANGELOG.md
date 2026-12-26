# GlideMix development history

GlideMix has been built in the open-source tradition on top of Audacity, one small step at a time.
Since the first build on **13 September 2026** there have been **350+ changes**. Here is what happened, week by week.
Installers and detailed notes for every public version are on the [Releases](../../releases) page.

---

## Public versions

### v2.5.0 Beta · 26 Dec 2026
- **Live, layouts:** 2 decks vertical, 4 decks vertical and Browse (one player for all decks, a tall library), beside the 2 and 4 decks layouts. Changing the layout never stops a deck you can still see.
- **Live, decks:** 2 decks view shows A or C and B or D; a hidden deck plays on. Crossfader sides (left, right, off) for every deck under the crossfader. Eject on the artwork of a paused deck. A click on the crossfader's track moves it there.
- **Controllers, speed:** a message is handled when it arrives, not at the next 16 ms tick of the window. On the Mac, Live prepares 15 ms of sound ahead instead of 30, and goes back up by itself when the computer is busy.
- **Controllers, Live maps:** 3600 more Live controls for the ready-made mappings, taken from what the Mixxx mapping scripts really do (GPL-2.0-or-later, authors credited). Tempo faders on 94 controllers, crossfaders on 91, jog wheels on 81, hot cue pads on 67.
- **Fixed:** the tempo faders of ready-made mappings ran the wrong way round, on the Live and Edit pages. Installed controllers are corrected once; controls you learned yourself are not touched.
- **Fixed:** Live Automix paused during its fade when the crossfader stood in the middle at the start. Deck messages could be invisible in 2 decks view.

### v2.4.4 Beta · 26 Dec 2026
- **Fixed, Mix Now:** the OUT marker it moves is now saved with the project and with the automatic recovery copy. Before, a reopened project had OUT back near the end of the song, away from the fade, and removing the next song left a silent gap. Undo and Redo save the right place too.

### v2.4.3 Beta · 26 Dec 2026
- **Live, platter:** the needle turns with the song (1.8 s a turn). The centre scratches, the rim bends the tempo while you turn; on a paused deck a full turn of the rim moves the song by one bar. Two fingers on a trackpad or the mouse wheel scratch too. Ported from openDJ (GPL-2.0-or-later), with credit in About.
- **Live, waveforms:** drawn at the speed heard, with openDJ's drawing clock. Synced decks with different tempos stay beat under beat.
- **Live:** the tips over the platter and SLIP close at once, so they no longer cover PLAY and CUE.
- **Preferences > Transitions:** Use for Mix Now saves unsaved changes first. A changed built-in, or one without a name, asks for a name and changes nothing. The message is always in view and goes away with the next change.
- **Fixed:** Windows, a Live waveform could jump to the last cue for one frame.

### v2.4.2 Beta · 25 Dec 2026
- **Windows, sound device returns:** when every device of a host (WASAPI, ASIO...) disappears, GlideMix remembers that host and goes back to it as soon as it has an output again, also after a restart. A device or host chosen by hand meanwhile is kept. During Play, Perform and Live the change waits until they stop.
- **Fixed:** Preferences > Audio settings read the Host list only once and could name the wrong host after devices changed.

### v2.4.1 Beta · 25 Dec 2026
- **Popups for devices:** headphones, sound devices, microphones and MIDI controllers, on connect and on disconnect, also while music plays. When the new device can't be chosen yet, the popup says when.
- **Device lists without a restart:** a new device is found at once, or when the last thing that plays stops. The menu of the PERFORM button follows the list.
- **Audio settings:** Master volume and Cue volume (the same levels as the meter's fader). Device, sample rate, buffer and cue output changes wait for Apply; Cancel drops them; Done or closing the window applies them.
- **Preferences:** a Done button on every page. On all other pages changes are saved automatically, as before.
- **Changed:** in Perform, Play stays silent when the chosen headphones are not connected; before, it could fall back to the room's output.
- **Fixed:** a paused Beatgrid editor kept new devices out of the lists; it stayed silent after the only sound device was unplugged and came back.
- Known (Windows): the Play button of a one-shot sample stays on Stop after the sample ends.

### v2.4.0 Beta · 25 Dec 2026
- **Heal mix:** Edit menu (Shift+Cmd+H / Ctrl+Shift+H), right-click on a gap, or the line "Song removed. Heal mix" at the bottom left. The later songs move up, the old transition's fades, EQ moves and effects are cleared from the two songs, and the pair gets a transition. With a track per song the gap closes at once, also with the Project tab closed. One Undo step.
- **Export Tracklist…:** File menu, or Copy tracklist on a song in the Project tab. Text, CUE sheet, YouTube chapters, 1001Tracklists. A song is listed where it takes over (the louder one in the transition) or where it is first heard; one setting, also for the .txt and .cue beside an exported mix.
- **Too loud, in dB:** a red number at the top of the Master / Cue meter shows the most the mix went over the limiter's ceiling since Play or a fader move. A click clears it.
- **One line at a time:** with a line in front, EQ lines without any change are hidden; changed ones stay, dimmed.
- **Gone:** the dashed "Click to add a track" box. A dropped song still gets its own track.
- **Fixed:** songs could vanish from the timeline after a song was removed and more were loaded (only headers and transition labels stayed). Nothing was lost.
- **Fixed:** a project did not open when GlideMix started with it while a watched folder added new songs.
- **Fixed:** Effect > Apply on a tempo-matched song lost its BPM, fades, markers and transition; now kept, also when only a part is processed.
- **Fixed:** crash when a song was removed and the next one had a transition effect.
- **Fixed:** with three songs on two lanes, removing the middle one could cut a song; a mono sample stayed behind when its song changed lane.
- **Fixed:** Line: straight / S-curve at the end of a fade shapes that fade. Tooltips on Mute, Solo and the automation button.
- Known (Windows): the Play button of a one-shot sample stays on Stop after the sample ends.

### v2.3.1 Beta · 25 Dec 2026
- **Fixed:** effect windows were cut off or misdrawn when Interface size was not 100 %. Every effect window (VST3, Audio Unit, GlideMix's own effects) now stays at 100 % at every size and stays where it is when the size changes; lists and menus opened from it follow the Interface size. Plug-ins that scale themselves, such as Serato Hex FX, are covered too.
- **Fixed:** with Use vendor UI off, a plug-in with thousands of parameters (FabFilter Pro-Q 4) froze GlideMix and filled the memory, again after every restart. The list now builds only the rows in sight and opens at once.
- **Fixed:** effect lines in their own lane drew their points at the wrong bars; they sit where they sound at every zoom.
- **Fixed:** in Samples, the time beside Play no longer jumps while a sample plays.
- **Delete all points of this line:** right-click a point or the line, on songs, effect lanes and the Master; one Undo step. A transition's fade on that line goes with it.
- **The line you picked lights up:** B, M, T and C light LOW, MID, HIGH and COLOR under their knobs.
- Known (Windows): the Play button of a one-shot sample stays on Stop after the sample ends.

### v2.3.0 Beta · 24 Dec 2026
- **New toolbar buttons:** every button redrawn in one style; a button that is on has a tinted tile and a light icon. Red is for the audience (Perform, Broadcast on air, Arm), S.O.S. turns amber while it holds. Perform shows a pause sign while it plays, with its menu arrow and Stop joined to it.
- **Your own groups:** Customize Toolbar (the gear) moves whole groups by their dots and single buttons between groups; + New group starts one.
- **Interface size without a restart:** 50 to 200 % at once, while the music plays; Custom... has a slider in steps of 1 %, also in Preferences > Appearance and Getting started.
- **Shorter song menu:** Cut, Copy, Duplicate, Delete and Split first, the rest in Edit tools, Stems, Mix style, Pitch, key and tempo, Loops and S.O.S., Cues and anchors, Beat grid, View and color, Song file.
- **Stems for a part of a song:** split a selection onto four lanes, or keep or remove single stems right in the song; saving stems as samples is in the same menu.
- **MASTER** instead of ROOM on the meter. The library's search field is easier to see.
- **Fixed:** after a crash, No to Restore session deleted a saved project that could not be read (made with a newer version, or damaged). Only never-saved projects are removed now, and a project that cannot be read always says why.
- **Project files:** their format number no longer follows the app's version, so projects do not lock out other versions of GlideMix without a reason.
- **Fixed:** dividers and side panels come back exactly after a new window or interface size, and Perform no longer moves the divider; the Tracks panel keeps its width when the window changes; the window, its header and Getting started fit at 150 and 200 % on small screens; text on light accent colors such as cyan is readable.
- Known: a toolbar docked at the bottom sometimes stays two rows high after a narrow window is made wide again.

### v2.2.4 Beta · 24 Dec 2026
- **Fixed (Mac):** GlideMix could crash when a drive appeared (a USB stick, an SD card, or the disk image of an update) while two song lists checked the drives for other DJ apps at the same moment; in every Mac version since 8 November 2026. An update that crashed this way was cancelled and left the installed version as it was: repeat Check for update.
- Windows: same number, no other change.

### v2.2.3 Beta · 24 Dec 2026
- **Volume Fade, early start:** a new built-in transition: the next song is heard from its first beat, fades in over one bar to just under full and is full on its IN; the outgoing side is Volume Fade's. Volume Fade stays the default. Mix Now brings the song in at the playhead, so it starts on its IN as before.
- **Draw your own mix:** in Preferences > Transitions the Preview shows what is heard before the IN, and the points of both volume lines can be dragged, added and removed; Undo drawing takes it back. Saved with your own transitions.
- **Checkbox "The next song plays from its start, before its IN"** for your own transitions.
- **Fixed:** duplicating a transition that starts before the IN (Bass swap, 16 bars and others) lost that start; the message about files that could not be added reads right for one file; a script error in question dialogs without a highlighted button.
- The downloads moved to github.com/glidemix; old links and older versions keep finding updates.

### v2.2.2 Beta · 22 Dec 2026
- **A name on every phrase:** every block of a song's ribbon shows its section's name (DROP DROP DROP) instead of one name and bar counts; a block too short for the name shows its colour.
- **Better names:** a new GlideMix model reads each song bar by bar (level of the lows, mids and highs) and names every phrase, not only the ones with a cue point; it runs on the analysis already stored, songs need no new analysis. Songs with djay sections use djay's names; rekordbox phrases stay rekordbox's. A "Breakdown" after the last Drop whose bass plays on is called Groove. Mix styles, Best fit and section snapping follow the new names.
- **Cue points and Beatgrid editor:** GlideMix's own cue points say what the ribbon says, their places are unchanged; the Beatgrid editor shows and offers the same names, and changing one phrase leaves the names of the others alone. A renamed phrase names the cue point at its start. On songs with rekordbox phrases, editing phrases no longer moves the cue points (edits saved before 2.2.2 keep working as they did).
- **Transition label:** sits above the line between two tracks and moves right when it would cover a fade point; the next song's BPM badge and title stay clickable.
- **Fixed:** Preferences > Music library > Cue points from > djay fell back to Automatic. Cue flags without a colour of their own are readable.
- Known: the section strip on the Live decks keeps its earlier names.

### v2.2.1 Beta · 22 Dec 2026
- **Tempo line, one song at a time:** with Follow tracks on, dragging a point of the TEMPO line up or down, or Set tempo on it, gives only the song it belongs to a tempo of its own (as the BPM on the song); Follow tracks stays on, the next song keeps its tempo, one Undo step. Adding, deleting or bending points still draws the line by hand.
- **Legendary takes your look:** the MixMeister half waveform is a Track view of its own, "MixMeister wave" (View > Track view, Preferences > Waveforms), where the Legendary workspace starts; a Track view or waveform colour chosen in Legendary is drawn there, and choosing a colour while MixMeister wave is on switches to Waveform. MixMeister wave keeps the song colour with the colour waveform on.
- **Fixed:** undoing a song's own tempo (the BPM on the song) reloaded the whole timeline.

### v2.2.0 Beta · 21 Dec 2026
- **Sections on the ribbon:** each song's ribbon names its sections like DJ apps do (Intro, Buildup, Drop, Groove, Breakdown, Outro), once per section with its bar counts (DROP 8 8 8); bar numbers on every bar line when zoomed in, 1 where a section starts.
- **Mix styles:** right-click the incoming song > Mix style: Intro over Outro, Intro over Chorus, Drop swap, Chorus into Buildup, Chorus into Chorus. The sections are lined up, IN and OUT placed, and the style's exit written (fade, cut on the drop, filter and echo out); one Undo step per moved song plus one for the transition, three at most.
- **Best fit:** picks the style from the energy direction, key fit and, with the stems engine, overlapping vocals; or choose energy up, keep or down yourself. Two new transition presets in the pill list and Preferences > Transitions.
- **Section magnet:** with Snap on, dragged songs catch on the other song's section lines.
- **Related by sound:** a sound model (LAION-CLAP, about 148 MB in the installer) orders Related inside the BPM and key rules; cog options One version per song (on), Closest keys first, One change at a time first. Songs are measured once in the background, about a second each, paused while music plays.
- **Fixed:** two new songs opened together (Finder, Explorer or at start) were chained the wrong way round and could end up with no transition between them.

### v2.1.1 Beta · 21 Dec 2026
- **BPM on every song:** a BPM badge next to the key on each timeline song shows the tempo it plays at; click, type 50 to 300 and Enter gives that song its own tempo (Follow tracks turns on, glides across overlaps stay); an empty field takes it back, Reset in the TEMPO lane takes all back; saved with the project, one undo step.
- **Track names that keep up:** a row named after a song shows the song at the playhead (between songs the next one, after the last the last); typed names, lanes and sample lines stay as they are.

### v2.1.0 Beta · 20 Dec 2026
- **Automix:** the library's Automix list plays by itself on the Live decks: each next song loaded on the free deck, synced, and brought in with TRANSITION at the mix's OUT point, the Outro start, or two phrases before the end; touching a deck (play, cue, jog, faders) pauses it.
- **Slip mode:** SLIP per deck; scratch, loops and hot-cue holds keep the song's place underneath and drop back in time; a tapped hot cue is an ordinary cue. Hercules DJControl MIX: SHIFT + VINYL.
- **Phrase meter:** a row between the waveforms and the decks with each deck's bar and section length, the section name, phrase strips that count back from the section's end, and an in/out-of-phrase mark; Preferences > Live can hide it.
- **Beat grid while playing:** nudge ±5 ms or a quarter beat, set bar 1 at the playhead (tempo menu or shortcuts), session-only until "Save BPM and Grid to Library"; synced decks follow without a jump.
- **Crash recovery:** the decks' state is saved every 2 seconds; after an unexpected close the songs return paused with loops, tempo, key and mixer settings (Preferences > Live can turn it off).
- **Played songs and set history:** a song heard on the master for 30 seconds gets a tick (or dimmed row); each set is a History list "Live set <date time>"; Start new set; track list export as .txt, .cue and a 1001Tracklists/Mixcloud list.
- **Audio:** booth output with a BOOTH knob, Live buffer size, a dropout counter on the MASTER meter; on Windows WASAPI exclusive and ASIO.
- **Controllers:** Live rows for the Pioneer DDJ-FLX4 and DDJ-400, Hercules DJControl Inpulse 300 and 500 and Numark Mixtrack Pro FX (from Mixxx's mappings, credited); Hercules DJControl MIX slip on SHIFT + VINYL.
- **Mix points from my mix:** a song placed on the timeline brings its IN as a cue and its OUT as a MIX OUT line to the Live deck.
- **DJ apps in the collection:** import Engine DJ, Traktor, Serato, VirtualDJ, djay, Lexicon or Mixed In Key libraries into the Music Collection; "Load cue points from" per song.
- **Windows:** clean MSVC build (no warnings).

### v2.0.0 Beta · 17 Dec 2026
- **Live tab:** two or four DJ decks next to the timeline (own engine on the audio thread): SYNC and key lock, KEY match (Closest), hot cues, loops, beat jumps, slicer, pad tabs 5-8 (Pitch cue, Slice, saved loops), mixer with trim, EQ/stems knobs and filter, master limiter and auto gain, crossfader curves and crossfader effects with TRANSITION, Split cue.
- **Waveforms:** scrolling waveforms with bars and sections, a zoom slider, drag to scrub (also before the first Play), a tempo dial with section and bars left; decks and crossfader sized after djay's on tall screens.
- **Deck effects:** three FX slots per deck (11 beat-synced effects), Pad FX 1 and 2, and the FX pad (Loop Roll or an effect across, filter up and down).
- **Stems on the decks:** separated in the background with the High model; residual mix so muted stems are silent.
- **Record the set:** WAV, FLAC or M4A with .cue and .txt track lists.
- **Arrangements:** Render for Live writes a mix as one file with song bands and cues; the Arrangements list loads it onto a deck.
- **Main FX:** the FX RACK replaces Filter, Echo, Reverb, Roll, Build/Drop and Release (MANUAL three slots incl. Flanger, INSTANT eight one-shots); saved racks are converted.
- **Attribution:** NOTICE.txt (GPLv3 section 7(b) attribution term), copyright notice on our own source files and in About; our own models, manual and artwork are all rights reserved (ASSETS-LICENSE.txt) and stay out of the source package.

### v1.4.29 Beta · 15 Dec 2026
- **Windows start crash fixed:** 1.4.28 read the waveform switch (each workspace keeps its own look, new in 1.4.28) as a number; the Windows .ini keeps it as the text "false", and the text-to-number step threw and stopped the app at start. Text values read as numbers now never throw ("true" = 1, "false" = 0). The 1.4.28 Windows setup was taken off its release once found.

### v1.4.28 Beta · 15 Dec 2026
- **Second round of the full regression:** Chris's answers to the open questions, built and tested on Mac and Windows (over 30 fixes).
- **Transitions:** a named transition keeps its type when it or its songs are dragged; a cut song (Split, Cmd+D) keeps its transitions (first piece the incoming, last piece the outgoing), through Undo and Redo.
- **Legendary:** switching to it or opening a project in it changes the view only; songs move onto lanes only when a number is picked in Lanes. Each workspace keeps its own waveform look and track view, and a workspace switch no longer writes one toolbar into another.
- **Export:** MP3s under 192 kbps get a -3 dBTP ceiling (-4 under 128) so the encoded file stays under 0; the demo voice goes before the limiter; a dropped song's tags no longer become the mix's tags (Windows MP3s carried the last song's title and artist).
- **Perform:** the time readout shows the room's position; on a 2-output device with no headphones device, Play stays off while performing and a note says why.
- **Undo/History:** adding or removing a Main FX plug-in, switching a transition off or on, removing it and S.O.S. extend are one named step each; a picked preset's name shows at once; closing Pitch and speed without a change adds no step.
- **Tempo:** double/half-time matching only within 8% of the mix tempo; when Follow tracks turns on for a far song, the status line says how much slower or faster it is.
- **Shortcuts:** Collapse all tracks Cmd+Option+C / Ctrl+Alt+C (Cmd+Shift+C stays Copy), Expand all tracks Cmd+Option+E (Mac); Windows Redo also Ctrl+Y; plug-ins listed by name, (AU)/(VST3) when both exist.
- **Also:** zoom toggle keeps the playhead still; Delete leaves a gap without asking; Play past an active loop starts at the loop; transition-window effects are saved with the project; a scan clears the missing mark from songs that are back; stems install shows the MB downloaded; on-screen MIDI learn listens to every enabled controller; closing Preferences no longer scrolls the tracks; the greyed Relink button is hidden; a plain click on a song's title bar selects it alone.

### v1.4.27 Beta · 14 Dec 2026
- **Full regression:** every feature tested one by one on Mac and Windows (846 checks, docs in the source); about 50 fixes.
- **Crashes:** quit with an effect window open (effect window updated after its effect was gone), resizing/scrolling clips with cue flags (cue flags refreshed after the resize, not inside it), opening a project whose effects list built a row without context. **Freeze:** the library sidebar no longer lists every Quick Link and drive before it is opened.
- **Session restore:** Main FX come back; with several crashed sessions the newest reopens and the older ones go to the top of Open Recent with a note; the project is backed up after Undo and Redo too.
- **Mix Now:** says in the status line why it did nothing (no beat grid yet, nothing playing, no next song, already coming in, would land on another clip); a song placed before its analysis gets its grid when the analysis finishes.
- **Finder / Explorer:** songs opened with GlideMix are added to the Music Collection (insert-only) and new ones analysed.
- **Undo/Redo:** transition effects, names and on/off state; Match keys; master fader; volume points; Update beat is one step; a volume-line undo refreshes only that song.
- **Transitions keep their names** when a song moves to another lane or songs are dealt over the Legendary lanes; a split song comes in whole when the OUT before it moves.
- **Library:** removing songs updates every list and the count; Show in Library keeps the Related tab; the Related button opens its tab; Cmd+Up/Down in a locked or sorted playlist no longer moves a project track; too-broad music folders are never saved.
- **Windows:** file pickers without a folder of their own start in Documents; idle beat models are freed after a batch (GBs of memory); a busy running copy keeps a second one from starting, and says why.
- **Also:** Shortcuts search no longer rebuilds the list per letter; Mac File > Import accepts .m4a and projects; Presets opens in the transition window and mixer; stem lanes belong to their song in the Project tab; tabs survive a restart after running maximized; licence window shows the introductory price without a struck-through price; fewer log warnings.

### v1.4.26 Beta · 13 Dec 2026
- **Preferences opens at once:** the Controllers page searches for DJ app mapping files on a background thread (was on the UI thread: 10-14 s on Mac, ~22 s on Windows, also in 1.4.24-1.4.25); "Looking for DJ app mappings on this computer..." until the list comes. Measured: Mac 0.3 s, Windows 0.5 s.
- **Windows:** Import from DJ apps also looks in Program Files\rekordbox\rekordbox <version>\MidiMappings, so rekordbox's own mappings are listed (69 with rekordbox 7.2.19).

### v1.4.25 Beta · 13 Dec 2026
- **Two decks:** songs alternate on Deck 1 and Deck 2 (shown on each song while a controller is connected). PLAY on the playing deck = play/pause, on the other deck = Mix Now from its CUE point; CUE sets/returns to the CUE point; crossfader inside a transition (holds where released); tempo faders write the TEMPO line (±8 %); MASTER and HEADPHONES; hot cues A-H, loops 1/8 to 8 beats, jog wheels. Hercules DJControl MIX mapping updated by itself on the first start.
- **Transition mixer from a controller:** channel fader, HI, MID, LOW, COLOR and KILL HI/MID/LOW per deck write the transition lines under the playhead (recorded while playing, one point when stopped), soft takeover, one undo step per move.
- **Effects from a controller:** transition FX 1-4 level and on/off, the first three DJ effects per deck, Main FX (filter, resonance, echo, reverb, roll, all off).
- **Stream Deck:** keyboard shortcuts for every deck control (Preferences > Shortcuts); Mac: ready-made Stream Deck+ profile (8 keys, 4 dials) from Preferences > Controllers.
- **OSC input:** UDP (default port 8000, off by default); OSC apps show up as a controller for learn; fixed /glidemix/<control> and /glidemix/action/<action> addresses.
- **Mac:** plugging in and unplugging MIDI controllers is seen again on current macOS.

### v1.4.24 Beta · 12 Dec 2026
- **DJ controllers:** 123 ready-made mappings (122 converted from Mixxx's controller library, GPL-2.0-or-later, authors credited; Hercules DJControl MIX our own) in Preferences > Controllers > Supported controllers; plugged-in ones listed first, Install connects at once and on every start. Play, Cue, Sync, channel faders, EQ, filter, hot cues, sampler pads (stem holds) and Reloop map to GlideMix controls; deck n = lane n.
- **Import from DJ apps:** reads controller mappings from VirtualDJ, djay, rekordbox (.midi.csv, including the mappings built into rekordbox: 38 more Pioneer DJ / AlphaTheta models), Serato DJ (preset XML), Traktor (.tsi, Generic MIDI devices) and Mixxx (.midi.xml); a search box when more than six are found.
- **MIDI learn:** Add mapping and press or move the control, or the toolbar MIDI button then a control on screen. Soft takeover, 14-bit faders, Modifier 1-4 (Shift).
- **Volume fader = volume line:** a controller's channel fader writes the song's volume line at the playhead, one undo step per move.
- **S.O.S. hold in Perform:** S.O.S. (Alt+S) during Perform repeats the song's S.O.S. bars until pressed again; Now Playing counts down (S.O.S. IN n BARS, READY, ARMED, HOLD).
- **Cue points:** click a cue letter on a library waveform to preview from it; Forget my cue points is one undo step.

### v1.4.23 Beta · 12 Dec 2026
- **Own cue points, edited:** add (clip menu at the click point, or a loop cue from a time selection, one per song), drag (snaps to beats with SYNC, clamped to the clip), rename, re-slot as hot cue A-H or memory cue, colour and delete, on the timeline and in the Beatgrid editor (HOT CUES A-H, MEMORY, LOOP). The first edit copies the shown set into the song's own set in the library (mixhouse_cues); every edit is one undo step. Library item renamed Edit Beat Grid and Cues…; "Forget moved cue points" is now "Forget my cue points". Toolbar Cues button hides cue flags and the S.O.S. band.
- **Lanes kept on append:** a song added after the end of a lanes mix no longer re-deals every song round-robin over the lanes (applyOrder skips the relayout when only the last song moves). Reported by Marcel.
- **rekordbox load:** the end of the first rekordbox index read no longer stalls the UI (653 ms → 21 ms with 32,743 tracks).
- **Fixes from a bug sweep:** undo/redo rewrites only the songs whose cue steps it crosses; Beatgrid editor grid undo no longer touches cues; hidden cue flags take no clicks; a jitter click no longer saves a cue move; a drag cancelled by the window ends cleanly; empty names are refused; two settings listeners on the same object merged (the second was silently dropped).

### v1.4.22 Beta · 11 Dec 2026
- **DAW round trip:** File > Export to DAW writes an Ableton Live Set (.als) or a DAWproject (Bitwig Studio) with one track per song, warp markers on every beat, clip places, volume lines and the tempo map, plus a .glidemix.json link. File > Import from DAW reads the set back, matches clips to songs and lists beat-grid, bar-1, place and tempo changes; nothing is applied before Apply. Logic Pro export: one 24-bit WAV per track plus a tempo map.
- **Own cue points:** up to 8 hot cues (A-H) from the phrase analysis for songs without DJ-app cues; Preferences > Music library > Cue points from picks the source. Stored per file in the library (mixhouse_cues), so one set serves every mix.
- **Cues in exports:** DAW exports write cue markers (Live locators, DAWproject markers); markers moved in Live or Bitwig come back on import as the song's own cue points (Beat grid > Forget moved cue points removes them). rekordbox XML export writes GlideMix cues as hot cues with a memory cue at each for songs without their own.
- **S.O.S. loops:** a clean-looping region near each song's end (hand-set in the Beatgrid editor > DJ app > GlideMix's own); Loop S.O.S. and Extend with S.O.S. loop (1, 2 or 4 more times, on the beat, later clips moved); a hand-set loop goes into the rekordbox XML as a memory loop named "S.O.S.".

### v1.4.21 Beta · 11 Dec 2026
- **Bar-1 tie-break:** when the top two bar phases of the DJ grid fit are within 1.2x of each other, the phase of the first detected downbeat wins. App analyser: 52 of 164 songs where most of eight DJ apps disagreed with us now agree; 1,126 other songs +4 -0; held-out 370 unchanged; Mac and Windows identical.
- **Free timeline clicks:** with Snap on, clicks on the ruler and in the tracks no longer snap to bar lines (PlayCursorController::snapTime / clickSnapTime return the clicked time); Snap still applies to moving and trimming clips.
- **Volume line start:** dragging the first point after a flat start keeps that stretch flat (the same rule the line end already had), so no extra point appears at the clip's start.

### v1.4.20 Beta · 9 Dec 2026
- **.glidemix project files:** own extension and type (Mac UTI com.glidemix.project; Windows GlideMix.Project ProgID), same SQLite format inside; .aup4 still opens and saves in place and stays listed as "Open with" only, so Audacity 4 no longer takes the double-click. New projects and Save As default to .glidemix.
- **Projects dropped or imported open:** a .glidemix/.aup4 dropped on the timeline, library or Home, or chosen in File > Import, opens as a project (with the usual save prompt) instead of failing as audio.
- **Windows window size:** MainWindowBridge::showOnFront called show(), which un-maximized the window when a project opened from Explorer while the app ran; a visible window now only leaves the minimized state.

### v1.4.19 Beta · 9 Dec 2026
- **GlideMix Beat Detector:** the app's beat model is now our own fine-tune of Beat This! (final0 trained further on our own labels), shipped as glidemix_beats.onnx / .mlmodelc. App analyser on 370 held-out EDM songs: bar 1 95.1 → 96.5 %, octave 98.9 → 99.7 %, grid 88.7 → 91.0 %; Mac (Core ML) and Windows (ONNX) identical on 20/20 test songs; speed unchanged. Existing analyses are kept until Reanalyze; "Accurate beat analysis" off still uses the small model.
- **Windows projects in folders with accents:** DBConnection kept a pointer into wxString's conversion cache, which the next conversion of the path overwrote; with a non-ASCII path ("Músicas Ação") the checkpoint connection opened a garbage path, so Save failed (and removed the new file) and Open failed. The path is now copied into its own UTF-8 string.

### v1.4.18 Beta · 6 Dec 2026
- **Windows full beat model:** Windows analysis now runs the full Beat This! model (same as the Mac), so beat grid and bar 1 match across platforms (20/20 test songs identical); about 1.5x slower on Windows. Existing analyses are kept until Reanalyze; Preferences > Music library > Accurate beat analysis off brings back the small model.
- **Mac project icon:** the exported type com.glidemix.aup4 now names its icon (UTTypeIconFile), since Finder on macOS 11+ takes document icons from the type, not from CFBundleTypeIconFile; the document icon itself is redrawn as a GlideMix page.

### v1.4.17 Beta · 5 Dec 2026
- **Playlist Track #:** inside a playlist the Track # column shows the playlist position (1..n, no gaps, also under search or another sort); sorting by Track # shows the playlist's own order up or down. Collection and smart playlists keep the file tag; tags are never written.
- **Playlist reorder:** drag with a drop line, or Cmd/Ctrl+Up/Down; multi-selection moves together, a duplicate entry moves only the picked copy; off for locked playlists (new read-only `playlistLocked` query) and while searching; the view stays put when moving songs near the end of a long playlist.
- **Keylock per project:** saved as project attribute `glidemix_keylock` (ignored by older versions); opening a project restores it, older projects keep the current setting; toggling marks the project unsaved; Keylock checkbox in the export dialog (Cancel rolls it back).
- **Lexicon playlists:** read in position order (they were read newest-first, so they showed upside down and Track # sort could not flip).
- **Fixes:** sidebar playlist count updates on drop; Remove from Collection and Library inside a playlist removes only the chosen songs (thanks to Marcel for the ideas and testing).

### v1.4.16 Beta · 5 Dec 2026
- **Keylock off follows the tempo line:** a song with keylock off is now resampled like a turntable (speed and pitch together) instead of going through Rubber Band with a pitch scale that changes every block; Rubber Band R3's real-time mode moved speed and pitch about 2× the asked change under a ramp. The resampler reads the tempo curve per block, so beats stay within 1 ms (click tracks: last click 296.16 s, pitch right to 0.01 Hz). Switching keylock while playing switches path like a seek. Keylock on renders bit-for-bit as before.
- **Join keeps transition names:** joining split parts maps the old clips' transition names onto the joined clip (undo keeps the old keys), so "Bass swap, 8 bars" no longer falls back to "Beatmatch".
- **Clean build:** no compiler, CMake or packaging warnings from GlideMix's own code and build files on Mac and Windows (third-party SDK headers aside).

### v1.4.15 Beta · 5 Dec 2026
- **Tempo ramps stay locked (Marcel's report):** under a tempo ramp each stretched song now holds Rubber Band's time ratio for 2048 output frames (~46 ms), worked out over that whole span, instead of setting a new ratio every 256-frame render block; the per-block ratio steps made each song wobble ±25 ms around the grid (period ~50 s) and two songs in a transition up to 47 ms apart. Measured on click tracks (120 → 130 BPM over 18 min): 46.6 / 4.5 / 13.6 ms before, 1.0 / 0.3 / 1.0 ms after. A constant ratio is never set again, so mixes without a ramp render bit-for-bit as before. A tempo-line edit during playback reaches a stretched song within ~46 ms (was ~6 ms).

### v1.4.14 Beta · 4 Dec 2026
- **Same-named songs (Marcel's patch + our review fixes):** clips now save the file they were added from (clip attribute `glidemixsrc`, ignored by older versions) and grid, BPM, key, energy, anchors, the playback warp, the tempo lane and the exported .txt/.cue look the song up by that exact path; before, two library files with the same file name could swap all of these. Kept through split, join and save/reopen. Older projects (no saved path): a name found more than once in the library is matched by audio length (closest within 1.5 s, all others more than 3 s off), else by name as before.
- **Sidebar refresh (Marcel's patch):** after every successful create, rename, move, Move up/down, lock or delete of playlists, folders, crates and smart playlists (single and batch) the sidebar re-reads its nodes at once; before, the song list's same-rows shortcut skipped the refresh and the old tree stayed until a collapse/expand.

### v1.4.13 Beta · 4 Dec 2026
- **Library totals for big lists (Marcel's patch, done with one database sum):** the status line shows the total length for every list, also past the 2,000 rows loaded (collection, search, playlist, crate); smart playlists past their page show the count only. Select All shows the whole list's count and length; two or more selected rows read "N songs selected, length", a row listed twice counted once.

### v1.4.12 Beta · 4 Dec 2026
- **Ten new waveform looks:** 3-Band Deck, 3-Band Flat, Spectrum RGB, Spectrum Blue and Spectrum Green on black, and Detailed, Wiggle, Bars, Cupertino and Sonic Cirrus in each song's track colour (selected songs take the selection colour); drawn from the song's time so they stay put while scrolling; the library overview follows (white for one-colour looks). Ten looks ported from Vibe by Christopher Micali (Apache License 2.0), credited in About.
- **M3U import (Marcel's patch):** File > Add to Library > Import M3U/M3U8 Playlist… (also on Home); #EXTINF artist/title/length kept per entry; a missing file is relocated only when exactly one library song matches artist and title exactly and length within 2 s; otherwise it is kept as a missing-file entry in its playlist position and under Missing Tracks; skipped non-audio files are named; one library scan per playlist.
- **Missing-file marks:** rows whose file is gone show a warning sign and dimmed text in every list.
- **M3U8 export of the mix:** File > Export Songs as M3U8 Playlist…: the mix's songs in play order, each once (samples, muted and disabled songs left out), #EXTINF from the library; beside the saved project or in Music.
- **Library totals:** from a day on, totals read "412 d 06:13:22"; two or more selected rows add "N selected, length" (thanks to Marcel).

### v1.4.11 Beta · 4 Dec 2026
- **Waveform colours:** View > Waveform colours submenu with eight looks (Classic, RGB, 3-Band, Spectrum, Blue, Amber, Mono, Pastel), also in Preferences > Waveforms; each workspace keeps its own look. The library's Waveform overview type has a new default "Same as timeline"; the old Filtered type is gone (a saved Filtered becomes 3-Band).
- **M3U / M3U8 import:** right-click Playlists (or its +, or a folder) > Import M3U/M3U8 Playlist…, or drag .m3u/.m3u8 files onto the library; new songs join the Music Collection, missing files are skipped and counted.
- **Samples follow their song:** deleting a song deletes its sample line (one undo step); moving a song in time or onto another lane moves its samples along, on every move path (drag, Project tab reorder, transition drags with ripple, Mix Now); a cut inside a song closes its samples up too (thanks to Marcel).
- **Hidden orphan sample lines:** older projects with a hidden sample line left from a deleted song open with it shown.

### v1.4.10 Beta · 3 Dec 2026
- **Effects undo:** every effect change is one undo step (knob drag, wheel run, typed value, Set value / Reset, preset, power, add / remove) for DJ effects and VST3 / AU plug-ins; undo restores exactly that change with the effect window open. Redo after undoing past an added effect no longer crashes.
- **Timeline zoom:** the first song on an empty timeline is shown whole from bar 1; every zoom (buttons, keys, slider, Cmd/Ctrl + wheel, pinch) keeps the playhead on its screen spot when it is visible, otherwise wheel/pinch zoom around the mouse and buttons around the view centre.
- **Lanes and moves:** lane-height changes keep the selected song's lane in place (also in a project opened after the window was laid out); dragging a song near the top/bottom edge scrolls the lanes; a wider, gentler left/right edge band; a single library drop scrolls once.
- **Legendary:** real waveform when zoomed in deep.
- **Window:** a big window no longer snaps back to 1400 px wide when a monitor, the Dock or the display arrangement changes.

### v1.4.9 Beta · 3 Dec 2026
- **DJ effect knobs:** right-click "Set value…" (typed in the knob's own units, comma or dot, clamped to the knob's range) and "Reset to default" in every DJ effect window (Echo, DJ Echo, Filter, BuildDrop, LiftLab and the rest); LiftLab's 0-200 % power knobs take the number they show (thanks to Marcel).
- **FX button:** lights up on the song or the Master whose effects the realtime effects panel shows, and follows the panel.
- **Lines on songs:** hover works again (since 1.4.5 the Shift+S / Shift+M probe swallowed hover inside the tracks): line cursors, the value label and the arrow over the song are back; a clicked point stays lit (thanks to Marcel).
- **Plug-in scan:** a plug-in path reported twice is no longer counted as a new plug-in, so the validation window doesn't come back at every start.

### v1.4.8 Beta · 2 Dec 2026
- **Voice Over MIC during Perform:** the mic now works while performing; the voice goes to the audience outputs (1-13 ms behind the mic in tests) with the music ducked by the MUSIC knob; takes are placed on the Voice Over track at the moment spoken; stopping Perform ends the take. The mic stream now closes off the main thread (stopping Perform used to hold the screen ~100 ms).
- **Stems in Legendary:** stem lanes draw their own audio instead of the whole song's analysis.
- **Shortcuts:** a project-wide key now counts as a clash with a focused / not-focused one, so the editor always warns (Shift+S on Snapping silently took over Solo under the mouse; thanks to Marcel); Reset to default keeps keys that two defaults share on purpose (Shift+Left/Right, Ctrl+Shift+Left/Right).

### v1.4.7 Beta · 2 Dec 2026
- **Effects while playing:** add / replace / remove / bypass on a song, stem or the Master during playback with a 10 ms crossfade (also the whole-list power button); Master effects that are on light up purple.
- **Export check:** the render is scanned for dropouts and broken samples; optional read-back of the saved file compared with the mix ("Check the saved file", on by default).
- **Library:** analysis runs two songs at a time while playing; whole-library Analyze / Reanalyze on 38,000 songs no longer blocks the window; Lexicon DJ lookups via a shared index (~100x; 105-song mix open 3.6 s -> under 1 s); Beat grid from (any DJ app) saves without freezing (47 s -> 0.1 s on a small Windows PC); the busy dot blinks instead of pulsing (whole-window redraws).
- **Speed:** double-click / single library drop goes in at once; workspace switch ~0.6 s instead of 1 s and keeps the library state; effect windows open ~100 ms sooner (KDDockWidgets activation filter).
- **Fixes:** no freeze when an effect changes while paused (settings flush waits at most 100 ms); narrow track header and Master row fit their controls; Shift+S / Shift+M after typing in the library; undo after duplicate / delete in the middle no longer reloads every track (thanks to Marcel); "slow UI event" lines in the log.

### v1.4.6 Beta · 1 Dec 2026
- **Playback on big mixes:** the Master row no longer redraws the whole mix after every edit, mute or volume change (a 6-hour mix took all cores for ~90 s, even with the row hidden, and the playhead jumped); it draws 30 s pieces in view on one low-priority thread, only those an edit changed. Match / Related no longer recompute the list during tempo glides; edits no longer lock the effect engine.
- **No dropouts:** the songs' audio is read ahead in the background (the next block of every playing song, the first blocks of songs about to start); the render thread runs at audio priority and song decoders at low priority while playing. On a 105-song test mix: 0 dropouts, slowest block 4 ms.
- **Drops of many songs** go in like Load to Project ("Building your mix", Cancel; 105 songs ~9 s instead of ~30 s), chained from the drop point; the view after a load shows the songs it placed.
- **Master row:** only while the Master has a plug-in; the eye hides the lane; toolbar "Master" button hides the whole row (small screens). No crash when quitting while it draws.

### v1.4.5 Beta · 30 Nov 2026
- **DJ effect windows:** every DJ effect in the GlideMix mixer look with a screen of its own; new DJ Filter, DJ Echo, Chorus and Limiter; BuildDrop and LiftLab by GlideMix Studio as DJ effects.
- **Master row:** the mix as one sharp waveform, the Master effects' lines edited like a song's (bends, S-curves, Set value), an eye to hide the line, the beat grid through See-through.
- **Knobs follow automation** (DJ effects, VST3, Audio Units) while playing, and show the line's value at the playhead when stopped; turning a knob by hand overrides its line until Re-enable. Effect lines read 0-100 % of the knob's range.
- **Playback on big mixes:** the 1.4.4 stutter of playhead and meters on mixes with many songs and band lines is fixed (UI thread 91 % -> 18 % busy on a 105-song test mix). Windows About no longer says "dev build" (release-mode build).
- **While playing:** lane click can mark the spot (option, also in the ruler menu); Shift+S / Shift+M on the song under the mouse; Duplicate lands under its song; undo fix for track changes. Thanks to Marcel Moch (Marc Mont) for the reports and patches.

### v1.4.4 Beta · 30 Nov 2026
- **Consolidation:** a full review of the app; the bugs it found fixed (shortcuts, undo and redo, menus, start-up and more).
- **Clean-up under the hood:** old unused code removed, a quicker start.
- **Mac:** macOS 13 or later.

### v1.4.3 Beta · 30 Nov 2026
- **On the beat:** with SYNC on, dragged songs keep their beats on the project's beats (Snap off: whole beats; Snap on: the Snap unit in whole beats; anchor links re-locked); "… ms off the beat" in the song header with Put on the beat (also clip menu > Beat grid). Cmd/Ctrl-drag stays free.
- **Match / Related:** candidates judged in the key they will sound in with Keylock off; energy direction Any / Hold / Lift (+2 key allowed) / Calm down; safe keys first in Related.
- **Transition window:** key advice from the keys both songs sound in (safe / lift / careful / clash).
- **Beatgrid editor:** Grid from switch; notes when DJ apps disagree on tempo (two apps agree, ours matches neither), bar 1 or a constant offset, each with a one-click fix.
- **DJ apps:** Serato hot cues and saved loops read from the files (Serato Markers2, on GlideMix's clock); "Cue points from > Serato DJ"; Mixed In Key's database found on Windows.
- **Preferences** redesigned: sidebar + search, one row per setting with an (i), changes apply at once, GlideMix accent.
- **Main FX:** drag modules and VST/AU plug-ins to reorder (plug-in order saved with the project, one undo step per move).
- **Mac:** own PortAudio build with the CoreAudio start/stop deadlock fixed.
- **Speed:** big mixes load about twice as fast (242 songs 54 s -> 27.5 s).
- **From Marc's requests:** tempo lane fix; lane clicks while playing can leave the playhead alone; several library songs dropped at once chain like Load to Project.

### v1.4.2 Beta · 29 Nov 2026
- **Main FX tab** (for everyone, demo included): master effects (Filter, Echo, Reverb, Roll), Scene pad, BuildDrop modules (Isolate, Build/Drop, Release, Pads) with LATCH, VST3/AU modules with output stage, voice over with its own effects; REC writes moves that play back and export; x deletes one recorded line; pickers; sideways rack.
- **Click-to-seek** anywhere in the lanes (waveform or empty space), also while playing, snapping to the painted lines; the hover guide shows where a click lands.
- **Beat grid from** setting (default GlideMix's own analysis; rekordbox, Serato, Lexicon, Traktor, Engine DJ, VirtualDJ, Mixed In Key); one-time offer after updating to move songs on another app's grid to GlideMix's own; Load beat grid / tags from a DJ app.
- **Mixed In Key** as a DJ app: database (key, energy, tempo, grid, cues, collections) or its GEOB frames in the files. **Cue points from the DJ app** by default (hand-placed cues first).
- **Tempo level:** every app's grid on GlideMix's 98-196 BPM level with the app's beats kept; hip-hop, R&B, reggae and similar genres on 75-150.
- **Sections** placed by number on the song's own grid (exact bars).
- **Serato:** grids and tempo maps from FLAC, Ogg, M4A, AIFF and WAV; kept beat maps read again once so the 51 ms clock correction is right.
- **Windows small PCs:** the finer time-stretch engine everywhere (stretched beats were 4-14 ms early with the faster one; 13 % of one core for four songs on a 2-core PC).
- **First start:** Samples, Related and Main FX tabs open once the library is docked and are retried until open (a slow first start on Windows showed only two tabs).
- **Tests:** project fixtures stamped with GlideMix's schema version, ripple test for GlideMix's gap closing, engine resampler cost check skipped on small machines: all suites pass.

### v1.4.1 Beta · 28 Nov 2026
- **Deleting many songs:** the core removes several tracks first and sends one reload; the lanes and track headers drop the gone rows in blocks (scroll kept). Undo/redo of several tracks at once reload once too. 200 songs: delete 35 s -> 0.7 s, undo 10 s -> 0.4 s.
- **Waveform overviews** (library and Project tab) reach the interface as one packed buffer instead of thousands of small objects: rebuilding the Project tab after a song was removed from a 200-song mix fell from 2-4 s to ~0.5 s (it was mostly garbage collection). Same picture.
- **Adding songs to a big Studio mix:** keyboard navigation keeps its panels when the tracks stay the same; the timeline refreshes only rows that changed (and "audible" only around solos); the track and clip menus check "Make stereo" from their own track and the next one. 20 songs onto 237: 26 s -> 8 s.
- **Crash fix:** File > New, then File > Open recent, could close GlideMix (1.4.0): the window's previous track-header list, already torn down, still reacted to the project change.
- **Mac menu bar:** File > Open recent updates during the session (it stayed grey on a fresh install until a restart).
- **Tempo:** new projects start at 120 BPM, not the last project's tempo (no more preference write on every tempo change); saved projects keep theirs.
- **Legendary:** Load to offers 2/4/6/8 lanes like its Lanes button; songs without a background decoder log "converted after import" and leave the convert-ahead slots to MP3s.
- **Tests:** fixtures stamped with GlideMix's own schema version (8 player tests failed, the editing tests crashed); start-up accessibility assert quiet.

### v1.4.0 Beta · 28 Nov 2026
- **Legendary workspace:** MixMeister's way of working, our own code: half waveform (one loudness outline from our analysis) with beat stripes, Lanes button (2/4/6/8/Unlimited, songs dealt round-robin per lane, one undo step), Snap 8 measures-1/16 on the beats of the song under the mouse, the strip rule (overlaps cut where the music is silent), Fade and cue next in Perform. Picked on first start or in the Workspace menu. Load to > N lanes there sets the Lanes button; songs at another sample rate are converted (MP3 on the decode workers, other formats right after import).
- **Proxy-backed clips / song cache:** songs are no longer copied into the project while they load. Each is decoded once (every core but one, nearest the playhead first) into a cached proxy and the timeline reads its blocks from there; exact lengths stored at analysis let a 200-song mix be laid out before any audio is decoded. Cache 10/30/100 GB with Clear cache; disk-paced writing for slow SSDs, the log on its own thread. 50 songs Load to > Project on an i3 PC: 38 s -> 8.4 s; worst first-load pause ~30 s -> ~2 s; 100 songs on 8 lanes on the Mac ~9 s.
- **Loading:** Load to > Project / 2-10 lanes, every song linked IN on the previous OUT (long intros too), Building your mix card with progress, time left and Cancel.
- **Mixing:** Project tab multi-select, block drag and Delete with the gap closed (lanes mixes too, one undo step, transition names kept); number-key ratings; transitions own their lines (anchor moves never touch lines they didn't make or lines drawn by hand).
- **Fixes from the 1.4.0 regression:** crash on undo/close with several project windows (tempo-line and warp hooks per window); New/Open reuse the window; messages on the app's monitor; Snap restored after Legendary; start-up library rescan once and quiet; empty new project needs no save; microphone input opens only for monitoring or a visible record meter (a CoreAudio deadlock froze the app when it was opened and closed right away); 15 ms ramp on stop/pause (no click); Getting started keeps the music folder as a watched folder.

### v1.3.14 Beta · 21 Nov 2026
- **Big projects:** loading many songs slowed down with every song (minutes of UI freezes at 100-200 songs). Profiled and fixed: muse `Asyncable` looked connections up by walking all of them (the accessibility controller holds one per control of every track) -- now the set's own lookup; closed windows no longer walk all navigation sections on every focus change; transition pills insert rows for songs added at the end instead of rebuilding all; the Project tab works the transition list out once per refresh. 200 songs: ~3.5 min, longest freeze 15 s (was: 66 songs after 3 min, freezes up to 48 s).
- **Lines:** hover on the volume / band lines shows an up-down cursor and the value, no dot; drag moves the stretch between two points (the volume line too); a plain click seeks; double-click adds a point.
- **Delete:** a song's gap closes only when its whole lane is gone, and only that seam closes (everything after moves by one amount); a deleted piece never reflows the mix (it re-anchored every song, up to an hour of shifts). A song that lost its IN piece is matched by lane + IN.
- **Undo view:** undo/redo keep the current zoom and scroll; a click in the History panel restores that step's view.
- **Join crash:** `ClipParameterAutomation::Paste` spliced a clip's Bezier line at a point a hair past its end (clip-length rounding, typical with short repeats) and `Curve::Splice` threw `invalid_argument` ("Invalid automation splice"), uncaught -> `std::terminate` (seen in a user's Windows dump, ~1 in 4 joins). Splices / stretches now hold the line flat up to the paste point and fall back to the envelope if the curve maths refuses; `WaveTrack::Join` removes the old clips only after every paste succeeded, and the Join command catches and leaves the track unchanged.
- **Plug-in lines:** every plug-in line takes the press like the volume line (a press used to fall through to the clip, so a double-click's clicks selected the song, the point could vanish and later clicks hit the selection's shelf -> point spam and huge undo stacks).
- **Plug-ins after Validate:** the effect actions recompute their enabled state when the plug-in list changes (they stayed disabled until the next UI-context change).
- **Removed effects:** removing or replacing an effect drops its curves from the track's clips and closes its open line (they stayed drawn with no way to reach them); undo restores both.
- **VST3 stepped:** a parameter counts as stepped only with 1-24 steps (as for AU and the extractor path); 0-100 % controls with 100 steps (wet/dry) ramp and take S-curves.

### v1.3.13 Beta · 21 Nov 2026
- **Name:** GlideMix Studio (app title, window, About, texts); bundle id, data folders and file names unchanged.
- **Per-edit stalls:** `MixHouseLibrary::tracks()` file-name lookups now go through the `track_locations` filename index (`IN` subquery) plus a new `library(location)` index; before, every lookup scanned the whole library (~37 ms on 108k songs, 150-300 per edit from the key-match, now-playing and transition passes). Reported and measured by a user: 10-15 s -> 0.3-0.6 s per edit.
- **Backup:** the project autosave is written 1.5 s after the last edit (at most every 10 s) instead of after every history step; a stall watchdog logs UI-thread pauses over 300 ms.
- **Covers:** read on a worker thread, "no cover" remembered; Samples no longer reload when a rescan found nothing.
- **Grid:** one rule for lanes, clips and ruler (`gridplan.h`): bar lines doubled until 28 px apart, beat / half bar and 8th-64th levels only from 16 px, phrase shading 16 / 4 / 1 bar / 1 beat from 80 px, all on device pixels; clip widths rounded to device pixels (no more 3-px smear inside clips). Ruler numbers every 1/2/4/8 bars, beats as 1.2 / 1.3 close up.
- **Look:** Charcoal canvas #131417 for rows and empty space (no row tint, selection +7), whole-row hover, ghost slot under the last track (click = new track), Creative set (colours 121-163) in clip/track picker and accent colours, new tracks walk that set round the hue wheel (Color by key off for new tracks), Inter bundled as the default font, hover brightens controls, white-dot faders with the track-colour line, knobs scale with track height.
- **Waveform size:** toolbar button + vertical slider, 0.2-1.5 (setting `projectscene/waveformScale`), applied to the plain, HD and colour waveforms.
- **Editing:** plug-in search in Add effect (`FilteredFlyoutModel`), Preferences search over every page's labels; a single click on an automation line no longer adds a point (double-click, menu, keys); tempo line in Undo/Redo (UndoStateExtension); volume/pan one undo step per move and typed dB values; Snap off = no bar lock and no magnet.
- **Fixes:** deleting or restoring a soloed track refreshes the other tracks' audible state; exported tracklists start a song where its gain line leaves 0 and skip disabled clips; ratings set in the Related view repaint in every open list; accessibility crash on a destroyed item (muse).

### v1.3.12 Beta · 18 Nov 2026
- **Second window (Mac):** opening another window could crash GlideMix in 1.3.10 and 1.3.11, because the text-expander check reused a list that had already been freed. The list now lives only as long as the check, and the check runs once per app start.
- **Getting started:** the text-expander note waits until the wizard is closed.
- **Library scan:** "Library scan finished" (and a scan error) shows once, not once per library panel.

### v1.3.11 Beta · 18 Nov 2026
- **Line clicks:** with a time selection, a press on a line started "shelf" mode and a click without a drag added nothing (only the hover preview dot showed); on the band lines a press also started a segment drag. Now a line gesture needs a 4 px move before it starts, and a plain click adds a point at the clicked spot (volume and band lines, with or without a selection). Sub-pixel mouse moves on Windows no longer count as a drag.
- **Volume points:** the volume line draws every point (`allPoints`), so a point clicked onto a flat stretch no longer vanishes once deselected.

### v1.3.10 Beta · 18 Nov 2026
- **Band boost:** LOW / MID / HIGH run −50 dB .. +10 dB (MixMeister's range, measured on Fusion). The engine multiplies each band's cut line by a new boost line (`lowBoost` / `midBoost` / `highBoost`, 0..1 = 0..+10 dB, linear in dB); stored values stay 0..1, so older builds and transitions are unaffected. Knob and lines show both as one line (0.8 = 0 dB); knob tooltip in dB; point labels and Set value in dB. New engine check: a band's boost line raises its band only.
- **Line keys:** V / B / M / T / C over a song put a point under the mouse (pointer read at key time) and bring that line to the front (others dim and take no clicks). From a line opened alone, V closes it, B/M/T/C open their own line alone. The band lines button resets the front line.
- **Band points:** right-click menu (Set value, straight / S-curve, Delete) on every band point; right-click exactly on a band line = "Add point here" (song menu everywhere else); drag between two points moves that stretch (no point added); every band point is drawn; Delete/Backspace right after clicking or adding a point removes that point.
- **Text-expander guard (macOS):** a Backspace/Delete posted by another app within 0.35 s of a typed key is dropped, plus that app's keys for 1 s; a one-time note per running expander (Typinator, TextExpander, aText, espanso, Keyboard Maestro, TypeIt4Me). Windows: not yet.
- **Fixes:** Delete on a song header aborted the app (the header was destroyed inside its own key handler) and one key press could delete two songs. Default song height 116 → 128 px so the knob names fit.

### v1.3.9 Beta · 16 Nov 2026
- **Band knobs:** LOW / MID / HIGH / COLOR knobs in the song track header (TrackBandKnobsModel). A knob shows its band at the playhead; turning moves the band's whole line on the track by the same amount, keeping its shape and curves (Au3ClipGainInteraction begin/apply/endBandShift; COLOR recombines the Filter effect's low-pass and high-pass lines). Middle = no change, double-click resets, one undo step per turn; the wheel scrolls instead of turning. Knob rings in the line's colour; knobs grow with the track height.
- **Band lines together:** a toggle (volume automation icon) in front of LOW shows all four lines on the song as editable lanes; a band with no line shows flat at "no change". A press goes to the nearest line among the volume, edited and band lines (BezierAutomationLane.nearestWins), so the volume line no longer takes a drag meant for a band.
- **Shading:** fills from "no change" to the line, also for a line opened alone from its name; Preferences > Waveforms > "Shade what the Low, Mid, High and Color lines take away" (on by default). HIGH colour #4A9BFF (was yellow), also on the transition pill's High lane.
- **Header:** the knob row shrinks with the header (SAMPLES icon-only when narrow), so the effects panel no longer pushes buttons under the meters.

### v1.3.8 Beta · 16 Nov 2026
- **Match keys:** per-mix toggle (TEMPO lane button left of Follow tracks + toolbar KEYS, saved as the `glidemix_keys` project attribute). After every edit, an incoming song with no transpose of its own whose key clashes with what the outgoing song sounds in at the transition's middle gets the shortest compatible transpose, if it is at most the Preferences maximum (1 or 2 semitones); it is part of that edit's undo step. Hand transposes are never touched; off puts only the matched songs back. While off, a new clash it would fix makes both buttons flash amber for 5 s.
- **Rate mix:** library header button for a playlist or crate; each song is rated 1-5 into the next one (keys, tempo change with half/double time, energy, intro/outro length, vocal phrases at both ends), with reasons, in a "Mix into next" column, and an overall score.
- **Auto-Keylock:** Preferences > Transitions; with Keylock off, a song whose tempo line is ever more than the set percent from its own tempo keeps its pitch, decided once per song (per-clip keylock in the engine; off by default).
- **Effective key:** with Keylock off, the shown/matched key adds 12·log2(speed) semitones (clip label, key colours, harmonic flow, Match key, Match related); Keylock on unchanged.
- **Beat window:** the preview loops in the player itself (no engine restart at the loop end; macOS swaps a new render in at the end of the current loop, Windows reloads in place); loading a pattern no longer stops playback.

### v1.3.7 Beta · 16 Nov 2026
- **Cmd+D on a range:** a dragged range wins over a clip that only has keyboard focus; on a song lane the copy is inserted and every clip starting at or after the insert point, on every lane, moves later by its length (the next song inside a transition too). A range on a sample line keeps overwriting. Each loop is an undo step.
- **Continuation pieces:** the rest of a song after a loop or a split (same song, same lane, starting where its earlier piece ends) is no new song: no transition zone or pill comes in on it, and the SONG/MIX counters and harmonic flow count it once.
- **Workspace background:** Charcoal and Grey lane backgrounds (Appearance + Waveforms); the colour waveform's clip body follows it, Color intensity tints it, See-through shows the lane.
- **Colours:** a bright row on top of every palette, a Custom button for the system colour picker (clips, tracks, accent), clip and track palettes stay open after a pick.
- **Intensity:** back in the clip and track Color menus; a track set below full keeps its strength while View > Transparent clip background is on.
- **Sample lines:** a hidden sample line stays hidden on vertical zoom.

### v1.3.6 Beta · 15 Nov 2026
- **Anchors per project:** IN/OUT edits are saved in the mix (`glidemix_anchors` project attribute), no longer in the library; a song's library anchors are copied into the mix on first use, so changing them later never moves old mixes. The IN/OUT flag menu has **Use these anchors in new mixes**; **Reset anchors** returns to the song's library anchors. Anchor moves and Reset are undo steps. Checked: a mix saved with 1.3.5 exports sample-for-sample identical in 1.3.6.
- **Transition pills switch:** PILLS toolbar button and Preferences > Transitions "Show transition pills on the timeline" (default on). Off hides the pill and its lane lines only; the volume fade points stay. Toolbar buttons changed while a dialog is open now update when it closes.
- **Toolbar:** right-click a button > Remove from Toolbar; Customize Toolbar lists every button (the ones in the toolbar dimmed), in a fixed order, with an "empty toolbar" start; an emptied toolbar keeps one row so Customize stays reachable.
- **Stems install (Windows):** broken `cpython-*` folder links left by an earlier uv install are removed before installing.

### v1.3.5 Beta · 15 Nov 2026
- **Beat warp:** a stretch of a song's beat map that runs at double or half the grid's tempo is evened out to it before the warp follows the map; a map still a third off after that is not followed (the song plays straight). Only songs the warp already followed are affected. The Beatgrid editor and the status line say where and how far off it was.
- **Saved mixes unchanged:** projects saved before 1.3.5 keep the earlier warp for the songs they hold (a `glidemix_warp` project attribute lists them once saved); new projects and newly added songs get the repaired one. Checked: a mix exported with 1.3.4 and with 1.3.5 is sample-for-sample identical.
- **Stems install (Windows):** every uv call copies instead of linking (UV_LINK_MODE=copy), so OneDrive's file filter no longer blocks the venv's python.exe (os error 448).
- **Drags:** a sample let go on a sample line stays there (sample lines counted as taken for every clip before).
- **Effects on clips:** the processed clip is found again when the effect puts it on whole samples (Reverse); a multi-clip run stops at the first failure or Cancel and is undone; Reverse asks first with 4 or more whole songs selected.

### v1.3.4 Beta · 14 Nov 2026
- **Crash:** the IoC lookup no longer dereferences a missing context when a QML popup is torn down after its engine has gone (NavigationSection's destructor crashed a few seconds after the first start following the 1.3.3 update).
- **Tempo:** a track matched double- or half-time no longer switches Follow tracks on; the tempo lane's Follow tracks button blinks for 8 s and the status bar explains (other tracks more than 8 % off still switch it on).
- **Header:** the DJ clock measures the project-name tab's real width before deciding which readouts step aside.

### v1.3.3 Beta · 14 Nov 2026
- **Project tab:** shows the open project's name ("Untitled project" when new, * while unsaved) with a menu on click or right-click: Save, Save as, Rename (closes, renames the file and its SQLite side files, reopens) and Delete (closes, moves the file to the Trash, takes it off the recent list). The Mac title bar no longer repeats the name.
- **DJ clock:** each readout reserves room for its widest normal value and label, so phrase names and bar counts no longer shift the readouts beside it; readouts a little wider and taller inside the same header.
- **Library speed:** a beat grid edit re-reads only the edited rows instead of the whole in-memory song index.
- **Adjust BPM:** scaling a song's BPM in the library now notifies the app, so the open project's beat grids follow.

### v1.3.2 Beta · 14 Nov 2026
- **Stems engine on Windows:** the install no longer stops at step 2/4 when OneDrive's file filter blocks uv's Python folder link (os error 448; the environment is then made from the downloaded Python), nor at the end after the move (the environment is made again in place). The installer pins a tested uv version (Mac and Windows) and no longer logs Hugging Face warnings.
- **Install messages:** a failed install names the reason (download, disk space, OneDrive, or the first error line); Cancel says Cancelled; an install cut off by quitting is removed at the next start.
- **Tracks view:** lanes added below the top (Separate stems, Split into stems) no longer scroll the view to the last new lane; stem lanes don't take the song's selection or focus.
- **DJ clock and bottom bar:** tabular figures and steady readout widths while a song plays, so the readouts stop shifting as they count.

### v1.3.1 Beta · 13 Nov 2026
- **Onboarding:** Getting started has seven pages (theme, waveform look with the recommended transparent single wave preselected on a first start, your music + analysis speed, stems engine, Keylock / key notation / DJ clock, plug-ins with custom VST3 folders and a scan, workspace); Skip setup on every page; Help > Show onboarding reopens it with the current settings; the library's scan summary is a status line while it is open.
- **Interface size 50-200 %** (Qt scale factor at start-up): View > Interface size, Preferences > Appearance slider with 100 % in the middle and Reset, page 2 of the wizard; Restart now, and the wizard resumes on the same page.
- **Performance:** the DJ clock and bottom bar cache each song's key, tempo, beats, phrases and mix point per project change; a 32-song set no longer spends a third of the main thread in library queries.
- **Tempo:** labels, clock and bottom bar show the heard tempo of songs matched double- or half-time; the tempo line, Follow tracks and Master BPM are saved with the project and mark it unsaved when changed.
- **Fixed:** transition names dropped on save when a song's IN sits deep in the one before; the DJ clock fits the header at any interface size (least needed readouts step aside); "1 BAR LEFT"; a crash on Restart now in the wizard.

### v1.3.0 Beta · 13 Nov 2026
- **Beat maps and bending:** songs whose tempo moves are bent onto the project grid beat by beat during playback and export (Rubber Band ratio per block through the song's beat map), and drawn bent. Maps from Serato 5 (Serato Tempo Map), GlideMix's own analysis (Beat This! beats, cleaned, snapped to onsets, smoothed; only for songs that fail a steady test) and Lexicon's tempo markers; the first that counts the same beats as the grid is used. On 200 test songs, 72 % of Serato's beats have a GlideMix grid line within 20 ms (was 43 %).
- **Grids:** MP3 timing offsets fixed for rekordbox, Serato and Lexicon grids; steady songs' grids moved onto the hits; a new song lands on the nearest beat with SYNC off; File > Import is beatmatched like a drop; the beat grid editor's metronome follows the beat map.
- **Timeline:** bars-and-beats ruler by default, the project grid drawn inside the songs, see-through songs (View > Transparent clip background, Color > See-through, Intensity's Invisible track background).
- **Export each track separately (stems):** one file per audible track, full mix length, rendered by the engine.
- **DJ clock:** Song left / elapsed, bar and beat, phrase and bars left, next-mix countdown, tempo and stretch, mix length, memory; shown or hidden from the clock menu's Show (Complete = all); follows the audience playhead during PERFORM; NEXT MIX flashes in the last 32 bars before a mix, SONG LEFT in the last 32 bars of the last song (right-click to switch off). Bottom bar: tempo, selection in bars, mix summary, harmonic flow (replaces the Selection / Duration clocks).
- **Reanalyze**, **Reanalyze (constant BPM)** and **Reanalyze (variable BPM)**: GlideMix's own detection, other apps' grids ignored; the song keeps GlideMix's grid afterwards. Lexicon-tab drags get a grid fitted through all of Lexicon's markers.
- **Fixed:** a crash when zooming in on a bent song; Windows: Show in Explorer.

### v1.2.9 Beta · 12 Nov 2026
- **Beat:** a step sequencer for your own one-shots, opened from the sample line's BEAT button. Rows from the Samples tab, 16/32/24 steps a bar, 1-16 bars (scrolling sideways), MPC-style swing with a per-row swing mix, accents, cut itself, choke groups, polymeter rows, Euclidean fills, row tools (fill, rotate, reverse, invert, copy/paste, clone), Attack / Release / Key shift, and a graph editor per step (velocity, pitch, pan, shift, repeat, length, reverse, distortion, filter, reverb). Renders to one seamless 24-bit loop on the sample line that follows the song tempo; the pattern is saved beside it for Edit beat / Update beat.
- **Beat starter:** 18 genres and Random fill the rack from the user's own samples by kind of sound, with the genre's groove, swing and tempo; dice per row, New sounds, lock, New groove, tune a row to the song's key; Save pattern / Your patterns.
- **Clip right-click** on samples and songs: Show similar sounds and View pack (open the Samples tab ranked or filtered), Add compatible sound (a key-matching loop onto the sample line), Resample, Send to Beat, Create variations (loops keep their length: reversed, chopped, stutter, dark; one-shots: reversed, up 5, down 7, dark), Split into stems, Show in Finder, Export audio, Consolidate, and Disable / Enable (the clip stays, faded, silent in playback and export; saved with the project).
- **Sample line:** the eye moved into the song's SAMPLES button and hides the line completely; BEAT sits under FX / M / S. New song lanes open at full height.
- **Library columns:** Remixer, Mix, Label, Producer, Lyricist, Extra 1/2, Danceability, Popularity, Happiness and Date Modified from Lexicon; File Modified, File Created and Size from the drive; all sortable; the less used columns grouped in submenus.

### v1.2.8 Beta · 12 Nov 2026
- **Samples tab:** your own sample and sound-effect folders, scanned in the background into a separate sample list (40,000+ files in minutes, seconds after that). First folder level = category tiles, second = packs; BPM, key, loop/one-shot and bars read from the names; sortable, movable columns; thin waveforms; preview at the mix tempo (loops) or own speed (one-shots), Up/Down preview, shared preview volume; Show in Finder/Explorer; disks that are not connected keep their samples.
- **Sample line:** a SAMPLES button on every song lane opens a "Sample line" right under it (eye button to fold it, saved with the project). Drops onto it: loops snap to the nearest bar with their BPM as raw tempo and Follow song tempo on (half/double folded), one-shots land where dropped at their own speed; a drop never cuts a sample already there; several files line up. Samples dropped on a song lane are refused with a hint. Samples never count as songs (SONG counter, transitions, tempo line, Sounds like reference, lane picking).
- **Save as sample:** right-click a selection inside one song: a 24-bit WAV of exactly that range (the clip's own audio, no volume line or effects), named "<song> 8 bars 128 Am", saved by default in the Projects folder's Samples folder (system save window, last folder remembered), in the Samples tab at once.
- **Stems of a selection:** Stems as samples (drums, bass, vocals, other, all four) and in place: Remove drums / bass / vocals / other from the selected part only (short edge fades), or Split into stems (four stem lanes holding only that part, the song silent there). The whole song is separated once and cached, then the range is cut out. One undo step each.
- **Fixed:** stem lanes go under the song's sample line; the SONG counter no longer counts stem lanes; a sample folder added under another spelling of its path is not listed twice; sample lists from earlier test builds are read again correctly.

### v1.2.7 Beta · 11 Nov 2026
- **Volume Fade (MixMeister's Beatmix 8 bars) is the default transition** for new pairs and Mix Now: the outgoing song 0 dB at its OUT to -6 dB over 32 beats (straight), silent a quarter beat later; the incoming song silent until its IN, -6 dB on it, 0 dB 32 beats later. Volume only, no EQ. A stored old default (quick crossfade + bass swap) moves over once; a transition picked by hand stays.
- **Fades follow the anchors.** Dragging an OUT or IN anchor moves every song after it and writes the pair's transition again from the new anchor, clearing the old fade wherever it was left (also where it slid with the song on an IN drag). A linked anchor stops where the songs can no longer follow, so IN and OUT never come apart. Transition names survive undo.
- **Deep IN anchors:** a song whose IN lies far into it may start before the song it mixes out of; the pair is still a transition (it was taken for stem layers when the overlap was large). A fade cut short by the end of a song stops at the level reached instead of sliding to silence.
- **Right-click on an IN / OUT flag:** Volume Fade (MixMeister), GlideMix transition (crossfade + bass swap), turn the transition off/on.
- **Ghost waveform:** where the volume line is silent (before the IN, after the cut) the song is drawn faintly from its HD analysis. Drawing only.
- **Sounds like column in the main library** (sortable, closest first; unmeasured songs last) and a **"Sounds like: at least N %"** rule in the Related settings; click the set rating star again to clear the rating rule.
- **Fixed:** Delete/Backspace on the timeline lost out to the library's own Delete shortcut (it applied app-wide whenever a library row was selected); a deleted song left its empty lane behind under its name (now removed in the same undo step); lanes 2, 3, 4 came in twice as tall as lane 1 (a new lane copied the other's height before its Single wave doubling).

### v1.2.6 Beta · 11 Nov 2026
- **Sounds like.** During analysis every song gets a sound fingerprint of about 40 numbers: timbre (MFCC, mean and spread), brightness, the balance of five bands, noisiness and groove, measured on the song's loud main parts, not the intro or breakdowns. Stored in the library.
- **Related sorts by sound.** The Related rules (key, BPM and the others) still pick the songs; among them, the ones whose fingerprint is closest to the song under the playhead come first, a little lower for another compatible key or a few % of BPM away. The Related tab's new **Sounds like** column shows the share of the whole library that sounds less alike (100 % = the closest song of all).
- **Background measuring** for songs analysed before: one light pass per song (a decode, no beats or key) at the lowest priority, newest songs first, waiting while anything plays or songs are being analysed; songs on an unplugged disk are tried again next start.
- **LED meter** above the clock: 40 × 7 dots of the mix the audience hears (Play, or Perform while performing), in a colour sweep from red lows to violet highs; dark when stopped; right-click to hide.
- **Loop bar under the ruler:** loops are drawn, moved, stretched and switched on/off in the strip under the time numbers; a click on the numbers only moves the playhead.
- **Audio setup and Music library** moved beside the Workspace picker; the Workspace label is centred over its box. Fixed the top toolbars running off the window's edge when one grows after start-up.

### v1.2.5 Beta · 11 Nov 2026
- **Edit like in Ableton.** Z zooms to the selection, X goes back one step at a time, = and - zoom; ⌘/Ctrl+E splits (was ⌘I), ⌘/Ctrl+L loops the selection or clip, ⇧⌘/Ctrl+Shift+J crops, R reverses (Record moved to F9), ⌘/Ctrl+R renames, ⌘/Ctrl+1–4 finer grid, coarser grid, triplets, snap. A saved shortcut list moves to the new keys once, where it still had the old ones.
- **Right-click menus in Ableton's order** on a selection, a clip and the empty timeline: Cut, Copy, Paste, Duplicate, Delete; Zoom to selection / Zoom back; Split, Join, Split at silences; Loop, Crop, Reverse, Silence; Cut time, Paste time, Delete time; Snap to grid and a Grid submenu (1 Bar to 1/32, Narrow, Widen, Triplet).
- **Thin automation lines with values,** like Logic: a thinner line and small dots, and the value beside each point: dB on volume lines, % on effect lines, BPM on the tempo line.
- **Icon-only toolbar in category capsules:** levels and metronome; Sync, Keylock, Link; Snap; Tempo, Energy; Perform, Stop, Broadcast, Mix now; Arm, Re-enable (now a switch). New Keylock, Arm, Mix now and Reset view icons; every tooltip says what the button does.
- **⌘/Ctrl+A** selects all songs while the song list has the keyboard, the whole timeline otherwise.
- **Fixed:** a crash when zoomed in to single samples with clips just off screen (seen with 40 songs in a mix).

### v1.2.4 Beta · 10 Nov 2026
- Library preview fixes.

### v1.2.3 Beta · 10 Nov 2026
- **No more long freezes with a big library and many smart playlists.** A beat grid change (Alt+arrow keys or the Beatgrid editor), adding songs or starting up recounted every smart playlist with a full pass over the library each, on the main thread: up to half a minute with 70 playlists and 50,000 songs. Now the library is read once and the counting runs in the background, shared by every open song list.
- **Set IN and OUT anchors from the keyboard:** ⌥/Alt+I and ⌥/Alt+O at the playhead on the selected song (changeable under Shortcuts).
- **Rename a project** from its … menu on the Home page.
- **Fixed:** the Related tab's search box did nothing (it now narrows the related songs with the library's search terms); Windows showed "GlideMix 1.1 beta dev" in Task Manager.

### v1.2.2 Beta · 10 Nov 2026
- **Tempo-synced plug-ins follow the beat.** VST3 and Audio Unit plug-ins (loopers, tape stops, beat gates, beat FX such as TimeStop, Maddix Rumble, Serato Hex FX, Trance Gate) now get the tempo (tempo lane glides too), the beat and the bar, counted from bar 1. Before, they loaded but did nothing.
- **Fixed:** AIR plug-ins (and others that carry their own Qt, Serato Hex FX too) crashing GlideMix a few seconds after opening (Mac); a crash when quitting with plug-ins like TimeStop or Hyperlift loaded.

### v1.2.1 Beta · 9 Nov 2026
- **Customize the toolbar, like Safari.** Right-click the toolbar (or its gear): drag buttons in, out and along it; Space and Flexible Space; icon and text, icon only or text only, with new GlideMix icons for SYNC, TEMPO, ENERGY, KEYLOCK, LINK, PERFORM, MIX NOW, ARM and RE-ENABLE; the default set puts it back. An emptied group leaves no gap.
- **Key column your way:** plain text, coloured text or coloured badges (Preferences > Music library).
- **Fixed:** empty tooltip boxes; submenus that opened only on a click; the transition dot at a clip's edge adding a new dot on every drag; track headers a few pixels below their timeline rows; the library sidebar flashing to the top while songs are analysed; Color > Intensity in the track header menu; square OK/Cancel buttons in popups.

### v1.2.0 Beta · 9 Nov 2026
- **A new, modern look.** Rounded buttons, fields, lists and menus; every panel is its own rounded card with a small gap around it. Buttons are pills: purple when on, a thin outline when off.
- **A display at the top:** clock, key, energy and place in the mix (song 2 of 4) of the song under the playhead, processor and disk use, a light that is green while playing.
- **Toolbar in groups,** each in its own capsule: play controls, editing tools, SYNC/TEMPO/ENERGY/KEYLOCK, LINK/PERFORM, MIX NOW/ARM.
- **New knobs and faders:** flat knobs with a thin arc in the channel's colour (hover or turn for the value); slim faders with see-through glass caps, also on track volume, zoom sliders and the meter.
- **See-through menus** with a soft blur behind them (Mac; Windows 11 menus and lists), drawn by the system.
- **Library toolbar on top:** New, All, Select All, Analyze, Match and Related in one row with the Key Wheel; the search below.
- **Light theme in GlideMix purple** instead of pale lavender. Smaller touches: rounded dialog buttons, ROOM/CUE pills, the Workspace name above its picker, LOW/MID/HIGH/COLOR pills on each track.

### v1.1.33 Beta · 9 Nov 2026
- **Match.** A library button that lights the Key cell green for songs that mix with the song under the playhead (the incoming song in a transition), in every list, following the playhead.
- **Related.** A tab with the full song table for the songs that go with the song under the playhead: same key first, then the closest BPM; sorting, drag and double-click as in the library.
- **Match and Related rules** (gear next to Match), shared by both: BPM ± % with half/double tempo, key width, energy, year, date added, history (songs played around it in GlideMix's History), same artist (also "feat." in titles), genre, composer, remixer, label, colour, rating (stars), comment text, any tag column, file format.
- **Charcoal theme.** Following the system now means Charcoal on a dark Mac or PC; the previous dark theme stays, renamed Grey.
- **Sorting:** a third click on a column header goes back to the view's own order. A new or opened project shows the Music library tab first.
- Fixed: black pencil and plus icons in the Workspace menu.

### v1.1.32 Beta · 9 Nov 2026
- **A faster library.** The song list holds the whole collection in memory and asks the database only for the order of a view, so there are no more 2000-song pages: scrolling to the end, sorting (20-100 ms on 36,000 songs) and searching (about 30 ms) no longer stall. Edited songs are re-read one by one; rows are recycled while scrolling. rekordbox XML, Lexicon and the DJ apps show every song too.
- **Select All -> Analyze** reaches every song in the list; never-analysed songs go first and the Analyze count goes down live.
- **Import from Rekordbox XML** shows a small progress window and what it found.
- Mac: quitting while the DJ apps were still being read could crash GlideMix. Fixed.

### v1.1.31 Beta · 8 Nov 2026
- **Windows: freezes with network drives fixed.** Since 1.1.29 GlideMix checked all drives every few seconds for DJ libraries, on the main thread; a mapped network drive that was offline or not ready held the window up until the network timeout. Now only local drives (internal, USB, SD card) are checked, in the background. A DJ library on a network share is still read when its folder is added in Preferences > Library > Other DJ Apps.

### v1.1.30 Beta · 8 Nov 2026
- **Crash fix (Mac):** hovering a track header's volume fader closed GlideMix. Its value tip was tied to a part of the fader the DJ look had replaced; it now sits on the fader cap again and follows it while you drag (on Windows too).
- Pop-up tips whose control has just gone away are skipped instead of opened.
- Crash reports show where a crash really happened.

### v1.1.29 Beta · 8 Nov 2026
- **Waveforms like the Beatgrid editor.** The timeline and the library now draw every song with the Beatgrid editor's colours and shape (same band split, colours and peak/core look). Each song's picture is redone once, in the background.
- **Your DJ apps on every drive.** Engine DJ, Serato and VirtualDJ libraries kept on other drives (SD card, USB) are read too; a drive plugged in later shows up by itself.
- **Preferences > Library > Other DJ Apps:** show or hide each app, and add folders where an app keeps its library.
- **Stems share one transition:** one pill for a song and its stems; every change reaches all of them, one Undo.
- **Low, Mid, High and Color** lines from the track header glow like the pill's lines.
- Small fixes: an empty library says how to add music; the key wheel no longer moves the sidebar; Windows stems always run on the processor; About shows the VST Compatible logo and credits Ableton Link.

### v1.1.28 Beta · 8 Nov 2026
- **Ableton Link.** Turn on LINK in the toolbar and GlideMix shares your mix's tempo, beat and play/stop with other Link apps on the network. Resolume, TouchDesigner and other VJ software follow the mix, glides included.
- **Your other DJ apps, in GlideMix.** Engine DJ, Traktor, Serato, VirtualDJ and djay appear in the library with their songs and playlists (read only). Songs they already analysed keep their beat grid and key, so GlideMix doesn't work them out again.
- **Mixed In Key:** the key and energy in the comment ("8A - Energy 7") are read. Comments are kept, and Edit Tags has Key, Energy and Rating.
- **Low, Mid, High and Color buttons** in every track header show each line over the whole song.
- **Library:** the list goes past 2,000 songs; counts on smart playlists, Duplicates and Analyze; Back after Show in Library; save a search as a smart playlist; columns for any file tag (Mood, Label, Remixer…); arrow keys in the song list; a preview volume.
- **Playlists:** right-click > Export as M3U8 Playlist.
- **Automation:** right-click a point > Set value… (Set tempo… on the tempo line), and Shift-click several points to move them together.
- Small fixes: the key shows in the clip header; a library scan no longer makes GlideMix stall; the + menu for closed tabs no longer overlaps; the song count above the list is right for smart playlists and other lists.

### v1.1.27 Beta · 7 Nov 2026
- **Adding a song no longer resets your transitions.** Before, adding a song at the end of a mix reset every transition to the default and could move songs. Now only the new song moves and gets a transition. Everything you shaped by hand stays.
- **No more sudden quits when the project can't be backed up.** If GlideMix can't write its automatic backup (disk full, or the file is in use by a sync or antivirus tool), it now warns you instead of closing.
- **Easier to grab:** bigger points, the nearest one is picked, and points on the IN/OUT lines can be dragged.
- **Cleaner:** no more clusters of dots. Each fade shows only its corners.
- **Press and drag** on a line adds a point and moves it in one go.
- **All lines work like the volume line:** 100% sits at about three-quarters height, and above it boosts.
- **Transition lines** get dots in their own colour.
- **The vertical ruler** now shows the volume scale in dB, lined up with the volume line.
- **Click a song's waveform** to preview it from that spot. While your mix plays, it starts on the same beat of the bar, at the mix's tempo.
- **Analysis continues by itself** after GlideMix is closed or stops unexpectedly. A file that stops it twice is skipped.
- **Songs added during analysis** are now analysed in the same run.
- **Mouse wheel zooms the timeline:** an option in Preferences > Waveforms. Hold Cmd or Ctrl to scroll the tracks.
- **Phrase ribbon on or off:** a new switch in Preferences > Waveforms.
- **Space** plays the song in the Beat grid editor while you work in it.
- **Your own transitions** come first in the menus. "Show in menus" hides the ones you don't use.
- **Quick Links:** every folder can be removed. + adds it back.
- **A + beside the Music library and Project tabs** opens a closed tab again.
- A point near the end of a song now opens its own menu, not the track menu.
- A line that is flat to the end of a song stays flat when you move the point before it.
- Volume points sit above the phrase ribbon, where they can be clicked.
- The effects panel no longer shows a "Watch video" link.

### v1.1.26 Beta · 4 Nov 2026
- **Export is much faster.** A 16-minute mix now takes under 30 seconds on our Mac.
- **Plug-ins:** fixed a bug that could slow the app down or stop it working.
- **Stems:** fixed an install failure on some Macs.
- **MP3 exports** no longer clip at normal bitrates.
- **Starts cleaner:** you get to your music with fewer questions. The plug-in check waits for your first Add effect, and the licence window for your first export.
- A dot marks songs already in your project.
- The list shows its song count and total length, for searches and playlists too.
- Hover the search box to see its filters, like genre:house bpm:>125.
- Right-click a song on the timeline for Show in Library.
- The library now keeps its last four backups.
- Home shows how many songs each project holds.
- The File menu says Save project and Save project as.
- The transition pill shows the transition's name.
- One Undo fully reverses Mix Now, including the OUT marker and the transition's name.
- Closing the window on a Mac now really quits GlideMix.
- The demo's export is now a proper 44.1 kHz MP3.
- A plug-in that crashes during its check no longer brings up a crash message.
- Cleaner wording on the first-run screens and in messages ("1 file", not "1 file(s)").

### v1.1.25 Beta · 2 Nov 2026
- **Tempo line:** BPM markers at every transition, so you can see the tempo without scrolling back. Points and markers follow your theme color.
- **Reset** on the tempo line now returns every track to its real BPM, and the Project tab shows the tempo each song really plays at.
- **Import From File Tags** works: right-click songs > Metadata. Changed a tag in another app? Pull it into your library.
- **ReplayGain:** tags are read when songs are added, and Import From File Tags fills in songs already in your library.
- **Show in Library:** right-click a Project tab song to find the track, its album or its artist. Playlist songs get Show in Library too.
- **Search related Tracks:** no more stuck filters. The search shows on the key wheel or in the search box, and one click clears it.
- **Drag preview:** dragging a song onto the timeline now shows artist and title.

### v1.1.24 Beta · 2 Nov 2026
- We’ve polished the canvas and vaporized the bugs, making your GlideMix exports and artworks smoother than ever. Those glitches thought they were art, but we treated them like a bad sketch. Canvas cleared, bugs deleted. 🎨💥

### v1.1.23 Beta · 1 Nov 2026
- **Help > What's new**: read the What's new window again whenever you want.
- **Cancel stops the whole range**: pressing Cancel while a range of songs loads now stops the load and keeps the songs already in the mix.

### v1.1.22 Beta · 1 Nov 2026
- **Big mixes stay usable**: with 30 songs or more, lanes, track headers and sliders no longer drift apart when you change the track view, zoom or scroll, and you keep your place while lanes change height.
- **Reset view** button in front of the zoom sliders: lanes at their default height, the first songs readable.
- **Load a whole range from the library**: Shift-select, right-click, Load to > Project. The songs join the end of the mix in the same order, each one blended into the next.
- **The Project tab looks like the library**: cover art, waveform, key, genre, energy, duration and rating, with the transition pinned on the right.
- **What's new**: GlideMix tells you what changed the first time it starts after an update.
- **Single wave** is the default track view on a fresh install.

### v1.1.21 Beta · 1 Nov 2026
- **The Project tab**: your mix as a playlist next to Music library. Drag a row to reorder and the whole mix follows, IN on OUT, in one Undo. Click a row to zoom to that song. Pick each transition from its row; it's saved with the project.
- **Songs snap in every time**: a double-clicked song always joins the end of the mix with a transition, and a deleted song leaves no gap.
- **No more silence between songs**: the IN sits where the music really starts and the OUT stays on music that's still loud. The new song is at full volume on its IN and the old one leaves after its OUT.
- **Volume lines on from the start**, without looking for the automation button.
- **A huge library opens fast**: sorting 38,000 songs went from a two-minute freeze to a fraction of a second.
- **Plugins**: one that crashes GlideMix while loading, opening its window or playing is turned off on the next start, with a message naming it. VST3 knob changes while stopped are kept, and plugin names with accents show correctly.

### v1.1.20 Beta · 28 Oct 2026
- **Songs with special characters drop onto the timeline again**: with an effect on the master track, songs whose file names had accents, emoji or special spaces silently failed to land.
- **Much less CPU during playback**: only an open transition window follows the playhead now (about 100% → 36% on a test mix).
- Fixed a crash when closing a master effect's window. Known issue: AIR Music Technology plugins crash GlideMix; don't use them for now.

### v1.1.19 Beta · 28 Oct 2026
- **Transition window knobs you can play**: High, Mid, Low, Color and a real VOL fader change the sound while you turn them, record the move while the mix plays, and each move is one undo step. Fixed a crash on save after EQ moves.
- **BEATMATCH pills stay on their transition** after zooming; **the music keeps playing** when you drag the playhead elsewhere; **one copy per library drop**.
- **DJ-style knobs and faders** in the track headers, zoom and library sliders; **Single wave by default**; Preferences → Reset keeps your licence.

### v1.1.18 Beta · 27 Oct 2026
- **Songs land as one clip again**: adding a song never splits it by itself any more, and no piece ends up minutes away. Split a song whose beats really jump by hand: right-click → **Split at grid jumps**.
- **Phrase colours for Lexicon songs on any computer**, worked out in the background where rekordbox has none (for example Windows).
- **View → Track view**: every song as Waveform, Spectrogram, Multi-view, Half-wave or Single wave, also in Preferences → Waveforms.
- **The same Color and Track visualization menus** on a song and on its track name; the stems download just counts its steps.

### v1.1.17 Beta · 26 Oct 2026
- **Songs that jump off their beat grid stay on the beat**: a song whose beats move part-way (a demo stitched from loops, an edit, a mashup) is split just before the jump when you add it with Sync on, and the later part slides back onto the bar.
- Fixed: Undo and Redo after double-clicking a song into an empty project brought it back off the bar.

### v1.1.16 Beta · 26 Oct 2026
- **Loops the Logic way**: drag across the top half of the ruler to draw a loop; it plays at once. Right-click a selection → **Loop** (Shift+L) or **Split**.
- **Cmd+D / Ctrl+D repeats the selection** right after itself on the same track, in whole bars with Sync on; press again to keep going.
- Fixed "Connection to project file is null" when pressing Play after starting a new project.

### v1.1.15 Beta · 26 Oct 2026
- **The transition as a DJ mixer**: a 2-channel mixer laid out like a Pioneer DJM, with HI / MID / LOW and KILL, COLOR, channel faders and a crossfader with Smooth / Constant / Cut curves.
- **BEAT FX** with LEVEL/DEPTH and ON/OFF; **REC** writes your knob and fader moves into the transition while it plays.
- Choose the mixer or the classic transition window in Preferences → Transitions.

### v1.1.14 Beta · 25 Oct 2026
- **S-curves** on volume and FX automation, and crossfades drawn as one smooth line per song; no stray automation points left on screen.
- **Right-click the transition pill** to switch a transition off (grey) and on again; **transition effects** stay inside the transition, each with on/off, amount and remove (also fixed on Windows).
- Master effects with look-ahead stay in time with the playhead and exports; smooth track-height zoom; a double right-click in the library no longer adds a song.

### v1.1.13 Beta · 25 Oct 2026
- **Energy like level meters**: green when calm, yellow as it builds, red at the peak; the tempo line in the volume line's yellow.
- Library: **key badges** in the key wheel's colours, **energy LED blocks**, **zoom sliders** for text size and row height.
- **Analysis uses: Performance / Normal / Power saving**, like rekordbox; a steady progress line while analysing.

### v1.1.12 Beta · 25 Oct 2026
- **Much faster analysis:** on the Mac the beat grid runs on the graphics chip (Core ML) with the full beat model; 288 songs in 4 min 42 s on our test Mac (rekordbox 7: about 20 minutes). Windows uses all free cores per song.
- **Status line** at the bottom: what GlideMix is doing (scan, "Analysing 7 of 20 · time left", Stop), what the button under the mouse does, and a notice when a new version is out.
- Five outlined rating stars like rekordbox; Help → GlideMix Manual; folder choosers open in Music on Windows.

### v1.1.11 Beta · 25 Oct 2026
- Songs without an energy rating (e.g. from rekordbox) get one automatically once they are on the timeline.
- Lexicon songs show their energy rising and falling in the ENERGY view, not one flat block.

### v1.1.10 Beta · 25 Oct 2026
- The rekordbox XML file chooser opens in Documents (or the last XML's folder); on Windows it opened in a system folder.

### v1.1.9 Beta · 25 Oct 2026
- **rekordbox XML opens like Lexicon**: the song count beside Rekordbox XML, playlists and folders beneath it.
- A **progress bar ("Loading 42%")** while a big XML is read; a clear message when the file isn't a rekordbox XML.
- Copying rekordbox songs into the Music Collection is now **Copy Rekordbox XML into Music Collection…**.

### v1.1.8 Beta · 24 Oct 2026
- **Find Duplicates**: songs that are in the collection more than once, best copy first, and Select extra copies.
- **Smart Playlist generator**: one smart playlist per genre, key or energy level in one go.
- The sidebar marks the playlists that contain the selected song; lists remember their sort and scroll position.
- Folders added in Preferences are scanned at once; cue markers show right after analysis; better high-energy ratings.
- New website **[glidemix.com](https://glidemix.com)**, linked from the Help menu.

### v1.1.7 Beta · 22 Oct 2026
- **Energy 1–10**: a column after BPM, sortable and in Smart Playlists; Lexicon songs keep Lexicon's energy.
- **Energy of the mix** behind the tempo line (ENERGY button), blue to red.
- **Watch folders**: new songs in your music folders are added and analysed automatically.
- **Cue points** on the library waveforms, and phrase hot cues in the rekordbox XML export.

### v1.1.6 Beta · 21 Oct 2026
- **Smart Playlists**: rules that pick tracks from your collection, Lexicon or rekordbox (harmonic key and BPM ± % included).
- **Export to Folder**: a playlist's songs in order, with a track list and an .m3u8.
- **Export to rekordbox XML**: tags, stars, colors, beat grids and playlists, for rekordbox and Lexicon.

### v1.1.5 Beta · 19 Oct 2026
- **Tracklist** with every export: a timestamped .txt for Mixcloud and show notes, plus a .cue sheet.
- Demo: a "Glide Mix demo" voice every 2 minutes instead of silent gaps; demo exports are MP3 96 kbps, up to 20 minutes.

### v1.1.4 Beta · 18 Oct 2026
- **Learn** page on Home: getting started, what's new, shortcuts, Discord, support, licence.
- LATCH removed again: ARM records knob moves as before, simpler for DJs.
- Meters start in the **gradient** style (green, yellow, red), like a DJ mixer.

### v1.1.3 Beta · 18 Oct 2026
- **Loudness report** after every export: LUFS, true peak, peak, and what streaming sites do with it.
- **True-peak limiter** on every output: mixes stay under -1 dBTP, so MP3s made from them don't distort.
- **S-curve tempo glides** between songs at different tempos; right-click a tempo point to choose.
- **Fade shapes** for transitions: equal power, linear, S-curve, early, late.
- **LATCH** next to ARM: your last knob value keeps recording until you stop.

### v1.1.2 Beta · 18 Oct 2026
- **One licence, everything included**: GlideMix – €49 (one-time, 3 computers, all 1.x updates).

### v1.1.1 Beta · 18 Oct 2026
- **Better sound on 2-core PCs**: a high-quality sample-rate converter replaces a cheap one that dulled hi-hats and cymbals (playback and export).

### v1.1.0 Beta · 18 Oct 2026
- **GlideMix is in Beta.** Free demo download; a licence (GlideMix €29, Pro €49, one-time) removes the demo limits.
- **Help → Licence…**: buy, enter your key, or free this computer for another one.
- **Source code** of every release as one archive, next to the installers.

### v1.0.9 · 18 Oct 2026
- **Edit Tags**: right-click a song (or several) → Edit Tags…: title, artist, album, genre, year, comment and more.
- Tags are **saved into the music files**, so rekordbox and Lexicon pick them up after re-reading the tags.
- Edits on Lexicon and rekordbox songs show in GlideMix right away; their own databases stay untouched.
- About → credits: a **Works with** section for rekordbox and Lexicon.

### v1.0.8 · 18 Oct 2026
- **Ratings and colors work again** in the library: stars and colors show up the moment you set them.
- Rate and color **Lexicon and rekordbox songs** too (stored in GlideMix; their own databases stay untouched).
- **Select Color** offers rekordbox's 8 track colors, each with its color circle.

### v1.0.7 · 14 Oct 2026 (Mac & Windows)
- Fixed a crash when pressing **Perform** or **Stop** (mostly Windows).
- Windows gets everything from v1.0.6.

### v1.0.6 · 13 Oct 2026
- **Exports sound exactly like playback**, with the limiter, tempo line and automation: no more clipping.
- Optional **automation lanes** of their own under a track, saved with the project.
- Library drags never stick to the mouse; GlideMix's folder moved from Documents to Music.

### v1.0.5 · 12 Oct 2026
- **Single wave**: a stereo track drawn as one waveform in half the height.
- Fixed a crash while adding songs (Mac).

### v1.0.4 · 12 Oct 2026
- **Mac updates install themselves** (Sparkle); updater apps can see GlideMix.
- Stop button right beside PERFORM; stem lanes named by stem (Drums, Bass, Vocals, Other).

### v1.0.3 · 11 Oct 2026
- **Help → Keyboard shortcuts**: the full list, searchable, with an editor.
- No more empty band on notched MacBook screens; full screen fixed.

### v1.0.2 · 11 Oct 2026
- **Much faster analysis**: rekordbox and Lexicon grids are used first.
- Double-click a song to add it to the end of the mix.
- Windows: no blink after a drop, GlideMix icon everywhere.

### v1.0.1 · 11 Oct 2026
- **Built-in updates**: GlideMix checks for new versions itself. Windows updates install silently.
- A new phrase model trained on 35,000 tracks.

### v1.0.0 Early Preview · 5 Oct 2026
- First tester build under the name **GlideMix**, for macOS and Windows.

---

## Before the first public version

### 4–6 Oct 2026: analysis, automation and Windows
- New beat-grid detection and the **GlideMix Phrase Detector** (intro, chorus, drop, outro) built into the app.
- **Plugin automation the Ableton way**: any knob of any VST3/AU plugin, every line visible at once, **Arm** to record moves.
- Master safety limiter; tempo glides between songs.
- Windows: crackle-free playback, every audio format, non-ASCII file names, tuned for small PCs.
- Library like rekordbox: drag playlists and folders, Quick Links, Analyze/History/Recordings views.
- Quick Start manuals for testers (Mac and Windows).

### 26 Sep – 29 Sep 2026: GlideMix is born
- The app gets its name: **GlideMix**.
- **Stems**: split a song into drums, bass, vocals and other.
- **Transitions with effects**: filter sweeps, risers, downsweeps, echo and reverb outs, mixer beat effects.
- HD color waveforms on the timeline and in the library.
- Cover art for rekordbox and Lexicon tracks; key detection for every format.
- **Broadcast**: song titles sent to Shoutcast/Icecast as Artist – Title.
- Self-contained installers with FFmpeg and the key analyzer inside.
- A full **Preferences audit**: 28 pages reduced to the 12 that matter, in the order a DJ works.

### 20 Sep – 22 Sep 2026: performing and broadcasting
- **Perform** grows up: red audience playhead, Stop button, separate room and headphone meters and levels.
- rekordbox's color waveform, per clip at full resolution; Snap to Beat and Smart snap.
- **Live broadcasting** to Icecast and Shoutcast (v1 and v2), with stream meters and auto-reconnect.
- **Mix Now** with phrase-matched landings and bass-swap transitions; a transition builder.

### 15 Sep 2026: the new engine
- A new **playback engine** built for DJ mixing: keylocked time-stretch per clip, effects with automation, multi-core.
- **Beat grid editor** in the style of rekordbox's GRID/PHRASE EDIT, with its own deck and metronome.
- **IN/OUT anchors** with magnetic snap, transition presets, **Mix Now**.
- **Perform**: the mix on outputs 1–2, the headphone preview on 3–4.

### 13–14 Sep 2026: the first build
- The DJ library: analysis, preview, key wheel, beat grids, alignment.
- **Lexicon** and **rekordbox XML** in the sidebar, with playlists, beat grids, cue points and phrases.
- Tempo line under the ruler, SYNC, KEYLOCK, BEATMATCH crossfades, half/double tempo.
- 24 built-in DJ effects, tempo- and beat-synced, with presets.
- The cloud, sign-in and store parts of Audacity removed: GlideMix works fully offline.
