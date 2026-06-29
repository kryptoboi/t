# Edytor grafów — wersja instalowalna (PWA)

Ta wersja aplikacji daje się **zainstalować jako aplikację** (na pulpicie, w menu Start,
na ekranie początkowym telefonu) i działa **offline**.

Sam edytor jest identyczny jak wcześniej — doszły tylko trzy elementy wymagane przez
przeglądarki, żeby uznały stronę za instalowalną: manifest, service worker i ikony.

## Ważne: dlaczego nie wystarczy dwuklik w plik

Przeglądarki pozwalają „zainstalować" stronę **tylko gdy jest serwowana przez `https://`
albo lokalnie z `http://localhost`**. Otwarcie `index.html` bezpośrednio z dysku
(`file://`) nadal działa jako edytor, ale przycisk instalacji się nie pojawi — to celowe
ograniczenie przeglądarek, nie da się go obejść.

## Instalacja na komputerze (najprościej)

1. W folderze z tymi plikami uruchom lokalny serwer:
   - mając Pythona: `python3 -m http.server 8000` (Windows: `python -m http.server 8000`)
   - albo mając Node: `npx serve`
2. Otwórz w Chrome lub Edge: `http://localhost:8000`
3. Kliknij **Instaluj** w pasku aplikacji (albo ikonę instalacji po prawej w pasku adresu).

Po instalacji aplikacja ma własną ikonę i otwiera się w osobnym oknie, bez paska przeglądarki.

## Instalacja na telefonie

Telefon wymaga adresu **`https://`**, więc wrzuć folder na darmowy hosting statyczny
(np. **Netlify Drop** — przeciągasz folder na stronę, **GitHub Pages** albo
**Cloudflare Pages**). Dostaniesz link `https://…`, który otwierasz na telefonie:

- **Android (Chrome):** menu ⋮ ▸ „Zainstaluj aplikację" (lub baner u dołu).
- **iPhone (Safari):** przycisk Udostępnij ▸ „Dodaj do ekranu początkowego".

## Co jest w paczce

- `index.html` — aplikacja (edytor grafów)
- `manifest.webmanifest` — nazwa, ikony, kolory, tryb `standalone`
- `sw.js` — service worker (cache powłoki → działa offline)
- `icon-192.png`, `icon-512.png` — ikony aplikacji
- `icon-maskable-512.png` — ikona „maskable" (Android dopasowuje kształt)
- `apple-touch-icon.png` — ikona na ekranie początkowym iOS

## Aktualizacja aplikacji

Po podmianie plików zmień numer wersji cache w `sw.js` (`graf-v1` → `graf-v2`).
Service worker pobierze nową powłokę i usunie starą przy następnym otwarciu.
