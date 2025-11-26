# Execute Docker in N8N

This project sets up an [n8n](https://n8n.io/) instance capable of spawning and managing sibling Docker containers. This allows you to run isolated, language-agnostic tasks (like Python scripts for data plotting or Node.js jobs) directly from your n8n workflows.

## How It Works

1.  **Custom n8n Image**: The `Dockerfile.n8n` extends the official n8n image by installing the `docker-cli`.
2.  **Docker Socket Mounting**: The `compose.yml` mounts the host's Docker socket (`/var/run/docker.sock`) into the n8n container. This gives n8n permission to communicate with the Docker daemon on the host machine.
3.  **Mounted Resources**: The local `./dockerfiles` directory is mounted to `/dockerfiles` inside the container, providing ready-to-use build contexts for your tasks.

## Project Structure

-   **`compose.yml`**: Orchestrates the n8n service with the necessary permissions and volumes.
-   **`Dockerfile.n8n`**: Custom build ensuring `docker-cli` is installed and permissions are handled.
-   **`dockerfiles/`**: Contains example Dockerfiles for specific tasks:
    -   **`node/`**: A simple Node.js container that waits and logs a message (useful for testing async execution).
    -   **`plot/`**: A Python container with `matplotlib` and `numpy` that generates a plot (y=x) and outputs it as a Base64 encoded PDF.

## Getting Started

1.  **Setup Environment Variables**:
    Copy the example environment file and configure it:
    ```bash
    cp .env.example .env
    ```
    Edit the `.env` file to set up the necessary environment variables for the project.

2.  **Start the Service**:
    ```bash
    docker compose up -d --build
    ```

3.  **Access n8n**:
    Open your browser to `http://localhost:5678`.

4.  **Usage in Workflows**:
    You can now use the **Execute Command** node in n8n to run Docker commands.

    *Example: Building and Running the Plot Generator*
    ```bash
    # N8N Node 1 -  Build the image
    docker build -t plot-generator /dockerfiles/plot

    # N8N Node 2 - Run the container and capture output
    docker run --rm plot-generator
    ```
