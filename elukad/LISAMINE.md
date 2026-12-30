# Uue aasta lisamine

Kõik andmed on failis `andmed.json`. Lehe koodi (`index.html`) muuta ei ole vaja.

1. **`aastad`**: lisa uue aasta rida. Pane eelmise rea lõppu koma.

   ```json
   {"aasta": 2027, "teiste_aedade_keskmine": 34, "pesitsevaid_paare": 5, "vaatlusala": "5000 m²"}
   ```

2. **`linnud`** ja **`loomad`**: lisa igale kohatud liigile esimese kande kuupäev kujul PP.KK.

   ```json
   {"nimi": "Kiivitaja", "kohatud": {"2024": "19.05", "2025": "16.04", "2026": "14.03", "2027": "20.03"}}
   ```

   Kui liik on päevikus kaks korda, kirjuta varasem kuupäev. Uue liigi jaoks lisa uus rida. Järjekord ei loe, linnud sorteeritakse lehel tähestiku järgi.

3. **`pesad`**: lisa pesa asukoht või lihtsalt "Pesitses".

4. **`tekstid`**: vaata üle peatükkide laused, sest neis on aastaarvud sees.

Liikide arvud, filtrid, kaardid ja kevadgraafik uuenevad ise. Kevadgraafikus on kuni viis viimast aastat.

## Uue liigi pilt

Pilt on failis `index.html` element `<symbol id="p-...">`. Selle nimi tuleb liigi nimest: väikesed tähed ning õ ja ö asemel o, ä asemel a, ü asemel u (näiteks Rukkirääk on `p-rukkiraak`). Kuni pilti ei ole, on kaardil kiri "Pilt tuleb".

## Kontrollimine

Leht loeb andmed eraldi failist, seega topeltklõpsuga avatud `index.html` andmeid ei näita. Käivita repo kaustas `python3 -m http.server` ja ava http://localhost:8000/elukad/.

Kui lehel on kiri "Andmeid ei saanud laadida", on failis `andmed.json` tõenäoliselt mõni koma või jutumärk puudu.
