REIMEN — Screenplay Studio (PWA starter)

WHAT IS INCLUDED
- Mobile-first black interface
- Local projects saved in IndexedDB
- Screenplay elements: Scene Heading, Action, Character, Dialogue, Parenthetical, Transition, Shot
- Element selector changes the current line's screenplay placement
- Enter continues with a logical next element
- Scene list, character list, project notes
- Print-to-PDF flow with A4 page styling
- Service worker for offline caching
- PWA manifest

IMPORTANT LIMITATIONS IN THIS FIRST BUILD
- This is a functional starter, not a finished Celtx replacement.
- PDF export uses the browser print dialog. Choose Save as PDF and A4 paper.
- The editor currently displays a single continuous A4 preview sheet. Long scripts print across pages, but automatic screenplay page-flow, page-aware pagination, title page, revision pages, scene numbering, and production modules need later development.
- Browser/PWA installation generally requires serving the files from HTTPS or localhost. Opening index.html directly from a file manager will not enable service-worker installation/offline caching.

HOW TO TEST ON ANDROID
1. Extract this ZIP into a folder.
2. Open the folder in an editor such as Acode.
3. Use Acode's preview/local server if available.
4. For installable PWA, publish the folder to an HTTPS static host (for example GitHub Pages or Netlify) and open its URL in Chrome.
5. Chrome menu > Install app / Add to Home screen.

SCREENPLAY ELEMENT USE
Select an element in the ELEMENT menu. It applies to the current line and moves the caret to that line. Press Enter to create the next logical element:
Scene -> Action -> Character -> Dialogue -> Character
Character -> Dialogue
Dialogue -> Character
Parenthetical -> Dialogue
Transition -> Scene
Shot -> Action

DATA
Projects are stored locally in this browser on this phone. Clearing browser site data may erase them. Export backups should be added before relying on this for important scripts.
