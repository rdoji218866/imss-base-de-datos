# Base de datos IMSS

Base **`imss`** del proyecto escolar (PostgreSQL 18, datos ficticios): 40 tablas y 71.5 millones de filas, con
7,330,544 citas y 4,451,707 recetas.

El repositorio trae lo necesario para arrancarla con Docker. Los datos van aparte, en un archivo que se descarga de
**Releases**.

## Antes de empezar

- **Git:** <https://git-scm.com/downloads>
- **Docker Desktop:** <https://www.docker.com/products/docker-desktop/>. Ábrelo y espera a que diga **Engine running**.
- **15 GB libres** en el disco (en Windows, en `C:`): la base ocupa unos 11 GB dentro de Docker.

**¿Ya tenías la base anterior (`Ordinario-IMSS`)?** Usa el mismo puerto, así que primero quítala. Dentro de la carpeta
`Ordinario-IMSS` corre `docker compose down -v`. Esto borra esa base y lo que le hayas cambiado.

## Instalación

**1. Descarga el repositorio** y entra a la carpeta (en Windows, desde PowerShell):

```
git clone https://github.com/rdoji218866/imss-base-de-datos.git
```

```
cd imss-base-de-datos
```

**2. Descarga los datos.** En la página del repositorio en GitHub, a la derecha, entra a **Releases**. En la versión más
nueva, abajo, en **Assets**, haz clic en **`imss.dump`**. Los archivos «Source code» no se necesitan.

**3. Pon `imss.dump` en la carpeta `respaldo/`** del repositorio. Debe quedar solo ese `.dump`.

**4. Arranca la base:**

```
docker compose up -d
```

**5. Mira el avance.** La primera vez tarda **de 5 a 30 minutos**, según la computadora:

```
docker compose logs -f bd
```

Termina cuando dice `✓ Base «imss» lista`. Sal con **Ctrl+C**: la base sigue encendida.

## Conectarse

| Dato | Valor |
|---|---|
| Servidor | `localhost` |
| Puerto | `5433` |
| Base | `imss` |
| Usuario | `imss` |
| Contraseña | `imss` |

Prueba rápida: `SELECT count(*) FROM receta;`

## Actualizar a una versión nueva

Esto borra la base que tienes y lo que le hayas cambiado:

1. Descarga el `imss.dump` nuevo de **Releases** y reemplaza el que está en `respaldo/`.
2. Dentro de la carpeta corre `git pull`, luego `docker compose down -v` y luego `docker compose up -d`.

## Uso diario

Siempre dentro de la carpeta `imss-base-de-datos`:

| Para | Comando |
|---|---|
| Apagar la base | `docker compose stop` |
| Volver a encenderla (ya no restaura) | `docker compose start` |
| Ver si está lista | `docker compose ps` (dice `healthy`) |
| Borrarla y empezar de cero | `docker compose down -v`, luego `docker compose up -d` |

## Si algo sale mal

Mira los mensajes con `docker compose logs bd`. Si hay un recuadro con **✗**, dice la causa y qué hacer.

| Mensaje | Qué hacer |
|---|---|
| `Cannot connect to the Docker daemon` o `error during connect` | Abre Docker Desktop y espera a que diga *Engine running*. |
| `no configuration file provided: not found` | No estás en la carpeta: `cd imss-base-de-datos`. |
| `no hay ningún archivo .dump` | Falta el paso 3, o el archivo quedó en otra carpeta. |
| `hay más de un archivo .dump` | Deja en `respaldo/` solo el más nuevo. |
| `está dañado o incompleto` | Borra el `.dump` y descárgalo otra vez. |
| `port is already allocated` | La base anterior sigue encendida (ve «Antes de empezar»), o usa otro puerto: en PowerShell, `$env:IMSS_PUERTO="5434"` y luego `docker compose up -d`. |
| Sin espacio o sin memoria | Libera 15 GB en `C:`, o cierra otros programas. |

Después de corregirlo: `docker compose down -v` y `docker compose up -d`.
