# Sergio Meyer – digitaal visitekaartje

Statische site (geen build nodig). Live-adres: https://sergio.geegee-gaming.com

## Bestanden
- `index.html` – de hele pagina (NL/EN, pop-ups, QR-deelknop, contact opslaan)
- `img/` – foto's, logo's, achtergrondpatroon, deelafbeelding (`og.jpg`)
- `js/qrcode.js` – QR-codebibliotheek (qrcode-generator, MIT-licentie, Kazuhiko Arase)
- `favicon.svg`, `vercel.json`

## Online zetten op Vercel
1. Vercel → Add New → Project → importeer deze GitHub-repo.
2. Framework preset: **Other**. Build command en output directory leeg laten. Deploy.
3. Project → Settings → Domains → voeg `sergio.geegee-gaming.com` toe.
4. Zet bij de DNS-beheerder van geegee-gaming.com het **CNAME**-record dat Vercel toont
   (naam `sergio`, waarde zoals Vercel aangeeft). Vraagt Vercel om een TXT-record
   op `_vercel`, voeg dat ook toe.
5. Na een paar minuten staat de site live met https.

## Aanpassen
Teksten staan in `index.html`. Engelse vertalingen staan in het `D`- en `S`-object onderaan in het script.
Elke push naar `main` gaat automatisch live.
