# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app

# Copy package.json and lock first (caching)
COPY package*.json ./
RUN npm install

# Copy rest of the source code
COPY . .

# Build the Next.js app
RUN npm run build

# Stage 2: Production
FROM node:20-alpine AS runner
WORKDIR /app

# Set NODE_ENV
ENV NODE_ENV=production

# Copy build and necessary files from builder
COPY --from=builder /app/package*.json ./
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/node_modules ./node_modules

# Create public directory if needed (Next.js may need it)
RUN mkdir -p public

# Expose the port
EXPOSE 3000

# Run the app
CMD ["npm", "start"]
