---
name: docker-golang-skills
description: Configura el build de Docker de un servicio (Go por defecto) con cache de BuildKit y soporte multiplataforma amd64/arm64, de forma que el mismo repo sirva para local/docker-compose, GitHub Actions y Railway. Úsala cuando pidan dockerizar un proyecto, acelerar un `docker build` lento, cachear dependencias/compilación, publicar la imagen desde GitHub Actions (GHCR), desplegar en Railway, o compilar para ARM / Apple Silicon (platform, TARGETARCH, buildx).
---

# Docker build con cache + multiplataforma (local / GitHub Actions / Railway)

Patrón probado en `integrafacturacion-backend`: build en dos etapas, cache mounts de
BuildKit, cross-compilación por arquitectura y un Dockerfile aparte para Railway.
Objetivo: un cambio incremental recompila en segundos en vez de ~155s.

## Piezas

| Archivo                        | Para qué                                       | Cache mounts                     |
| ------------------------------ | ---------------------------------------------- | -------------------------------- |
| `Dockerfile`                   | local, docker-compose, GitHub Actions, VPS     | Sí                               |
| `Dockerfile.railway`           | solo Railway                                   | No (o con `id=s/<service-id>-…`) |
| `railway.json`                 | apunta Railway a `Dockerfile.railway`          | —                                |
| `.github/workflows/docker.yml` | build multi-arch + push a GHCR con cache `gha` | Sí (capas)                       |
| `.dockerignore`                | evita invalidar capas y engordar el contexto   | —                                |

Las plantillas están en `templates/` de esta skill. Cópialas y sustituye
`<project>` por un slug del repo (los `id` de cache deben ser únicos por proyecto).

## Flujo

1. **Detecta el estado actual**: ¿ya hay `Dockerfile`, `railway.json`, workflows?
   Lee lo que exista antes de escribir; conserva puerto expuesto, `CMD`, versión
   de imagen base y paquetes del sistema que ya use el proyecto.
2. **Escribe el `Dockerfile`** desde `templates/Dockerfile`. Ajusta:
   - versión de Go / imagen base (mantén la que ya usa el repo),
   - los `COPY` de código (`cmd`, `internal`, …) — copiar solo lo necesario, y
     **siempre después** de `go.mod go.sum` + `go mod download`,
   - `id=` de los cache mounts → `<project>-gomod`, `<project>-gobuild`,
   - `EXPOSE` y `CMD`.
3. **Escribe `Dockerfile.railway`** (`templates/Dockerfile.railway`): idéntico pero
   **sin** `--mount=type=cache` y **sin** `COPY .env`.
4. **Escribe `railway.json`** (`templates/railway.json`) con
   `build.dockerfilePath = "Dockerfile.railway"`.
5. **Escribe el workflow** (`templates/docker.yml` → `.github/workflows/docker.yml`)
   si el repo publica imagen. Si no publica, omítelo y dilo.
6. **Revisa `.dockerignore`** (`templates/dockerignore`): sin él, cualquier archivo
   tocado invalida el `COPY` y tira el cache de capas.
7. **Añade targets al Makefile** si el repo tiene uno (`templates/Makefile.snippet`).
8. **Verifica** (ver abajo) y reporta tiempos reales, no estimados.

## Reglas que no se negocian

- **`go.mod`/`go.sum` se copian y descargan antes que el código.** Es la mitad del
  ahorro; los cache mounts son la otra mitad.
- **Nunca `COPY .env` en la imagen.** Es un secreto horneado en cada capa, y hace
  que el Dockerfile no sirva en CI ni en Railway (el archivo no existe ahí). Las
  variables entran por `env_file:` en compose, por el dashboard en Railway y por
  secrets en CI. Si un repo ya tiene ese `COPY`, señálalo y quítalo.
- **Un `id=` de cache por proyecto y por arquitectura.** Ids compartidos entre
  repos hacen que dos builds se pisen el cache. En multi-arch, incluye
  `$TARGETARCH` en el id o los dos builds concurrentes se bloquean entre sí.
- **BuildKit tiene que estar activo.** Docker ≥23 lo trae por defecto; en hosts
  viejos, `DOCKER_BUILDKIT=1 COMPOSE_DOCKER_CLI_BUILD=1`.
- **La imagen final es `alpine` + binario estático** (`CGO_ENABLED=0`), con
  `ca-certificates` y `tzdata` instalados: sin ellos fallan TLS y las zonas
  horarias en runtime.

## Plataforma / ARM

```dockerfile
FROM --platform=$BUILDPLATFORM golang:1.25-alpine AS builder
ARG TARGETOS TARGETARCH
RUN ... GOOS=$TARGETOS GOARCH=$TARGETARCH go build ...
```

- `--platform=$BUILDPLATFORM` hace que el builder corra **nativo** (arm64 en un
  Mac M-series, amd64 en el runner) y Go cross-compile al target. Sin eso, buildx
  emula el builder con QEMU y el build se vuelve lentísimo.
- Por eso **no hace falta `docker/setup-qemu-action`** con Go: no se ejecuta nada
  de la arquitectura ajena durante el build.
- La etapa final **no lleva `--platform`**: hereda `TARGETPLATFORM` y sale la
  imagen correcta. Solo pon `--platform=linux/amd64` explícito ahí si quieres
  forzar una imagen amd64 desde un Mac ARM (p. ej. el servidor de prod es Intel).
- Nunca dejes `GOARCH=amd64` fijo si vas a construir multi-arch: produce un
  binario amd64 dentro de una imagen etiquetada arm64.
- Un solo arch: `docker build --platform linux/arm64 .`
  Multi-arch (requiere push, no queda en el daemon local):
  `docker buildx build --platform linux/amd64,linux/arm64 --push -t <img> .`

## Cache en GitHub Actions — la parte que engaña

`cache-from/to: type=gha` cachea **capas**, no los `--mount=type=cache`. En un
runner efímero, `go mod download` se salta por cache de capa, pero el cache de
compilación de Go (`/root/.cache/go-build`) **se pierde entre runs** salvo que
uses `reproducible-containers/buildkit-cache-dance` (ver
`templates/docker.yml`, sección comentada). Empieza sin el dance: `type=gha,mode=max`
ya suele bajar el build a la mitad. Si al usuario le importan los segundos
restantes, actívalo — pero dile que añade sincronización de directorios en cada run.

## Railway

Railway construye con su propio builder; los `--mount=type=cache` con `id` libre
**fallan o se ignoran**, por eso existe `Dockerfile.railway` sin ellos. Railway
soporta cache mounts únicamente si el id va namespaced con el service id
(`id=s/<service-id>-go-build`). Es una optimización opcional: propónsela al
usuario, no la apliques sola — hay que pegar el service id del dashboard y si se
equivoca el build revienta. El default seguro es el Dockerfile sin cache mounts.
Railway inyecta las env vars desde el dashboard: nada de `.env` en la imagen.

## Otros stacks

Mismo esquema, cambiando qué se cachea:

| Stack  | Manifiestos primero                           | Cache mounts                             |
| ------ | --------------------------------------------- | ---------------------------------------- |
| Go     | `go.mod go.sum`                               | `/go/pkg/mod`, `/root/.cache/go-build`   |
| Node   | `package.json package-lock.json`              | `/root/.npm` (o `/pnpm/store`)           |
| Python | `pyproject.toml uv.lock` / `requirements.txt` | `/root/.cache/pip` (o `/root/.cache/uv`) |
| Rust   | `Cargo.toml Cargo.lock`                       | `/usr/local/cargo/registry`, `target/`   |

Con lenguajes compilados nativos (Rust, CGO) el cross-compile no es gratis: ahí sí
puede hacer falta QEMU o un toolchain cruzado, y conviene decirlo antes de prometer
multi-arch.

## Verificación

```bash
docker build -t <img>:test .                 # 1ª vez: build completo
touch <un archivo .go> && time docker build -t <img>:test .   # 2ª: debe ser segundos
docker build -f Dockerfile.railway -t <img>:railway .          # Railway no puede romperse
docker buildx build --platform linux/arm64 -t <img>:arm .      # cross-compile
docker image inspect <img>:arm --format '{{.Architecture}}'    # -> arm64
docker run --rm <img>:test <cmd de health o --version>
```

Reporta el tiempo del segundo build medido de verdad. Si el Dockerfile de Railway
no se pudo probar por falta de contexto, dilo explícitamente.
