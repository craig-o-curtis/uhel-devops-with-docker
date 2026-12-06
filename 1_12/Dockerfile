FROM ubuntu:20.04

WORKDIR /app

# Install curl, which the README uses to set up Node.js 16
RUN apt-get update &&  apt-get install -y curl

# Set up Node.js 16, then install Node.js
RUN curl -sL https://deb.nodesource.com/setup_16.x | bash
RUN apt-get install -y nodejs

# Confirm installed
RUN node -v && npm -v

# Copy the app into the image so npm can install and build it
COPY . .

# Install the app's dependencies and build its static files
RUN npm install && npm run build

# Install and start the static file server described in the README
RUN npm install -g serve

EXPOSE 5001

# need the flags 
CMD ["serve", "-s", "-l", "5001", "build"]