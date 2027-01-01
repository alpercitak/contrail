FROM oven/bun:1.5.0 AS build
WORKDIR /app
COPY . .
RUN bun install --frozen-lockfile
RUN bun run build

FROM oven/bun:1.5.0-alpine
WORKDIR /app
COPY --from=build /app/services/feeder/dist ./dist

CMD ["bun", "dist/index.js"]
