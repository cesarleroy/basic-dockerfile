# Basic Dockerfile

A minimal example of using Docker: this repository contains a single Dockerfile that builds an image and runs a container to display a friendly greeting in the console.
Perfect for beginners who want to get started with Docker basics.

## Project reference

This repository was created as part of the **[roadmap.sh](https://roadmap.sh)** learning path.

Original challenge: [Basic Dockerfile](https://roadmap.sh/projects/basic-dockerfile).

### Prerequisites

Before you begin, make sure you have the following installed:

- Docker → [Download & Install Docker](https://docs.docker.com/get-started/get-docker/)

Once installed, verify that Docker is working correctly by running:

```bash
docker --version
```

If Docker is installed, you’ll see an output similar to:

```bash
Docker version 28.3.2, build 578ccf6
```

### Instructions

1. **Clone the repository**:

    ```bash
    git clone https://github.com/cesarleroy/basic-dockerfile.git
    cd basic-dockerfile
    ```

    or using SSH:

    ```bash
    git clone git@github.com:cesarleroy/basic-dockerfile.git
    cd basic-dockerfile
    ```

2. **Build the Docker image**:

    Run the following command to build the Docker image using the Dockerfile in the root directory:

    ```bash
    docker build -t basic-dockerfile .
    ```

3. **Run the Docker container**:

    After building the image, you can run the container using:

    ```bash
    docker run basic-dockerfile
    ```

4. **Output**:

    After running the container, you should see the following output in your terminal:

    ```bash
    Hello, Captain!