# InstaDrop by Taher

A small PHP website frontend connected to the supplied Instagram downloader backend.

## Files
- `index.php` — responsive website UI.
- `download.php` — your supplied PHP downloader endpoint, unchanged.

## Deploy
1. Upload both files into the same folder on a PHP-enabled hosting provider.
2. Make sure PHP cURL is enabled (`curl` extension). The backend also uses PHP streams.
3. Open the folder's `index.php` URL.
4. Paste a public Instagram Reel/video URL and press Download.

## Important
- This is not a static Netlify site: `download.php` needs a PHP server.
- The backend currently depends on SnapSave's private/upstream endpoints. Those can change, rate-limit, or block requests, so downloads are not guaranteed.
- Only download content you own or have permission to save. Respect creators' rights and Instagram's terms.
- Private posts and login-protected content are not supported.
- Do not expose private API credentials in frontend code. The supplied file currently has an empty `API_KEY`.
