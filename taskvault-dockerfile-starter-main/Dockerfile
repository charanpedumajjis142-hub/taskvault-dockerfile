
FROM node:20-bookworm-slim

WORKDIR /app

# Install OpenSSL required by Prisma
RUN apt-get update \
    && apt-get install -y --no-install-recommends openssl ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Install dependencies first
COPY package*.json ./
RUN npm ci

# Generate Prisma Client inside the Docker image
COPY prisma ./prisma
RUN npx prisma generate

# Copy the application source
COPY . .

EXPOSE 3000

CMD ["npm", "start"]
