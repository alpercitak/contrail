FROM oven/bun:1.5.0 AS base
WORKDIR /app
COPY . .
RUN bun install --frozen-lockfile
RUN bun run build

FROM oven/bun:1.5.0-alpine
WORKDIR /app
COPY --from=base /app/services/api/dist ./dist
COPY --from=base /app/services/api/package.json ./package.json

EXPOSE 3002
CMD ["bun", "dist/index.js"]
