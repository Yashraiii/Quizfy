FROM node:24-alpine

WORKDIR /server

COPY package*.json ./

RUN npm ci

COPY tsconfig.json ./

COPY prisma ./prisma/
COPY prisma.config.ts ./

RUN DATABASE_URL="postgresql://dummy:dummy@localhost:5432/dummy" npx prisma generate

COPY src ./src

EXPOSE 3000
CMD ["npx", "tsx", "src/index.ts"]


