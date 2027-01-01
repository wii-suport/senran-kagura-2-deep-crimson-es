<p align="center">
  <img src="logo.png" alt="Senran Kagura 2: Deep Crimson - Traducción al Español (Beta)" width="460">
</p>

<h1 align="center">Senran Kagura 2: Deep Crimson — Traducción al Español (Beta)</h1>

<p align="center">
  <b>Parche de traducción al español en fase Beta (LayeredFS) para Nintendo 3DS y emuladores</b><br>
  Versión: <code>v0.9.2-beta</code> · Región: <b>Europa (<code>0004000000165800</code>)</b> · <b>23 archivos / 11,631 líneas + gráficos del menú en español</b>
</p>

> [!NOTE]
> **Versión Beta:** Esta traducción está en fase de pruebas. Aunque cubre casi la totalidad de los textos del juego, puede contener errores menores de redacción, género o saltos de línea. Cualquier corrección o reporte en la pestaña de *Issues* es bienvenido.

---

## ¿Qué incluye esta Beta?

El parche cubre los **19 archivos principales de texto** (**11,631 líneas traducidas**) + los **6 íconos gráficos del menú principal**:

- **Gráficos de pantalla de título, carga y menú principal** *(Nuevo Juego, Continuar, Cargando, Misión, En línea, Vestidor, Ajustes, Galería, Récords)*: `/layout/titlelyt.arc`, `/layout/cmnlyt.arc`, `/layout/menu_cmnlyt.arc`, `/layout/menu_ex.arc`
- **Historia principal:** `/script/adv/adv_text.cat`
- **Menús, misiones, armas, técnicas, tienda y descripciones:** `/text/text.cat`
- **Tutoriales** *(64 títulos + 83 explicaciones)*: `/layout/tutorial.cat`
- **Diálogos de las 12 chicas en la Sala Ninja:** `/script/room/roomtext.cat`
- **Diálogos de combate:** `/script/adv/acttalktext.bin` y `/script/adv/acttalk.cat`
- **Subtítulos de voces, jefes y escenas 3D en tiempo real:** `/text/jimaku.cat`, `/text/JimakuLinkData2.cat` y los **11** archivos `/script/adv/demo_*.cat` *(incluido `demo_op.cat`)*

### ¿Qué NO está traducido?
- Los **3 videos cortos pre-renderizados** (`.moflex`), donde el texto forma parte de la imagen del video.

---

## Descarga

Descarga el archivo **`Senran-Kagura-2-Deep-Crimson-ES-Beta.zip`** desde la sección de **[Releases](../../releases)** de este repositorio.

---

## Instalación

### Opción 1: Nintendo 3DS / 2DS real (con Luma3DS)
1. Descomprime `Senran-Kagura-2-Deep-Crimson-ES-Beta.zip`.
2. Copia la carpeta **`0004000000165800`** dentro de la tarjeta SD de tu 3DS en:
   ```text
   sd:/luma/titles/0004000000165800/
   ```
   *(Debe quedarte `sd:/luma/titles/0004000000165800/romfs/...`)*.
3. Apaga la consola y enciéndela manteniendo presionado **`SELECT`** para abrir el menú de **Luma3DS**.
4. Activa la opción **`Enable game patching`** (`[x]`) y presiona **`START`** para guardar y reiniciar.
5. Inicia *Senran Kagura 2: Deep Crimson (Europa)* y ¡listo!

### Opción 2: Emuladores (Azahar / Citra / Lime3DS)
1. Descomprime `Senran-Kagura-2-Deep-Crimson-ES-Beta.zip`.
2. En el emulador, haz clic derecho sobre *Senran Kagura 2: Deep Crimson* y elige **Abrir carpeta de mods** (*Open Mods Location*).
3. Copia la carpeta **`romfs`** (que está dentro de `0004000000165800/`) dentro de esa carpeta de mods.
4. Inicia el juego y ¡a probar la Beta en español!

---

## Compatibilidad
- Probado sobre la versión **Europa (`0004000000165800`)**.
- Si usas la versión **USA (`0004000000165900`)**, puedes intentar renombrando la carpeta `0004000000165800` a `0004000000165900` *(sin garantía; fue armado sobre la versión Europea)*.

---

## Aviso legal / Disclaimer
Este proyecto es una **traducción no oficial hecha por fans**, totalmente gratuita y sin fines de lucro.  
**No incluye ninguna ROM, archivo `.3ds`, `.cia` ni contenido protegido completo del juego.** Necesitas tu propia copia legal de *Senran Kagura 2: Deep Crimson* para utilizar este parche.  
*Senran Kagura* es propiedad de Marvelous Inc. / XSEED Games.
