# about gyoza — COQUETTE test site

## Deploy
Upload `index.html` directly to the ROOT of the `test` GitHub repository.
GitHub Pages: Settings → Pages → Deploy from a branch → `main` / `/ (root)`.

## Supabase editor
This build retains the Supabase project URL and publishable key already present in the supplied V60 site code, plus its existing email/password authentication and `profile` table editor.
The visible `EDIT ↗` button is restored. The editor only accepts the configured owner account UUID in the existing code.

The existing Supabase setup is expected to contain:
- `profile` table
- row with `id = 1` and a `content` JSON/JSONB column
- public read access for the site's profile data
- authenticated owner-only update permission for that row
- an Auth user whose UUID matches the existing `OWNER` value in `index.html`

Do not put a Supabase `service_role` key in browser code. The existing publishable key is intended for public client use; database permissions must be enforced with RLS policies.

## Fonts
The hero uses the actual Google Font `Monsieur La Doulaise`. Supporting fonts: Bodoni Moda, DM Sans, Noto Sans KR.
An internet connection is required to load Google Fonts and the Supabase JS client.
