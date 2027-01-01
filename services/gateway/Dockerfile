FROM oven/bun:1.5.0 AS build
WORKDIR /app
COPY . .
RUN bun install --frozen-lockfile
RUN bun run build

FROM oven/bun:1.5.0-alpine
WORKDIR /app
COPY --from=build /app/services/gateway/dist ./dist

EXPOSE 3001
CMD ["bun", "dist/index.js"]
