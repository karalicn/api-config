# api-config

Public, signed configuration for our games, one folder per brand (Busycase, X-doo, later others).
Planned to be published (not yet) as the public GitHub repo `karalicn/api-config`, served by GitHub Pages and Cloudflare Pages.

| Brand | List | Game reads it from (in order) |
|---|---|---|
| `busycase` | `busycase/api-list.json` | `https://list.30041973.xyz/busycase/api-list.json`, `https://api-config.pages.dev/busycase/api-list.json`, `https://karalicn.github.io/api-config/busycase/api-list.json`, `https://busycase.com/.well-known/api-list.json` |
| `x-doo` | `x-doo/api-list.json` | placeholder (`apis: []`), same hosts with `/x-doo/` |

## Files (per brand folder)

- `api-list.json` – `brand` (must match the game), `v` (only grows), `issued`/`expires`, `apis` (in order), `blocked`, `min_list_v`.
- `api-list.json.sig` – base64 RSA PKCS#1 v1.5 / SHA-256 signature over the **exact bytes** of `api-list.json`, made with the offline K-LIST key (same key for all brands).
  `.gitattributes` keeps both files byte-exact (no CRLF conversion) – do not edit the JSON after signing.

Only public, signed files belong here. Never a private key.

## Changing a list

1. Edit `<brand>/api-list.json`: **increase `v`**, set `issued` (now) and `expires` (+12 months); an address that is lost for good goes to `blocked` (never back to `apis`).
2. Sign with the offline key (mounted VeraCrypt volume):
   `python ../claude/games-api/tools/sign_api_list.py busycase/api-list.json <path>/k-list.key.pem`
3. Verify: `python ../claude/games-api/tools/verify_api_list.py busycase/api-list.json --brand busycase`
4. Commit and push (one push publishes all copies). For `busycase.com/.well-known/api-list.json` copy both files to the site.

Format and game rules: `claude/games-api/docs/api-signing-spec.md`.
