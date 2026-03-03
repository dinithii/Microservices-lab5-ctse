FROM node:18-alpine

WORKDIR /app

# Install dependencies first (layer caching)
COPY package.json .
RUN npm install --production

# Copy source
COPY index.js .

EXPOSE 8082

CMD ["node", "index.js"]
