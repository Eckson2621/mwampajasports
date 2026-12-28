# MwampajaSports

Mfumo wa kusimamia klabu, timu, wachezaji, mashindano, mechi, msimamo wa ligi, shughuli na mapato/matumizi.

## Teknolojia
- React 18 + Vite
- Supabase Auth + PostgreSQL (RLS)
- GitHub Actions kwa ukaguzi wa build
- Cloudflare Pages kwa hosting (deployment itaunganishwa baada ya secrets na build kuthibitishwa)

## Kuendesha
1. `npm install`
2. Nakili `.env.example` kwenda `.env.local`
3. Jaza `VITE_SUPABASE_URL` na `VITE_SUPABASE_ANON_KEY` (publishable/anon key pekee; usiweke service_role).
4. `npm run dev`

## Usalama
- Ruhusa za data zinategemea RLS na uanachama wa klabu katika Supabase.
- Hakuna service-role key kwenye browser.
- Akaunti mpya lazima ithibitishe email kulingana na mipangilio ya Supabase Auth.
- Mfumo huu bado unahitaji majaribio ya end-to-end kwa akaunti za roles tofauti kabla ya matumizi ya uzalishaji.

## Modules
Klabu, timu, wachezaji, mashindano, mechi, msimamo, wanachama, fedha na shughuli.
