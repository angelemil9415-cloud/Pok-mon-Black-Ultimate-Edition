# Pokémon Black Remastered v0.21 (fuente, sin compilar)

## Estructura
`launcher/` interfaz (Tauri + Svelte) · `engine/ host/ sdk/ demo/ install/` motor Eidos 0.2.9 · `tools/ cmake/` compilación · `docs/` · `platforms/` binarios ORIGINALES de Eidos (no contienen estos cambios).

## Nuevo
- Página «Gráficos y partidas»: escribe `<perfil>/settings.ini`, el archivo que lee el motor.
- Copia de seguridad, importación y exportación de partidas `.sav` de 512 KiB.
- Biblioteca: búsqueda, filtro, cuadrícula, carátulas sacadas de tu ROM, detalles y carpeta recordada.
- Corregido el permiso `updater:default`, que quedaba sin su plugin.

## Compilar en Windows
Requisitos: Git, CMake, Visual Studio 2022 (C++), Rust, Node.js y Python 3. SDL3: ver README.md.

1. Junto a esta carpeta: `git clone https://github.com/Project-Holon/aletheia`
2. `cd aletheia && git checkout 1b81d55f7b20b11f2c59896b0d7b11c9785e64e6`
3. Motor: seguir README.md (`-DALETHEIA_ROOT=../aletheia -DEIDOS_BOOT=ON -DEIDOS_OVERLAYS=ALL`).
4. Launcher: `cd launcher && npm install && npm run tauri build`
5. En el launcher, indicar la carpeta del motor compilado como «Local build» y elegir esa versión en el perfil.

## Pruebas
Ejecutada: `python3 tests/check_launcher_options.py` (las opciones coinciden con la tabla del motor).
Escritas pero NO ejecutadas: `cargo test` en `launcher/src-tauri`.
No se compiló nada (faltaban Rust, CMake, Aletheia y los paquetes npm) ni se probó una ROM.

## Pendiente
- Antialiasing y shaders: el motor no ofrece esas opciones.
- Switch: Tauri no funciona en Switch. El motor tiene ruta propia; falta compilarlo con sus herramientas y probarlo.

## Compilar el launcher sin instalar herramientas
Sube el contenido de esta carpeta a un repositorio PRIVADO de GitHub (incluida `.github/`; puedes omitir `platforms/`).
En «Actions» abre «Launcher Windows». Si termina bien, descarga `launcher-windows`; si falla, copia el registro del paso en rojo.
No compila el motor. No subas ROM.

## Gráficos pedidos (no implementados)
Orden propuesto: bloom, sombras/SSAO, profundidad de campo, SSR. Pokémon en la hierba: imágenes planas sacadas de la ROM.
El clima (lluvia, nieve, tormentas, niebla) ya lo trae el motor. Cambiar shaders requiere `tools/fetch_shadertools.py` y `tools/shaders.py`.

## Clima visual por zona (v0.12)
`sdk/remaster_weather_hook.c` cambia solo lo que se dibuja (soleado, lluvia, nieve, tormenta, neblina), en zonas exteriores, cada hora.
No escribe el clima guardado; encuentros y Dulce Aroma reciben el original. Probado con un juego simulado (`sh tests/run_weather_test.sh`), no con el juego real.
Se apaga con `EIDOS_REMASTER_WEATHER=0`. Solo GCC/Clang.
No hecho: nublado, charcos, nieve acumulada, huellas, salpicaduras, hierba húmeda o reactiva.
El ZIP de Aletheia subido es el commit 4b68101; `docs/aletheia-pin.md` fija 1b81d55: usa el fijado si falla.
## Mando
En el launcher, confirmar sobre una lista pasa a la opción siguiente.
## Pokémon en la hierba
No implementado. Vías: `bw_wild_slots_note` (especies de la zona) y `avatar_create` de la API de mods.

## Pokémon raros (v0.13)
Hierba y cuevas: las seis ranuras raras pasan del 20 % al 28 %. Agua y pesca sin cambios. Se apaga con `EIDOS_REMASTER_RARE=0`.
Probada la aritmética aparte; no dentro del juego.
## Pokémon visibles
No implementado. `bw_mod_avatar_create` (sdk/mod_avatar.c) solo admite códigos de figura del propio juego;
hace falta saber cuáles son Pokémon, o programar un dibujo nuevo con los gráficos de combate de la ROM.

## Especies extra por clima (v0.14)
1. `python tools/remaster_encounters.py tu_rom.nds` crea `encounters.json` (zona, especies originales, niveles).
2. Copia `docs/remaster_encounters.example.txt` a `<perfil>/saves/remaster_encounters.txt` y edítalo. Sin ese archivo no cambia nada.
Máximo 15 % de extras por zona; los niveles salen de las ranuras originales. Si cambia la hora sin salir de la zona, el clima de los encuentros puede no coincidir con el dibujado.
Probado aparte con datos inventados; no con una ROM real ni dentro del juego.
Pokémon visibles: podrá usar `remaster_encounter_pick` para elegir las especies.

## Kanto en Teselia (v0.15)
En el launcher: Gráficos y partidas → «Pokémon de Kanto salvajes» → Activar (por perfil).
`docs/remaster_encounters_kanto.txt`: 101 especies en 101 zonas, generado con `tools/remaster_kanto.py` desde la ROM (USA/Europe, IRBO).
45 ya salían salvajes. Excluidos: Articuno, Zapdos, Moltres, Mewtwo y Mew. Hierba/cuevas o surf; sin pesca.
Comprobado: las 101 se pueden sortear en una simulación. No compilado ni probado en el juego.
Datos, sprites, evoluciones y Pokédex: los de la propia ROM. Antes de la Pokédex Nacional no está comprobado cómo se muestran.

## Rojo Fuego
`PokemonRRPC` es un juego estudiantil en Python 2.7 y pygame (GPL v3), no el código de Rojo Fuego. No se copió nada de él.

## Kanto como segunda aventura (v0.16)
No jugable. Diseño y estado en `docs/kanto-design.md`.

## Importador de Kanto (v0.17)
Ver `docs/kanto-import.md`.

## v0.18
Informe, pruebas y cómo compilar: `docs/integration-report.md`.
Todo Kanto: `python tools\kanto_batch.py "ruta\a\RojoFuego.gba" kanto_data --png`

## v0.19
Prueba de colisiones de Kanto: `docs/kanto-import.md`.

## v0.21
`tools/kanto_audit.py` busca bloqueos; `docs/reporte-de-pruebas.md` para informar errores.
