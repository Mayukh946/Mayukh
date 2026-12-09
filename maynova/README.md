# Maynova Store

Static, browser-first app stored in this isolated folder so the existing root website remains unchanged.

## Deploy
Set the Netlify base directory and publish directory to `maynova` (no build command required). The app is a static HTML application.

## Current implementation status
- Local file inspection and compatible-tool discovery: working.
- Image resize and JPEG compression: working for browser-decodable images.
- Text minification and GZIP: working with a 5 MB text input limit; GZIP requires CompressionStream.
- Video/audio/image preview and basic clip listing: working; this is not a rendered video editor.
- Chess: starting-position board preview only; legal rules are not implemented.
- Ludo: dice/turn demo only; full token movement and rules are not implemented.
- ZIP and PDF workflows: not implemented.
- Catalogue: 12 distinct entries; 7 working and 5 not implemented.

No files are uploaded. Browser storage, codecs and memory limits apply.