# Rubrik

Ett svenskt, källbaserat nyhetsflöde inspirerat av enkelheten i Brutalist Report. Rubrik hämtar rubrik, tid och kort ingress från respektive RSS-flöde och länkar vidare till originalartikeln. Källor: Dagens industri, Feber, Ny Teknik, Omni, SVT Nyheter, SweClockers, Sydsvenskan och Tjock.

## Lokalt

Starta en statisk server från projektmappen:

```sh
python3 -m http.server 8000 --directory docs
```

Öppna `http://localhost:8000`. RSS hämtas i webbläsaren när sidan öppnas eller när du trycker på uppdatera. Webbläsaren sparar de 100 senaste nyheterna per källa lokalt.

## Publicering och uppdateringar

GitHub Actions används inte. GitHub Pages publicerar direkt från `main/docs`; RSS hämtas i besökarens webbläsare när sidan öppnas eller uppdateras manuellt. De 100 senaste nyheterna per källa sparas per webbläsare och delas inte mellan användare eller enheter. Sidan finns på `https://neizinp.github.io/josbrut/`.

## Lägg till en källa

Lägg till källan i `sources.json` med ett unikt id, namn, webbplats och RSS-adress, sorterad alfabetiskt efter namn. Kör sedan:

```sh
python3 scripts/fetch_feeds.py
```

Skriptet hämtar alla flöden och skriver `docs/feeds.json`, som är appens enda källa till källistan. Committa båda filerna.