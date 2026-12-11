# Security notes (Dissolution Profile Comparison Tool)
- Single file index.html, no external scripts/fonts/CDNs/analytics; only plain <a> links to FDA/EMA/ICH (rel="noopener noreferrer", no-referrer policy).
- CSP meta: default-src 'none'; script-src 'sha256-<hash of the inline script>'; style-src 'unsafe-inline'; img-src data:; connect-src 'none'; form-action 'none'; base-uri 'none'; object-src/frame-src/font-src/media-src/worker-src 'none'. Rebuild with `bash src/build.sh` (recomputes the hash; never edit index.html by hand).
- All user text is HTML-escaped before innerHTML; no eval/new Function/document.write.
- Imported JSON and stored data pass through sanitize() (type/length/whitelist checks).
- Data only in localStorage; "Clear all my data" button deletes it.
- GitHub Pages: HTTPS enforced (Settings > Pages > Enforce HTTPS).
