# TiM Kultura — sajt (Petrolej verzija)

Jedan samostalan fajl: `index.html` (~2.4 MB). Sve slike, stilovi i skriptovi
su ugrađeni direktno u fajl — samo prevučeš ovaj jedan fajl u repozitorijum,
nema odvojenih foldera koji mogu da nedostaju ili da se pogrešno otpreme.

## Objavljivanje na GitHub Pages

1. Napravi novi repozitorijum na GitHub-u (npr. `tim-kultura`).
2. Ubaci `index.html`, `README.md` i `.nojekyll` u koren repozitorijuma (Add file → Upload files).
3. `Settings` → `Pages` → *Source:* `Deploy from a branch`, *Branch:* `main` / `/ (root)` → **Save**.
4. Sajt će za minut biti na `https://<korisnik>.github.io/<repo>/`.

## Sadržaj

Pet stranica (Početna, O nama, Usluge, Graviranje, Kontakt), hamburger meni
ispod 640px, responsive do 375px, klik na sliku je uvećava. Kontakt forma je
demonstrativna — za pravo slanje treba Formspree ili sličan servis.

`index.html` je kompajlovan iz izvora u dizajn projektu — izmene se rade tamo,
pa se sajt iznova izveze.
