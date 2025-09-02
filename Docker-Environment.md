# Chapter 1: Docker Environment

Welcome to the tutorial for the `Landmark-based-Localization-for-Indoor-Delivery-Robot` project! We're excited to guide you through setting up and understanding this cool project.

Our first stop is understanding how to get the project running on your computer without pulling your hair out over installations. That's where Docker comes in!

### The Problem: "It works on my machine!"

Have you ever heard someone say, "But it works on my computer!" when software doesn't run on another? This is a common problem in software development. Projects often need specific versions of tools, libraries, and operating systems. Getting all these pieces right on *every* computer can be a huge headache!

Our robot project uses many different tools and libraries, including the Robot Operating System (ROS), graphical interfaces, computer vision libraries, and more. Trying to install and configure all of these manually could take a long time and lead to version conflicts.

### The Solution: Docker Containers

Think of Docker like **shipping containers**. When goods are shipped around the world, they are packed into standard-sized containers. This way, it doesn't matter if you're loading them onto a truck, a train, or a ship – everyone knows how to handle a standard container.

In the software world, a **Docker container** is a standard package that bundles your project's code, all the libraries it needs, the operating system environment it expects, and configuration files. Everything required to run the software is sealed inside this container.

This means you don't need to install all the project's dependencies directly onto your computer. You just need Docker installed. Once Docker is running, it can run the project inside its container, completely isolated from your computer's main system.

Here's why this is awesome for our project:

1.  **Easy Setup:** You don't have to worry about installing ROS, specific library versions, etc., individually.
2.  **Consistency:** The project runs exactly the same way on anyone's computer, as long as they use the Docker container.
3.  **Isolation:** The project's dependencies won't interfere with other software on your computer.

### Key Concepts: Images and Containers

Docker uses two main concepts:

*   **Image:** This is like a blueprint or a recipe for the container. It's a read-only template that contains the project's code, libraries, settings, etc. You can think of it as the "package" itself, ready to be shipped. In our case, the project's developers have already created a Docker image containing everything needed.
*   **Container:** This is a running instance of an image. It's like taking the shipping container blueprint and actually building a specific, runnable container from it. You can start, stop, delete, or even create multiple containers from the same image.

### Getting the Project Running with Docker

To run our robot project using Docker, you need to follow these steps:

1.  **Install Docker:** You need Docker installed on your computer first. We recommend following the guide provided in the project's documentation:
    *   Go [here](/Docker%20Related/Installation%20Docker.md) for the Docker installation guide.
    *   Make sure to complete the steps, especially the ones that allow you to run Docker commands without `sudo` (as shown in "Allowing Docker Access without sudo" in the guide).
2.  **Build the Project Image:** While the project might provide a pre-built image, it's good practice to know how to build it from the provided `Dockerfile`. The `Dockerfile` is the recipe for our specific project image.
    *   The `Dockerfile` lists all the steps needed to set up the environment (installing libraries, copying code, etc.).
    *   To build the image, you use the `docker build` command. This command reads the `Dockerfile` and creates the image.

Let's look at the command to build the image (from `Docker Related/BuildingDockerFile.md`):

```bash
docker build -t ibrahimmansur4/my_fyp:v2.1 .
```

*   `docker build`: This tells Docker to build an image.
*   `-t ibrahimmansur4/my_fyp:v2.1`: This gives the image a name (`ibrahimmansur4/my_fyp`) and a tag or version (`v2.1`). This helps you keep track of different versions.
*   `.`: This tells Docker to look for the `Dockerfile` in the current directory.

Running this command will follow the instructions in the `Dockerfile` and create the project's Docker image on your system.

3.  **Run a Container from the Image:** Once the image is built, you can create and run a container from it. This is when the project's environment actually comes to life!

Here's the command to run the container (from `Docker Related/BuildingDockerFile.md`):

```bash
docker run --net=host --env="DISPLAY=$DISPLAY" --env="QT_X11_NO_MITSHM=1" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" --device=/dev/dri:/dev/dri --group-add video --env="XAUTHORITY=$XAUTH" --volume="$XAUTH:$XAUTH" --name=ros_ws_fyp -it ibrahimmansur4/my_fyp:v2.1
```

This command looks long and a bit scary, but let's break down the important parts for a beginner:

*   `docker run`: This tells Docker to create a new container and run it.
*   `-it`: These are two important flags. `-i` means interactive (you can type commands inside the container), and `-t` allocates a pseudo-TTY (like a terminal window). Together, they let you interact with the container's command line.
*   `ibrahimmansur4/my_fyp:v2.1`: This specifies which image to use to create the container (the one we just built).
*   `--name=ros_ws_fyp`: This gives your container a friendly name (`ros_ws_fyp`) so you can easily refer to it later instead of using its random ID.
*   `--net=host`, `--env="DISPLAY=$DISPLAY"`, `--volume="/tmp/.X11-unix:/tmp/.X11-unix:rw"`, `--device=/dev/dri:/dev/dri`, etc.: These flags are specifically for allowing the container to access your computer's display and graphics hardware. This is crucial because our project uses graphical interfaces (like the QT App) and potentially 3D simulations (in ROS). They allow windows created *inside* the container to appear on your computer's screen. Don't worry too much about the details of these flags for now, just know they are needed for the graphical parts of the project to work.
*   After running this command, you should find yourself inside a terminal prompt *within* the Docker container, ready to work on the project!

### Under the Hood: The Dockerfile Recipe

The `Dockerfile` is the heart of how the image is built. It's a simple text file with instructions.

Here's a simplified look at the provided `Dockerfile`:

```dockerfile
# Start from a base image (already has ROS, etc.)
FROM ibrahimmansur4/my_fyp:v2.2

# Install additional necessary packages
RUN apt-get update && \
    apt-get -y install \
        libgl1-mesa-glx \
        libgl1-mesa-dri \
        xauth \
        x11-apps \
        git && \
    rm -rf /var/lib/apt/lists/*

# Set up environment variables needed for GUI
ENV DISPLAY=:0
ENV QT_X11_NO_MITSHM=1
ENV XAUTHORITY=/root/.Xauthority

# Install ROS project dependencies
RUN rosdep init && \
    rosdep update && \
    rosdep install --from-paths src --ignore-src -r -y

# Set the working directory inside the container
WORKDIR /root/catkin_ws

# Copy *your project code* from your computer into the container
COPY . .

# Command to run when the container starts (default is just a bash shell)
CMD ["/bin/bash"]
```

*   `FROM ...`: This specifies a starting point, like using a pre-made base mix for a cake. This base image already has ROS installed, saving us a lot of steps.
*   `RUN ...`: These lines execute commands *inside* the image during the build process. They install software, set things up, etc.
*   `ENV ...`: These set environment variables, like configuring where graphical output should go.
*   `WORKDIR ...`: Sets the default directory you'll be in when you start the container.
*   `COPY . .`: This is important! It copies the project files from where you ran the `docker build` command on your computer into the container image.
*   `CMD ["/bin/bash"]`: This is the command that runs when you start a container from this image (unless you specify a different command with `docker run`). Here, it just drops you into a bash terminal.

In short, the `Dockerfile` takes a base ROS environment, adds specific libraries, sets up graphical access, copies the project code, and prepares it so that when you `docker run` it, you get a fully configured environment with your project ready to go.

Here's a simple flow of what happens:

```mermaid
sequenceDiagram
    participant User
    participant DockerCLI
    participant DockerEngine
    participant DockerImage
    participant DockerContainer

    User->>DockerCLI: docker build ...
    DockerCLI->>DockerEngine: Build image using Dockerfile
    DockerEngine->>DockerImage: Create image layer by layer based on Dockerfile instructions
    Note over DockerEngine: Installs software, copies code, etc.
    DockerEngine-->>DockerCLI: Image build complete
    DockerCLI-->>User: Image tag: name:version

    User->>DockerCLI: docker run ...
    DockerCLI->>DockerEngine: Run container from image
    DockerEngine->>DockerImage: Use image as template
    DockerEngine->>DockerContainer: Create and start a new container instance
    Note over DockerContainer: Environment from image is active
    DockerContainer-->>User: Provide access (e.g., terminal shell)
```

### Handy Docker Commands

Once you're using Docker, a few basic commands will be very useful (also found in [Installation Docker.md](/Docker%20Related/Installation%20Docker.md#basic-docker-commands)):

*   **List running containers:** See which of your containers are currently active.
    ```bash
    docker ps
    ```
*   **List all containers (running and stopped):** See all containers you've created.
    ```bash
    docker ps -a
    ```
*   **Stop a running container:** Gracefully shut down a running container (replace `<container_id>` with the ID or name from `docker ps`).
    ```bash
    docker stop <container_id>
    ```
*   **Start a stopped container:** Resume a container that was stopped.
    ```bash
    docker start <container_id>
    ```
*   **Connect to a running container's terminal:** Open a new terminal session *inside* an already running container. This is useful if you closed your original container terminal but want to get back in.
    ```bash
    docker exec -it <container_id> bash
    ```
*   **Remove a container:** Delete a container (you must stop it first).
    ```bash
    docker rm <container_id>
    ```
*   **List images:** See all Docker images stored on your system.
    ```bash
    docker images
    ```
*   **Remove an image:** Delete an image (you must remove any containers based on it first).
    ```bash
    docker rmi <image_id>
    ```

Using these commands, you can manage your project's Docker container easily.

### Conclusion

In this chapter, we learned that Docker provides a way to package our entire project, including all its dependencies, into a consistent and isolated environment called a container. This solves the problem of complex setups and ensures the project runs the same way everywhere. We saw how to install Docker, build the project's image using the `Dockerfile`, and run a container to get our project environment up and running with GUI access. We also covered some basic commands to manage containers.

Now that we have the project environment ready inside the Docker container, we can start exploring the different parts of the project. In the next chapter, we'll dive into the **User Interface**, which is a graphical application built with QT.

[User Interface (QT App)](02_user_interface__qt_app__.md)

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/Docker Related/BuildingDockerFile.md), [[2]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/Docker Related/Installation Docker.md), [[3]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/Docker Related/My Project Setup.md), [[4]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/Dockerfile)</sup></sub>