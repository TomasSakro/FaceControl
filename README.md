# Face Control

Kompiuterio valdymas veidu, be rankų. Pelės žymeklį vedi galva, o spaudi mirktelėjimu. Veikia tiesiog naršyklėje.

**Išbandyk:** https://sakro.lt/facecontrol/

## Kaip veikia

- Atidarius puslapį kamera ir veido sekimas pasileidžia patys (naršyklė pirmą kartą paprašys leidimo naudoti kamerą).
- Žymeklį valdai galvos judesiu, spaudi mirktelėjimu.
- Burnos atvėrimas 1 sekundei atšaukia kalibravimą.
- **Recalibrate** paleidžia išsamų kalibravimą, o sekimą galima bet kada išjungti.
- Nustatymuose atskirai keičiasi žymeklio apvertimas (Flip X) ir kameros vaizdo veidrodis (Mirror camera).

## Privatumas

Vaizdas apdorojamas lankytojo įrenginyje. Nėra backend'o, API raktų ar mokamų paslaugų.

## Kaip pasileisti pas save

Visa programėlė yra vienas failas `index.html` (apie 18 MB), kuriame įdėtas ir veido atpažinimo modelis.

1. Įkelk `index.html` į bet kurį serverį.
2. Atidaryk per **HTTPS**. Be HTTPS naršyklė neleis naudoti kameros.

Geriausiai veikia naujoje „Chrome“ arba „Edge“ naršyklėje kompiuteryje, su įjungtu grafikos spartinimu (WebGL).

## Kaip padaryta

Sukurta kalbantis su ChatGPT, be rankomis rašyto kodo. Veido taškams sekti naudojamas „MediaPipe Face Landmarker“ (Google, Apache 2.0 licencija), įdėtas tiesiai į failą.

Autorius: Tomas Sakro, [sakro.lt](https://sakro.lt)
