UFS Fresh Stock Studio | Static hosting

1. Extract the ZIP and upload its contents to a static HTTPS host. Keep
   index.html, style.css, script.js, logo.webp, manifest.webmanifest,
   sw.js and the icons folder together.
2. Open the HTTPS address in Chrome or Edge and select Install from the browser
   menu or address bar. On iPhone, use Safari > Share > Add to Home Screen.
3. Open the site online once to cache the editor, icon and logo for offline use.

The app works at the domain root or in a subfolder such as /fresh-stock/.
Use a dedicated URL for each PWA. If you previously used this editor at a
different address, export your settings there and import the JSON backup here.
Use Browse images for an offline project. Photos loaded from external URLs
require an accessible source with CORS.

UFS Fresh Stock Studio V15
40 seconds, 1080x1920. Add image URLs or Browse images. Each clip has Browse and Crop controls. Crop top/bottom/left/right, position and zoom; Apply saves settings. Independent top/outro logo browsing, PNG transparency preserved. Reset restores the bundled UFS logo. Local images and logos are compressed data URLs saved in existing V11 localStorage; quota limits apply. Remote URLs still require CORS. Alternating cinematic 100–108% zoom across clips and transition overlaps; eased transitions up to 0.85s. Change cinematicZoomAmount in script.js to adjust strength. Existing storage key retained. All bottom content retains +70px offset. Font Awesome Free solid SVG icons CC BY 4.0, Fonticons Inc. https://fontawesome.com/license/free

V14: Set total duration from 5 to 180 seconds or reset to 40. Enable/disable any section; at least one must remain enabled. Enabled scenes divide the selected duration proportionally to their original weights. Short durations may reduce readability. Stop export cancels recording and discards partial output. Banner text is editable; blank hides it. Existing saved project key retained.

V15: Import settings and Export settings sit beside Reset project. JSON backups include vehicle fields, local photo data, remote URLs, clip order, duration weights, transitions, crop settings, custom logos, scene switches and total duration. Import validates the backup, asks before replacing the project, and reloads after saving. Browser localStorage quota applies; failed saves leave the current project unchanged. Remote image URLs must remain accessible with CORS. Backups include local photographs and should be shared only with intended recipients.
