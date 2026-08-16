TRS HELPING — COMPLETE WEBSITE PACKAGE
=======================================

WHAT IS INCLUDED
- Responsive TRS HELPING homepage.
- Real server-backed Hindi/English text translation.
- Website URL text extraction + translation (where the target site allows server access).
- Hindi audio -> English text.
- Hindi video speech -> English SRT subtitles.
- English text -> MP3 voice.
- Mobile-friendly UI.

IMPORTANT
This package is the complete code, but an API key is intentionally NOT included.
You must create/configure your own API key on the server. Never put the secret key
inside public browser JavaScript.

QUICK START (computer/server)
1. Install Node.js 20+.
2. Open a terminal in this folder.
3. Run: npm install
4. Copy .env.example to .env
5. Put your API key in OPENAI_API_KEY.
6. Run: npm start
7. Open: http://localhost:3000

VIDEO NOTE
The video tool generates English SRT subtitles from the video's speech. It does
not automatically re-dub and perfectly lip-sync the original video. Automatic
dubbing/lip-sync is a separate production feature.

WEBSITE NOTE
Some websites block automated requests, require login, or render their text with
JavaScript. Those sites may not be translatable through the simple URL tool.

PRODUCTION
For a public website, deploy the Node server to a server/hosting provider that
supports Node.js and file uploads, keep OPENAI_API_KEY as a server environment
secret, add rate limits/authentication, and set upload/storage limits.
