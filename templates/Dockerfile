# syntax=docker/dockerfile:1.7
#
# Build en dos etapas para <project>.
# Sirve para: docker-compose (local y prod), VPS y GitHub Actions.
# Para Railway se usa Dockerfile.railway (su builder no soporta cache mounts).
#
# --platform=$BUILDPLATFORM: el builder corre NATIVO (arm64 en un Mac M-series,
# amd64 en un runner) y Go cross-compila hacia $TARGETARCH. Sin esto, buildx
# emularía el builder con QEMU y el build se volvería lentísimo.
# Bases desde el espejo de Docker Hub en ECR Public: mismo contenido, sin el
# 429 Too Many Requests de Docker Hub en los runners compartidos. En CI hace
# falta además el login a ECR Public (ver ecs-deploy.yml).
FROM --platform=$BUILDPLATFORM public.ecr.aws/docker/library/golang:1.25-alpine AS builder

WORKDIR /src

RUN apk add --no-cache ca-certificates tzdata

# Los manifiestos van antes que el código: mientras go.mod/go.sum no cambien,
# esta capa se reutiliza aunque cambie todo lo demás.
COPY go.mod go.sum ./
RUN --mount=type=cache,id=<project>-gomod,target=/go/pkg/mod,sharing=locked \
    go mod download

COPY cmd ./cmd
COPY internal ./internal

# Cache mounts (BuildKit): persisten el module cache y el build cache de Go entre
# builds, así un cambio incremental solo recompila los paquetes tocados
# (~155s -> segundos). Los `id` explícitos acotan el cache a este proyecto.
# $TARGETARCH en el id del build cache evita que los builds amd64 y arm64 se
# bloqueen y se invaliden entre sí al construir multi-arch.
ARG TARGETOS
ARG TARGETARCH
RUN --mount=type=cache,id=<project>-gomod,target=/go/pkg/mod,sharing=locked \
    --mount=type=cache,id=<project>-gobuild-${TARGETARCH},target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=${TARGETOS:-linux} GOARCH=${TARGETARCH:-amd64} \
    go build -ldflags="-s -w" -o /out/api ./cmd/api

# Sin --platform: esta etapa hereda $TARGETPLATFORM y produce la imagen de la
# arquitectura pedida. Solo fija --platform=linux/amd64 aquí si quieres forzar
# una imagen amd64 desde un Mac ARM (p. ej. el servidor de prod es Intel).
FROM public.ecr.aws/docker/library/alpine:3.22

WORKDIR /app

# ca-certificates: TLS hacia APIs externas. tzdata: fechas en hora local.
# El usuario `app` evita correr como root: si alguien logra ejecutar algo dentro
# del contenedor, no lo hace con todos los permisos.
RUN apk add --no-cache ca-certificates tzdata \
    && addgroup -S app && adduser -S -G app app

COPY --from=builder /out/api /app/api

# Nada de `COPY .env`: sería un secreto horneado en la imagen y rompería el build
# en CI y en Railway, donde ese archivo no existe. Las variables entran por
# `env_file:` en compose, por el dashboard en Railway y por secrets en CI.

# Puerto >= 1024 para poder escuchar sin privilegios. Si el despliegue obliga a
# usar el 80 (p. ej. una task definition que ya lo tiene fijado), hay que añadir
# `libcap` al apk de arriba y darle la capacidad al binario ANTES del USER:
#   RUN setcap 'cap_net_bind_service=+ep' /app/api
# Ojo: eso mete un RUN del target en la etapa final y obliga a QEMU al construir
# multi-arch. Ver "Plataforma / ARM" en SKILL.md.
USER app

EXPOSE 3000

CMD ["/app/api"]
