# Setup Supabase (Mini Boutique)

1. Cree un projet sur Supabase.
2. Ouvre SQL Editor et execute le script: `supabase/schema.sql`.
3. Copie `.env.example` en `.env` puis renseigne:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
4. Redemarre l'app:
   - `npm.cmd run dev`

Notes:
- Sans variables Supabase, l'app reste en mode localStorage.
- Avec variables Supabase, les donnees sont partagees entre appareils.
- Les images en piece jointe sont stockees en base sous forme Data URL.
  Pour production, prefere des URLs (ex: stockage cloud).
