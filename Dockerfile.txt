# 1. Use an official Node runtime as a parent image
FROM node:18-alpine

# 2. Set the working directory inside the container
WORKDIR /app

# 3. Copy package.json and install dependencies
COPY package*.json ./
RUN npm install

# 4. Copy the rest of your app's source code into the container
COPY . .

# 5. Make port 3000 available to the outside
EXPOSE 3000

# 6. Command to run the app
CMD ["node", "server.js"]
