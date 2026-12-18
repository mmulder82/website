# mark.mulder.tech

Persoonlijke website van Mark Mulder: projecten van GitHub, "Over mij" en een link naar LinkedIn.
Statische site zonder build-stap: `index.html`, `img/` en `CNAME`.

## Online zetten met GitHub Pages

1. Maak een openbare repository (bijv. `mark-mulder-tech`) en upload alle bestanden uit deze map, ook `CNAME` en de map `img`.
2. Ga naar **Settings → Pages**, kies bij Source "Deploy from a branch", branch `main`, map `/ (root)`.
3. Vul bij **Custom domain** `mark.mulder.tech` in (staat ook al in het bestand `CNAME`).
4. Maak bij de DNS-beheerder van `mulder.tech` dit record:

   | Type  | Naam | Waarde               |
   |-------|------|----------------------|
   | CNAME | mark | mmulder82.github.io. |

   Verwijder eventuele bestaande A-, AAAA- of CNAME-records voor `mark`.
5. Wacht tot de DNS-check in Settings → Pages groen is (minuten tot uren) en vink **Enforce HTTPS** aan.
6. Aanrader: verifieer het domein onder je GitHub-profiel, **Settings → Pages → Add a domain** (`mulder.tech`). GitHub geeft dan een TXT-record dat je ook bij de DNS-beheerder toevoegt. Zo kan niemand anders je domein claimen.
