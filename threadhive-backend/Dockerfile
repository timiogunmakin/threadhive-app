FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY main.js db.js server.js ./
COPY src/ ./src/

EXPOSE 8080

CMD ["node", "main.js"]
