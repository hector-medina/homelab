# Immich

Immich es el servicio de backup y gestion de fotos y videos del homelab.

El stack usa el Docker Compose oficial de Immich como base y despliega:

- `immich-server`: aplicacion web y API en el puerto `2283`.
- `immich-machine-learning`: busqueda, reconocimiento y funciones de ML.
- `redis`: cola/cache interna con Valkey.
- `database`: PostgreSQL con VectorChord para Immich.

## Requisitos

- Docker Engine con soporte para `docker compose` v2.
- Al menos 4 GB de RAM; 6 GB o mas es recomendable.
- Espacio suficiente para `UPLOAD_LOCATION`.
- `DB_DATA_LOCATION` en un filesystem local con permisos POSIX. No uses una
  carpeta de red para la base de datos.

## Configuracion

1. Entra en esta carpeta:

   ```sh
   cd immich
   ```

2. Crea el fichero de variables local:

   ```sh
   cp .env.example .env
   ```

3. Edita `.env` antes del primer arranque:

   - `UPLOAD_LOCATION`: ruta donde guardar fotos y videos.
   - `DB_DATA_LOCATION`: ruta local para PostgreSQL.
   - `TZ`: zona horaria del servidor.
   - `DB_PASSWORD`: cambia el valor por una cadena aleatoria alfanumerica.
   - `IMMICH_VERSION`: deja `v2` o fija una version concreta.

## Arranque

Desde `immich/`:

```sh
docker compose up -d
```

Despues abre:

```text
http://<ip-del-servidor>:2283
```

## Operacion

Ver estado:

```sh
docker compose ps
```

Ver logs:

```sh
docker compose logs -f
```

Parar el servicio:

```sh
docker compose down
```

Actualizar usando las imagenes configuradas:

```sh
docker compose pull
docker compose up -d
```

Antes de actualizar Immich, revisa las notas oficiales de upgrade:

- https://docs.immich.app/install/upgrading/

## Backup

Incluye en tus copias:

- La ruta definida en `UPLOAD_LOCATION`.
- La ruta definida en `DB_DATA_LOCATION`.
- El fichero local `.env`, guardado fuera de git.

No se versionan `library/`, `postgres/` ni `.env`.
