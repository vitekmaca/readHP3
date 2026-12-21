# Vězeň z Azkabanu 🦌

Interaktivní průvodce třetím rokem v Bradavicích, pro předčítání dětem. Třetí díl stejné appky jako [readHP](https://github.com/vitekmaca/readHP) a [readHP2](https://github.com/vitekmaca/readHP2) — stejná struktura, stejné chování, nový obsah. Fanouškovský projekt, žádná oficiální appka.

Web: https://vitekmaca.github.io/readHP3/

## Aktuální stav

- **Kapitoly:** 22, každá se shrnutím, „na co se zaměřit“, otázkami, slovíčky, kvízem, metrem strašidelnosti, dětským převyprávěním a „co bylo minule“.
- **Postavy:** 40, **všechny mají portrét** ✅ (převzaté z dílu 2 + nové fotky z knihy; Harry, Hermiona a Fred s Georgem mají nový obrázek z třetího dílu).
- **Ilustrace kapitol:** 2 z 22 (kap. 20 mozkomor u jezera, kap. 21 let na Klofanovi).
- **Audio:** kapitoly 1–2 (`assets/audio/1.m4a`–`2.m4a`) mají nahrávku.

Appka funguje i bez obrázků a audia — postavy mají místo portrétu ikonku, kapitoly bez nahrávky mají vlastní hlášku a ilustrace prostě chybí.

## Struktura projektu

- `index.html` — **sestavená appka** (jeden soubor).
- `vezen-z-azkabanu.template.html` — **zdrojová šablona** (HTML/CSS/JS + veškerý text). Tady se edituje obsah.
- `assets/portraits/<id>.jpg` — portréty postav (vkládají se do `index.html` při buildu).
- `assets/scenes/<n>.jpg` — ilustrace kapitol `1`–`22` (vkládají se při buildu).
- `assets/audio/<n>.m4a` — namluvené kapitoly (odkazované, ne vkládané).
- `build.mjs` — build skript (Node).

## Build

```bash
node build.mjs
```

## Co ještě chybí (obrázky)

### Ilustrace kapitol (chybí 20)

`assets/scenes/1.jpg` … `22.jpg`, na šířku. Popisky klíčových momentů jsou v šabloně (proměnná `ILLUS`).

## Jména k ověření

Názvy kapitol a jména drží Medkův překlad podle mé paměti — prosím porovnej s vaším výtiskem, hlavně:
- názvy kapitol 1, 9 a 22 (**Soví pošta**, **Hrozivá porážka**, **Opět soví pošta**),
- **Petr Pettigrew**, **lotroskop**, **Smrtonoš**, **Chroptící chýše**.

## ⚠️ Autorská práva

Portréty převzaté z dílu 2 pocházejí z ilustrovaného vydání (Jim Kay, Bloomsbury) — stejně jako u předchozích dílů jsou určené jen pro osobní, rodinné použití.
