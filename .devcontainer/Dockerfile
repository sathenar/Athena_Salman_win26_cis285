FROM mcr.microsoft.com/devcontainers/base:ubuntu

# Install Node.js
RUN apt-get update && apt-get install -y curl \
  && curl -fsSL https://deb.nodesource.com/setup_18.x | bash - \
  && apt-get install -y nodejs

# Install Python & pip
RUN apt-get install -y python3 python3-pip

# Install Flask
RUN pip3 install flask

# Set working directory
WORKDIR /workspace

# Expose ports
EXPOSE 3000 5000

# Install Next.js globally
RUN npm install -g create-next-app

# Install Express generator
RUN npm install -g express-generator