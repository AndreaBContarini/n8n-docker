FROM node:18-alpine

# Create working directory
WORKDIR /app

# Create the Node.js script
RUN echo 'console.log("Starting...");' > app.js && \
    echo 'setTimeout(() => {' >> app.js && \
    echo '  console.log("Hello World");' >> app.js && \
    echo '}, 3000);' >> app.js

# Run the script when container starts
CMD ["node", "app.js"]
