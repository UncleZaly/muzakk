# Muzakk Player changelog

## 3.8
- New words while a song plays: Colourising, Mistifying, Abnormalising, Darkening, Decaying, Dousing, Hyping, Annulling, Cannibalising, Glistening, Indexing, Rampaging, Steven Wilsonifying, Demoralising (and Vibing).
- YouTube History now keeps the last 1000 songs (was 300).
- Suggested: the right side of the message area lists 20 songs YouTube Music suggests for what you're playing (song, artist, length). Scroll it; double-click a song to play it (the rest of the list follows, and ♪ marks the one playing); drag a song onto a playlist; right-click for Add to queue, Add to playlist, Copy YouTube link and more. Drag the divider to give it more or less room. The list changes when you start a song yourself anywhere in the player; Next/Previous, the next song playing by itself and songs from the list keep it.
- Song list: drag a column's edge in the header to resize it, drag a column's title to move it, right-click the header to show or hide columns, or use Settings › Song list columns to show, hide, size and order them. New columns: Year, Genre, Disc, Format, Bitrate and File name.
- Muzakk Editor: Smart Extend rebuilt. Instead of looping one part, it rebuilds the song from its own sections with beat-matched, blended transitions (no hard cuts; the bass swaps on the downbeat while the rest crossfades), avoids repeating the same part over and over, and keeps the intro and the ending. It takes longer than before. Extended songs are called "Title (Extended)". It never changes the speed or pitch of the song.
- Muzakk Editor: new Voice Remover (experimental): takes the voices out of the selected segments, or keeps only the voices. Works on stereo songs with the singer in the middle. Smart Extend and Voice Remover are now in the Experimental menu.
- Muzakk Editor: a loading bar in the middle of the editor while Smart Extend, Voice Remover or Export work.
- The Muzakk Editor has its own button in the top bar, after Start Visualizer.
- Drag the playing song (the line with the song name above the progress bar) onto a playlist to add it.
- Double-click a playlist's name to play it from its first song.
- All Artists folds and unfolds like Playlists.
- Click the version number next to Muzakk Player at the top to open this changelog.
- Visualizers: Spectrum Bars in pastels (mint, aqua, blue, lavender, pink) like the Halo Reach theme, instead of mainly green.
- Visualizers: the modifiers panel has an × button, closes when you click on the animation, and closes by itself after a few seconds unused.

## 3.7
- Visualizers: Oscilloscope is now first in the list.
- Mini player: shows just "song - artist", Previous / Play / Next as text buttons, and the song's progress (4:56/5:05) on the right; scroll it to skip forward or back. The hint now sits inside the command box, and the × button is gone (Full player does the same).
- Simplified keyboard navigation.
- Mini player: the ✻ animation is back, beside the song name; it no longer makes long names stutter as they scroll.
- Effects: treble removed. Songs saved with a treble setting now play with treble at 0; their other saved effects are kept.

## 3.6
- Status line: the volume bar is 4x longer and the effect bars twice as long. In a narrow window they shorten as needed so nothing is cut off.
- Mini player: the spinning ✻ before the song name is gone, so long names scroll smoothly.
- The window opens at the size you left it (and maximized if it was).

## 3.5
- Settings: "Check for updates" now answers right there ("Up to date", or "New version found" with an Update now button) instead of closing the settings.
- Settings: this changelog, under the Changelog button.
- Mini player: no window border (drag it by any empty spot to move it), a × button to close it, and long song names scroll from right to left.
- Mini player: the volume is now a number like the effects (vol spd rvb ...); scroll it to change it.
- Visualizers: the Edit button in the visualizer's bottom bar (or the E key) opens its modifiers: speed (how fast it moves), density (how much of it there is) and variance (extra shapes in contrasting colours). Drag or scroll a slider, double-click it to reset it. "save" keeps them for that visualizer. Press Edit again (or Esc) to close them.
- Visualizers: the ▲ next to the visualizer's name opens a list of all of them.
- New visualizer: Hacker Terminal, a fake hacking screen that types code by itself (faster when the music is loud). Variance turns it from green-on-black to the colours of a code website. Text that scrolls off the screen is deleted, so it can run for hours.

## 3.4
- Effects: echo removed; bass and treble added (-12 to +12 dB).
- Settings (gear button): choose which song controls are shown; check for updates from GitHub. Updating never touches your themes, playlists, presets or settings.
- Presets row: save, reset and render (bakes a song's effects into a new file).
- Visualizers: 10 of them (Spectrum Bars, Oscilloscope, Ambience Swirl, Warp Tunnel, Starfield, Radial Spectrum, Fire Waves, Particle Fountain, Stereo Lissajous, Glitch Art). Full screen with F, F11 or a double-click.
- Theme editor: changes show in its preview until you press Apply theme.
- Mini player remembers where you moved it.
- "Open file location" in the song right-click menu.

## 3.3
- Pitch slider (semitones, same tempo) and per-song settings: every song starts at the defaults; "save" keeps a preset for that song (marked ●).
- Mini player shows the effects as numbers you can scroll.
- Experimental commands: /bpm, BPM-matched crossfade, /flow and more (listed in /help).
- Editor: Smart Extend makes a song longer by looping its own bars.

## 3.1
- Font sizes per player area in the theme editor, with a live preview.
- Keyboard media keys work everywhere.

## 3.0
- Pictures behind the whole window, and everything opens inside the one Muzakk window.
- WAV support, format and bitrate in the footer, Export dialog in the editor.
- Mini player.
- Pauses when the audio output changes (for example, headphones unplugged).
