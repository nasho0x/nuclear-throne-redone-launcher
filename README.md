# Nuclear Throne REDONE: launcher

Arma una copia de **Nuclear Throne** igual a la del equipo, para jugar todos con la misma versión:

- **RUNS ON THE NEW BIG UPDATE**: la U101 de Steam (compilación del 5-dic-2026), con el motor de mods NTT que ya trae.
- **AUTOLOADS NTTE**: NTTE v9940+ arreglada para la U101 y optimizada a 60 fps, que carga sola al llegar a la fogata.
- **NO MORE STUTTER EVERY 5 SECONDS!!!!**: sin el tirón del recolector de basura.

El launcher **no trae archivos del juego ni de NTTE**: copia y parcha los tuyos. Tu Nuclear Throne de Steam y tu NTTE no se modifican.

## Descargar
En [Releases](../../releases/latest), baja `NuclearThroneREDONE-launcher-vX.Y.Z-windows.zip`, descomprímelo donde quieras y abre `nuclear_launcher.exe`. No hace falta instalar nada.

Windows puede avisar que el programa no es conocido, porque no está firmado: "Más información" → "Ejecutar de todas formas".

## Qué necesitas
- Nuclear Throne de Steam, actualizado.
- NTTE v9940+ sin modificar (la carpeta que tiene `ntte.mod.gml`).

## Cómo se usa
1. Revisa las tres carpetas: tu Nuclear Throne de Steam (lo busca solo), tu NTTE y dónde armar la copia. Aprieta **ARMAR COPIA**.
2. Al terminar se abre la carpeta de la copia. Con Steam abierto, aprieta **JUGAR** (o abre `nuclearthrone.exe` de la copia). NTTE carga sola unos 25 s después de llegar a la fogata.
3. Antes de jugar en línea, compara la **HUELLA** con la de los demás: tiene que ser igual.

La copia guarda su progreso aparte (`%LOCALAPPDATA%\ntre_equipo01`); la primera vez se copia tu progreso de Steam. Pone las mismas opciones para todos: 60 FPS, aspecto Auto, ventana sin bordes y vsync.

## Actualizaciones
Al abrirse, el launcher revisa si hay una versión nueva y ofrece **ACTUALIZAR**. Después, si la versión nueva arma algo distinto, ofrece **ACTUALIZAR COPIA**: tu progreso no se toca. En el juego, en la fogata, un aviso amarillo dice si hay una versión nueva.

## Linux
La copia se abre con Proton: en Steam, "Añadir un juego que no es de Steam", elige el `nuclearthrone.exe` de la copia y fuerza Proton en Propiedades → Compatibilidad. El launcher para Linux todavía no tiene paquete: por ahora se usa desde el código, con Python 3.

## Créditos
Nuclear Throne es de Vlambeer. NTT y NTTE son de sus respectivos autores; el logo de NTTE que usa el launcher es arte de los autores de NTTE.
