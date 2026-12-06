# Mario Murkl Community Game Awards 2026

Közösségi (nem hivatalos) Game Awards szavazás a Mario Murkl YouTube-csatorna nézőinek.

- Frontend: egyetlen statikus `index.html` (GitHub Pages)
- Backend: Supabase Postgres, `submit_ballot` / `get_results` / `has_voted` RPC-k (security definer, RLS a táblákon)
- Kategóriák és jelöltek: The Game Awards 2026 hivatalos jelöltlistája (`supabase/nominees.json`)
