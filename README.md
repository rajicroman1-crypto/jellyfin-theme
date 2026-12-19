# Jellyfin Theme

## Kratki opis

Ovo je scaffold repozitorij za razvoj temi za Jellyfin. Cilj je omogućiti lako kreiranje i distribuciju CSS tema koje se aktiviraju preko Custom CSS code u Jellyfinu.

## Kako funkcionira tema

Tema se ne instalira kao paket, već se u Custom CSS code upisuje `@import` redak koji zahtijeva datoteku teme (npr. `theme.css`) s CDN-a (jsdelivr) ili lokalno. U Jellyfinu se Custom CSS code unosi u dva mjesta:

- **Legacy web (Jellyfin 10.x)** — Postavke → Display → "Custom CSS code" (lokalni user setting, `#txtLocalCustomCss`);
- **Nova web (Jellyfin 12+)** — Dashboard → Branding → "Custom CSS code" (server-level branding konfiguracija).

Primjer `@import` redka:

```css
@import url('https://cdn.jsdelivr.net/gh/<user>/<repo>@latest/theme.css')
```

Varijante teme (flavors) treba definirati u koraku `themes/` (npr. `themes/my-variant.css`), a glavna tema u koraku `theme.css`.

## Struktura repozitorija

```
.
├── README.md
├── LICENSE
├── .gitignore
├── theme.css          # glavni CSS datotek teme
└── themes/            # varijante teme (flavors)
    ├── .gitkeep
    ├── ocean.css
    ├── aurora.css
    ├── ember.css
    └── abyss-solaris.css
```

- `theme.css` — glavni CSS datotek teme (početna datoteka teme).
- `themes/` — folder za varijante/flavors teme (svaki datotek u ovom folderu može biti uključen kao zasebna tema).

## Dostupne teme

- `themes/ocean.css` — tema sa dubkom plavnom pozadinom i cyan/akcentnim bojama.
- `themes/aurora.css` — tema sa svjetlosnom pozadinom, zelene i ljubičaste akcentima.
- `themes/ember.css` — tema sa dubkim toplanom pozadinom i crveno-orančastim akcentima.
- `themes/abyss-solaris.css` — kombinacija Abyss i Solaris, s bojama iz prvog `ember.css`.

Svaka se uključuje kao zasebna tema, npr.: `@import url('https://cdn.jsdelivr.net/gh/<user>/<repo>@latest/themes/ocean.css')`.

## Ključni CSS varijable koje tema override-uje

Teme mogu prekidaiti CSS custom properties iz `:root` blokova. Najčešće varijable koje tema override-ira:

- Legacy (10.x): `--main-color`, `--main-background`, `--main-background-transparent`, `--hover-background`, `--hover-background-transparent`, `--second-background`, `--main-text`, `--white-text`, `--dimmer-text`, `--red-color`, `--green-color`, `--blue-color`, `--cyan-color`, `--yellow-color`
- Nova web (Jellyfin 12+): `--jf-palette-*` (npr. `--jf-palette-background-default`, `--jf-palette-primary-main`, `--jf-palette-text-primary`) te `--jf-card-borderRadius`

## Upute za prilagođavanje

1. Kreiraj datoteke CSS u koraku ili u `themes/`.
2. Dođi pravila u Custom CSS code redak koji odgovara novom datoteci (npr. `@import url('https://cdn.jsdelivr.net/gh/<user>/<repo>@latest/theme.css')`).
3. Ako želiš promeniti izgled teme (boje, border-radius, spacing), dodaj `:root { ... }` ili `--jf-palette-*` promjene u datoteci teme.
