# The bun entry's server.ts, built ahead of time into one standalone executable with
# `bun build --compile --aot` and run without the bun CLI or the TypeScript source.
# --aot (experimental, Bun 1.5.0) compiles the JavaScript to machine code at build time;
# the executable still carries the Bun runtime, so Bun.serve, Bun.SQL and
# Bun.RedisClient are the same ones the bun entry runs.
ARG BUN_VERSION=1.5.0
FROM oven/bun:${BUN_VERSION} AS build
WORKDIR /src
COPY server.ts ./
RUN bun build --compile --aot --outfile=/out/server ./server.ts

# The executable needs only glibc; the oven/bun images are Debian trixie, so the
# runtime stage is too.
FROM debian:trixie-slim
WORKDIR /app
COPY --from=build /out/server ./server
COPY entrypoint.sh ./
RUN chmod +x entrypoint.sh
EXPOSE 8080 8081 8082 8443 8443/udp
CMD ["./entrypoint.sh"]
