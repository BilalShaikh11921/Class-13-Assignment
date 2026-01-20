# Get the nodejs verson 22 from the Docker hub
FROM node:22-alpine

# Set working directory where we will execute our commands
WORKDIR /app

# Copy package.json and package-lock.json to the working directory
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the rest of the application code to the working directory
COPY . .

# Build the application
RUN npm run build

# Expose the port on which the application will run
EXPOSE 3000

# Run the application
CMD [ "npm", "start" ]
