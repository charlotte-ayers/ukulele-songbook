CHARLOTTE'S SONGBOOK - VERSION 2.3

INSTALL
1. Export a backup from the installed Songbook before updating.
2. Replace only index.html and sw.js in your existing GitHub Pages repo.
3. Commit both files. Keep your existing manifest.json and icon.png.
4. After GitHub Pages has deployed, close and reopen the home-screen app.
   Do not uninstall the app or clear Safari data.

IMPORT FROM LINK
1. Add song > paste a full HTTPS UkuTabs song URL > Import link.
2. If supported by the remote site, the editor loads the arrangement.
3. If the browser blocks it, Open in Safari and use the shortcut below,
   or copy the chord sheet and paste it in the existing editor.
4. Check the title, artist, current key and chord alignment. Transpose if
   desired, then Save song. The source URL is retained with the song.

OPTIONAL: ONE-TIME SAFARI SHARE SHORTCUT SETUP
1. On iPhone, open Shortcuts and create a shortcut named Share to Songbook.
2. In shortcut details, enable Show in Share Sheet. Accept Safari webpages
   only. Add Run JavaScript on Web Page, using Shortcut Input as the page.
3. Copy the script using the Copy shortcut script button in Songbook's
   Add song screen (or use Share_to_Songbook_shortcut.js.txt).
4. Replace the default script in the action with the copied script.
5. Add Copy to Clipboard, using the JavaScript Result as its input.
6. Enable Allow Running Scripts in Shortcuts advanced settings if needed.
7. Open a song in Safari, tap Share > Share to Songbook, allow the script
   if prompted, then return to the installed Songbook > Add song > Paste
   from clipboard. If clipboard access is denied, long-press the lyrics
   field and Paste. The app recognises the shortcut's structured data.
8. Verify the current key manually (the site may have been transposed).

LIMITATIONS
- Direct URL importing requires the source website to allow browser fetches
  via CORS; no proxy is used. Live UkuTabs fetch could not be verified in
  the build environment. The Safari shortcut's live selector behaviour and
  actual iPhone clipboard permissions have not been tested.
- Automated extraction can be imperfect. Check the preview before saving.
- Only UkuTabs URLs are currently supported; manual paste still works.
- The app keeps songs local and does not send the library to a server.
- Use chord sheets in accordance with the site's terms and copyright.

TESTS
JavaScript syntax checked. Mobile-size Chromium tests using synthetic HTML,
mock fetch/clipboard/storage passed for extraction, transposition, save,
source link, preservation of old song/setlist, failure handling and URL
validation. Real networking, iPhone Share Sheet and offline caching not
verified in this environment.
