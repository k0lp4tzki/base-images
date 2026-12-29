# base-postgres-lena-cc: PostgreSQL 17 für LENA HRSuite und das LENA Cockpit
# (früher lokal als lena-cc-postgres:17 gebaut).
# Wie base-postgres-17, zusätzlich mit neu gebautem gosu und den Debian-xz-Fixes:
# Das offizielle Image liefert ein gosu aus, das mit einem alten Go gebaut wurde
# und vom Scanner gemeldet wird (stdlib, moby/sys/user, x/sys).
# Bewusst eigenständig (offizielle Images als Basis), damit der Build nicht von
# der Reihenfolge der anderen Basis-Images abhängt.
FROM golang:1.27-trixie AS gosu
ARG GOSU_VERSION=1.19
RUN apt-get update \
    && apt-get install -y --no-install-recommends git ca-certificates \
    && rm -rf /var/lib/apt/lists/*
RUN git clone --depth 1 --branch ${GOSU_VERSION} https://github.com/tianon/gosu /src
WORKDIR /src
RUN go get github.com/moby/sys/user@v0.4.1 golang.org/x/sys@v0.44.0 \
    && go mod tidy \
    && CGO_ENABLED=0 go build -trimpath -ldflags '-s -w' -o /gosu .

FROM postgres:17-trixie
RUN apt-get update \
    && apt-get upgrade -y \
    && rm -rf /var/lib/apt/lists/*
COPY --from=gosu /gosu /usr/local/bin/gosu
RUN gosu nobody true
