CHARLOTTE'S SONGBOOK 2.4

INSTALL
1. Export a backup from the existing app before updating.
2. In your GitHub Pages repository replace only index.html and sw.js.
3. Commit both together, wait for Pages deployment, then close and reopen the app online.
4. Check the library and footer version. Do not uninstall, clear browser data or replace the icon/manifest.

The existing localStorage key (songbookV2) and JSON song/setlist format are retained. Per-song playback preferences are stored as optional additional fields.

ADD SONG
Share to Songbook from Safari, then Add song > Paste song from clipboard. Review the title, artist, preview and optional easier chord recommendation. Save to your library or a setlist. Key detection is an estimate. The original key is kept unless you accept the suggestion or manually change it. Advanced settings contains the raw text editor, key, strumming, URL import and corrected shortcut script. Your existing working Shortcut does not need replacing.

PLAY
Play gives a 3-second countdown. The Now / Up next / Then diagrams follow the visible lyric row and its estimated progress; they are not audio-synchronised. Adjust Speed; the app remembers it per song. Practice mode scrolls more slowly and offers restart section, repeat section and start over. Playing settings include all chords, hide diagrams, font size, theme and strumming-only (hide tabs). A screen wake lock is requested during playback when the browser supports it.

MELODY
Four-string GCEA tablature present in imported text is displayed separately; numbered riff references reuse a matching definition if available. The app cannot reconstruct missing riffs from an old chord-only arrangement. Reimport the original sheet for Banana Pancakes if its saved version lacks tabs, and check the preview. Transposition of tab notes is attempted only if a same-string fret shift preserves the range and formatting; otherwise the app refuses the change. It does not calculate alternative fingerings. Some sites may omit tabs in clipboard extracts.

TESTING
JavaScript syntax checked; simulated mobile Chromium tests passed for existing backup data, packet import, key suggestion, saving/setlist membership, countdown/scroll, mode controls, saved speed, chord cue changes, tab visibility and named riff references, and page width at narrow portrait and landscape sizes. Actual iPhone Safari, real clipboard permission, wake lock, deployment and offline service-worker caching have not been verified in this environment. The service worker retains the previous caching strategy with a new version identifier.
