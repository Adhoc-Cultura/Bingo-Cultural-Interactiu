# Bingo cultural · Versió interactiva

Obre un cartró de bingo cultural a l'atzar i marca'l des del mòbil mentre dura la reunió, la visita o la jornada.
Un projecte d'**Adhoc Cultura** amb la imatge d'**Adhoc Menester**.

**Juga-hi:** https://adhoc-cultura.github.io/Bingo-Cultural-Interactiu/
**Generador de cartrons en PDF per imprimir:** https://adhoc-cultura.github.io/Bingo-Cultural/

## Com es juga

1. Tria la temàtica i la mida del cartró (3 × 3, 4 × 4 o 5 × 5).
2. Cada persona obre l'enllaç al seu mòbil i rep un cartró diferent.
3. Toca una casella cada vegada que passi el que hi posa.
4. L'eina avisa quan fas línia (fila, columna o diagonal) i quan fas bingo.
5. Al final, marca el bonus track per veure com ha anat la reunió.

El cartró i les marques es guarden al mateix navegador. Si tanques la pestanya i hi tornes, el cartró continua on era.

Per enviar un enllaç que obri directament una temàtica, afegeix `?tema=` amb la clau de la temàtica:
`?tema=reunions`, `?tema=museu`, `?tema=jornada`, `?tema=taller`, `?tema=inauguracio` o `?tema=convocatories`.
També pots fixar la mida amb `mida`: per exemple `?tema=museu&mida=5`.

Cada cartró té caselles lliures amb el logo del bingo (2, 3 o 4 segons la mida), que compten com a marcades.

## Estructura

```
index.html        L'eina (HTML, CSS i JavaScript en un sol fitxer)
temes.js          Temàtiques i paleta del Menester (el mateix fitxer que al generador)
fonts/            Montserrat i Anton (subconjunt llatí) i les seves llicències OFL
img/              Logos d'Adhoc Cultura i d'Adhoc Menester
```

Per afegir temàtiques, edita `temes.js` tal com s'explica al repositori del generador.

## Publicar-la amb GitHub Pages

1. Puja el contingut d'aquesta carpeta a l'arrel del repositori.
2. A **Settings › Pages**, tria *Deploy from a branch*, branca `main` i carpeta `/ (root)`.

El botó «Imprimeix cartrons en PDF» obre el generador amb la mateixa temàtica i mida. Si el repositori del generador té un altre nom, canvia la constant `URL_GENERADOR` a `index.html`.

## Crèdits i llicències

- Disseny i continguts: Adhoc Cultura. Els logos d'Adhoc Cultura i d'Adhoc Menester són d'Adhoc Cultura.
- [Montserrat](https://github.com/JulietaUla/Montserrat) i [Anton](https://github.com/googlefonts/AntonFont), SIL Open Font License 1.1.
