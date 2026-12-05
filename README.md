# busycase-config

Public, signed configuration for Busycase games. Planned to be published (not yet) as the public GitHub repo
`karalicn/busycase-config`, served by GitHub Pages and Cloudflare Pages:

1. `https://list.30041973.xyz/api-list.json`
2. `https://busycase-config.pages.dev/api-list.json`
3. `https://karalicn.github.io/busycase-config/api-list.json`
4. `https://busycase.com/.well-known/api-list.json`

## Files

- `api-list.json` – list of Games API addresses (in order), `blocked` addresses, version `v`, `issued`/`expires`, `min_list_v`.
- `api-list.json.sig` – base64 RSA PKCS#1 v1.5 / SHA-256 signature over the **exact bytes** of `api-list.json`, made with the offline K-LIST key.
  `.gitattributes` keeps both files byte-exact (no CRLF conversion) – do not edit the JSON after signing.

Only public, signed files belong here. Never a private key.

## Changing the list

1. Edit `api-list.json`: **increase `v`**, set `issued` (now) and `expires` (+12 months); an address that is lost for good goes to `blocked` (never back to `apis`).
2. Sign with the offline key (mounted VeraCrypt volume):
   `python ../claude/games-api/tools/sign_api_list.py api-list.json <path>/k-list.key.pem`
3. Verify: `python ../claude/games-api/tools/verify_api_list.py api-list.json`
4. Commit and push (one push publishes all copies).

Format and game rules: `claude/games-api/docs/api-signing-spec.md`.
