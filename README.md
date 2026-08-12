# 🧊 cub3D - 42 School

> *A 3D graphical representation of a maze using raycasting principles. A deep dive into mathematical rendering, software optimization, and low-level graphical programming in C.*

![General Overview](./assets/readme/cub0.jpg)

## 💡 About The Project

**cub3D** is a graphics project from the 42 School common core that challenges you to create a "realistic" 3D graphical representation from a 2D map. Inspired by the legendary 90s game *Wolfenstein 3D*, this project utilizes the MiniLibX library to render a first-person perspective maze.

Moving beyond standard terminal outputs, this project forces a confrontation with mathematical geometry, window management, event handling, and strict software optimization. Rendering frames at a high rate requires calculating distances and pushing pixels directly to memory buffers as efficiently as possible.

---

## 🧠 Deep Dive: Core Concepts Explored

### 1. Raycasting & The DDA Algorithm
At the heart of the engine is the Raycasting algorithm, which calculates how to draw a 3D world on a 2D screen:
*   **Vector Mathematics:** The player's position and the camera plane are represented using 2D vectors. For every vertical strip (x-coordinate) of the screen, a ray is cast outward into the 2D map.

*   **Digital Differential Analysis (DDA):** Instead of checking every tiny step along a ray, the engine uses the DDA algorithm to efficiently jump from one grid intersection to the next. This significantly reduces calculations, teaching how to optimize mathematical operations to maintain a high frame rate.

*   **Perpendicular Wall Distance:** To prevent the "fisheye" effect, the Euclidean distance of the ray is converted to the perpendicular distance to the camera plane.

### 2. Direct Memory Manipulation for Rendering
Relying on high-level library functions to draw pixel-by-pixel (like `mlx_pixel_put`) is far too slow for real-time rendering. 
*   **Image Buffers:** True rendering optimization requires manipulating the image's raw memory address directly. By calculating the exact memory offset for a specific $(x, y)$ coordinate, you write pixel color bytes straight into the image buffer before pushing the entire frame to the window in a single call.

*   **Texture Mapping:** Wall textures (North, South, East, West) are read into memory. Based on where the ray hit the wall, the engine calculates the exact column of pixels to extract from the texture image and scale to the drawn wall height.

### 3. Rigorous Map Parsing
Before any graphics are drawn, the program must securely parse the `.cub` configuration file that looks like this:
![Functional Map](./assets/readme/cub1.jpg)

*   **Data Validation:** The parser extracts paths to the cardinal textures and the RGB colors for the floor and ceiling.

*   **Map Integrity:** The 2D maze map is validated to ensure no gaps exist—the player must be completely enclosed by walls. This often requires algorithms like Flood Fill to verify the boundaries.

If the map passed as argument is wrong is should display something similar to the following:
![Wrong Map](./assets/readme/cub2.jpg)

---

## 🛠️ Architecture Overview

### Map Parser & Validator
*   Reads the `.cub` file using and repurposing my [get_next_line](https://github.com/alvarosm99/get_next_line) project.

*   Validates configuration data, texture accessibility, and map enclosure geometry.

### The Raycaster Engine
*   **`ray_normalization()`**: Sets up the initial ray position and direction based on the current camera plane and the resolution of the screen.

*   **`trace_ray()`**: The core mathematical loop that steps through the 2D grid until a wall is hit.

*   **`draw_slice()`**: Determines how large the wall slice should be drawn on the screen based on the hit distance.

### Renderer & Event Hooks
*   **`render_loop()`**: Clears the buffer (drawing floor and ceiling), executes the raycaster for the walls, and pushes the final image to the MiniLibX window.

*   **Key Hooks:** Hooks into X11 events to capture `W, A, S, D` for movement and `Left/Right Arrows` for camera rotation, applying rotation matrices to the player's direction vectors.

---

## 🚀 Compilation & Usage

### Instructions
1. Clone the repository containing your project files.
2. Ensure the MiniLibX library is correctly installed or linked in the root directory.

### Compilation
Run the `make` command to compile the project. This will generate the `cub3D` executable.

```bash
make
```

## Usage
Execute the program by passing a valid .cub map file as an argument:

```bash
./cub3D maps/default.cub
```

Controls:

    W, A, S, D: Move forward, left, backward, right.

    ←, →: Rotate the camera view.

    ESC or Window 'X': Exit the game cleanly.
