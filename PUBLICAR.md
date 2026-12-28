# Cómo publicar una versión de la base

Para quien mantiene el repositorio. Quien solo quiere usar la base sigue el [README](README.md).

- El **repositorio** guarda los archivos chicos: `compose.yaml`, el script y las instrucciones. Casi no cambia.
- Un **Release** es una versión con nombre (`v1`, `v2`…) que lleva adjunto el archivo pesado, `imss.dump`.

Cuando cambie la base solo se publica un Release nuevo. No hace falta otro commit.

## 1. Sacar el respaldo de tu base

Con tu base encendida, desde PowerShell. El primero tarda unos 6 minutos y no muestra nada mientras trabaja:

```powershell
docker exec ordinario-imss-bd-1 pg_dump -U imss -d imss -Fc --no-owner --no-privileges -Z "zstd:level=12,long" -f /tmp/imss.dump
```

```powershell
docker cp ordinario-imss-bd-1:/tmp/imss.dump "$HOME\Desktop\imss-base-de-datos\respaldo\imss.dump"
```

```powershell
docker exec ordinario-imss-bd-1 rm /tmp/imss.dump
```

`ordinario-imss-bd-1` es el contenedor donde está tu base. Si algún día la usas desde esta carpeta, se llamará
`imss-base-de-datos-bd-1`; `docker ps` muestra el nombre.

El archivo pesa cerca de 900 MB. GitHub acepta hasta 2 GB por archivo.

## 2. Publicarlo en GitHub

1. En la página del repositorio, a la derecha, entra a **Releases** y luego a **Draft a new release**.
2. Abre **Choose a tag**, escribe la versión que sigue (`v2`) y elige **Create new tag**.
3. En **Release title** pon algo como `Base IMSS v2`.
4. En la descripción escribe qué cambió, en una o dos líneas.
5. Arrastra `imss.dump` al recuadro de archivos, abajo de la descripción. **Espera a que termine de subir.**
6. Clic en **Publish release**.
7. Revisa que en **Assets** aparezca `imss.dump`, y avisa a tu equipo que hay versión nueva.

El archivo siempre se debe llamar `imss.dump`: así lo busca el equipo en las instrucciones.

## 3. Corregir un Release

- **Cambiar el texto o el archivo:** en Releases, el lápiz (**Edit**), y al final **Update release**.
- **Borrarlo:** el bote de basura (**Delete**).

Si alguien ya descargó una versión, es mejor publicar otra (`v3`) que cambiarle el archivo: así todos saben cuál tienen.
