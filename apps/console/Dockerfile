# Stage 1: Install dependencies
FROM oven/bun:1-alpine AS deps

WORKDIR /app

COPY package.json bunfig.toml bun.lock ./
COPY apps/console/package.json ./apps/console/
COPY packages/ui/package.json ./packages/ui/
COPY packages/dally/package.json ./packages/dally/
COPY packages/codegen/package.json ./packages/codegen/
COPY packages/config-typescript/package.json ./packages/config-typescript/
COPY packages/eslint-config/package.json ./packages/eslint-config/

RUN bun install

# Stage 2: Build the Next.js app
FROM oven/bun:1-alpine AS builder

WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

ENV NEXT_TELEMETRY_DISABLED=1
ENV NODE_OPTIONS="--max_old_space_size=1024"

RUN bun run build --filter=console

# Stage 3: Production runtime
FROM node:20-alpine AS runner

WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

RUN addgroup --system --gid 1001 nodejs && \
    adduser --system --uid 1001 nextjs

# Copy standalone output (requires output: 'standalone' in next.config.mjs)
COPY --from=builder --chown=nextjs:nodejs /app/apps/console/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/apps/console/.next/static ./apps/console/.next/static
COPY --from=builder --chown=nextjs:nodejs /app/apps/console/public ./apps/console/public

USER nextjs

EXPOSE 3001

ENV PORT=3001
ENV HOSTNAME="0.0.0.0"

CMD ["node", "apps/console/server.js"]
