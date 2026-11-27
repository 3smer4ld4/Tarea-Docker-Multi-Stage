
# ETAPA 1: DEPENDENCIAS

FROM node:20-alpine AS deps

WORKDIR /app

# Copiar archivos de dependencias primero
COPY package.json package-lock.json ./

# Instalar dependencias reproducibles
RUN npm ci


# ETAPA 2: CONSTRUCCIÓN
FROM node:20-alpine AS builder

WORKDIR /app

# Reutilizar dependencias instaladas
COPY --from=deps /app/node_modules ./node_modules

# Copiar código fuente
COPY . .

# Generar aplicación optimizada
ENV NEXT_TELEMETRY_DISABLED=1

RUN npm run build

# ETAPA 3: PRODUCCIÓN

FROM node:20-alpine AS runner

WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
ENV PORT=3000
ENV HOSTNAME=0.0.0.0

# Crear usuario sin privilegios
RUN addgroup --system --gid 1001 nodejs \
    && adduser --system --uid 1001 nextjs

# Copiar únicamente los archivos de producción
COPY --from=builder --chown=nextjs:nodejs /app/public ./public

COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./

COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

CMD ["node", "server.js"]
