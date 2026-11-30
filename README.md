# Portfolio di Davide Di Biasio

Il mio sito personale: chi sono, competenze, progetti e contatti.

**Online:** https://davidedibiasio.github.io/dibiasio-dev-portfolio/

**Stack:** Angular 22 · TypeScript · SCSS · Canvas · Vitest · GitHub Actions

## Il cielo sopra Fondi

In alto c'è il cielo vero sopra Fondi visto dalle Crocette, calcolato nel browser al momento della visita:

- posizione di Sole, Luna, pianeti e delle stelle più luminose, convertita in altezza e azimut per Fondi
- fase lunare, alba e tramonto
- colori del cielo in base all'altezza del Sole, dalla notte all'ora blu fino al pieno giorno
- meteo in tempo reale dalle API di [Open-Meteo](https://open-meteo.com/): nuvole, pioggia, neve, temporali e nebbia
- panorama della piana di Fondi disegnato pixel per pixel su canvas, con ogni elemento al suo azimut reale

I calcoli usano gli elementi orbitali approssimati del JPL e il tempo siderale locale, con un errore di circa 1°. Sono verificati da test su eventi reali, per esempio la luna nuova dell'eclissi solare dell'8 aprile 2024.

Per provare il meteo senza aspettare che cambi: `?meteo=sereno`, `nuvole`, `pioggia`, `temporale`, `nebbia` o `neve` in fondo all'indirizzo.

## Avvio in locale

Serve Node.js 22.22 o più recente.

```bash
npm install
npm start
```

Poi apri http://localhost:4200/.

## Build e test

```bash
npm run build                # build di produzione in dist/
npm test -- --watch=false    # test unitari con Vitest
```

A ogni push GitHub Actions esegue i test e la build.

## Struttura

```
src/app/
├── app.ts / app.html    pagina e interazioni (signal di Angular)
├── sky.ts               calcoli astronomici: Sole, Luna, pianeti, stelle, alba e tramonto
├── stars.ts             catalogo delle stelle più luminose (J2000)
├── atmosphere.ts        colori del cielo e nuvole
├── panorama.ts          panorama di Fondi in pixel art
├── weather.ts           meteo da Open-Meteo
└── *.spec.ts            test
```
