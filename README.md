# homelab

Repositorio de definicion de servicios para el homelab.

## Servicios

| Servicio | Path | Puerto | Descripcion |
| --- | --- | --- | --- |
| Immich | [`immich/`](immich/) | `2283` | Backup y gestion de fotos y videos personales. |

## Flujo general

Cada servicio vive en su propia carpeta con su `docker-compose.yml`, un
`.env.example` y documentacion especifica. Los ficheros `.env` locales y los
datos persistentes no se versionan.

Para desplegar un servicio, entra en su carpeta, crea el `.env` a partir del
ejemplo y arranca con:

```sh
docker compose up -d
```
