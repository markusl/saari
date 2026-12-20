# Saari – Vanhatalo (1888) 3D-malli ja rakennepiirustukset

Vuonna 1888 rakennetun hirsirunkoisen **Vanhatalon** (Simsalö, Sipoo) parametrinen 3D-mallinnus, STL/GLB/DXF-tiedostot, interaktiivinen WebGL-katselin sekä valokuvien ja kuntoselvityksen perusteella laaditut rakennepiirustukset (`RAK01–RAK05`).

> **Huom:** Hakasuluissa `[x]` esitetyt mitat ovat valokuvista kalibroituja luonnosmittoja – ei rakennuslupakäyttöön ilman tarkemittausta kohteessa.

---

## Interaktiiviset 3D-mallit

### 1. GitHubin suora 3D-esikatselu (`.stl`)
GitHub renderöi `.stl`-tiedostot suoraan selaimessa pyöriteltäviksi:
- **[3d/vanhatalo_3d_kokonainen.stl](3d/vanhatalo_3d_kokonainen.stl)** – Kokonainen 3D-malli (päärunko, lasikuisti ja kaksikerroksinen itätorni)
- **[3d/vanhatalo_3d_rakenneavaus.stl](3d/vanhatalo_3d_rakenneavaus.stl)** – Rakenneavausmalli (16 hirsikertaa, kattotuolit, sivuvuoliaiset, alapohja ja hormi)

### 2. Väritetyt 3D-mallit ja leikkuri selaimessa (`.glb` & WebGL)
- **Interaktiivinen WebGL-rakennekatselin (GitHub Pages):** `https://markusl.github.io/saari/` *(tai lataa [index.html](index.html) suoraan selaimeen – sisältää Z-vaakaleikkurin, kerrosräjäytyksen ja rakennekerrosten kytkennän)*
- **Avaa väritetty `.glb` suoraan 3dviewer.net-katselimessa:**
  - [Kokonainen 3D-malli (GLB)](https://3dviewer.net/#model=https://raw.githubusercontent.com/markusl/saari/main/3d/vanhatalo_3d_kokonainen.glb)
  - [Rakenneavausmalli (GLB)](https://3dviewer.net/#model=https://raw.githubusercontent.com/markusl/saari/main/3d/vanhatalo_3d_rakenneavaus.glb)
- **Muut CAD-muodot:** [3d/vanhatalo_3d.dxf](3d/vanhatalo_3d.dxf) (nimetyt rakennetasot), [3d/vanhatalo_3d.obj](3d/vanhatalo_3d.obj) + [3d/material.mtl](3d/material.mtl), sekä Y-up web-glTF [3d/vanhatalo_3d_kokonainen_yup.glb](3d/vanhatalo_3d_kokonainen_yup.glb).

---

## 3D-näkymät

| Kaakkoisnäkymä (itätorni & poikkipääty) | Lounaisnäkymä (lasikuisti & pääty) |
|---|---|
| ![Kaakkoisnäkymä](3d/renders/01_kaakko_itatoni.png) | ![Lounaisnäkymä](3d/renders/02_lounais_lasikuisti.png) |

| Rakenneavaus (16 hirsikertaa, lahovauriot & kattorunko) | Vaakaleikkaus `z = +2,20 m` (huonejako & uuni) |
|---|---|
| ![Rakenneavaus](3d/renders/03_rakenneavaus.png) | ![Vaakaleikkaus](3d/renders/04_pohjaleikkaus_3d.png) |

---

## Rakennepiirustukset (`RAK01–RAK05`)

- **Yhdistetty A3-piirustussarja (PDF):** [rakennepiirustukset/vanhatalo_rakennepiirustukset_RAK01_RAK05.pdf](rakennepiirustukset/vanhatalo_rakennepiirustukset_RAK01_RAK05.pdf)
- **Yhdistetty 2D-CAD-tiedosto (DXF):** [rakennepiirustukset/vanhatalo_rakennepiirustukset_RAK01_RAK05.dxf](rakennepiirustukset/vanhatalo_rakennepiirustukset_RAK01_RAK05.dxf)

### RAK01 – Rakennetyypit (`US1, AP1, YP1, VK1, VS1`) ja vauriomekanismit (1:20)
![RAK01](rakennepiirustukset/vanhatalo_RAK01_rakennetyypit_ja_vauriot.png)

### RAK02 – Ulkoseinäleikkaus `H1–H16` (1:20) ja ikkunanpielidetalji (1:10)
![RAK02](rakennepiirustukset/vanhatalo_RAK02_seinaleikkaus_ja_ikkunadetalji.png)

### RAK03 – Hirsirunko-, alapohja- ja kattorakennekaavio (1:100)
![RAK03](rakennepiirustukset/vanhatalo_RAK03_runko_ja_kattokaavio.png)

### RAK04 – Tarkennettu pohjapiirustus ja leikkaukset `A–A` & `B–B` (1:100)
![RAK04](rakennepiirustukset/vanhatalo_RAK04_pohja_ja_leikkaukset_tarkennettu.png)

### RAK05 – Tarkennetut julkisivut (Itä, Länsi, Etelä, Pohjoinen) (1:100)
![RAK05](rakennepiirustukset/vanhatalo_RAK05_julkisivut_tarkennettu.png)
