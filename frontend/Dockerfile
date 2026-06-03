FROM node:18-slim

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies (explicit rollup native binding — npm optional-deps bug on Linux)
RUN npm install \
 && npm install @rollup/rollup-linux-x64-gnu --no-save

# Copy the rest of the application
COPY . .

# Expose port
EXPOSE 5173

# Start the development server
CMD ["npm", "run", "dev", "--", "--host"]