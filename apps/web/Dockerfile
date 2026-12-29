FROM node:22-alpine

WORKDIR /app

COPY package.json package-lock.json ./
COPY apps/web/package.json ./apps/web/package.json
RUN npm ci

COPY apps/web ./apps/web

ENV NODE_ENV=development
EXPOSE 3000

CMD ["npm", "run", "dev", "-w", "@faultlens/web", "--", "--hostname", "0.0.0.0"]
