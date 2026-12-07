# Seam Carving — Content-Aware Image Resizing

This C++ project uses OpenCV to make an image smaller by removing paths of pixels called **seams**. It tries to remove areas with fewer details while keeping stronger edges and details in the image.

Unlike normal resizing, which scales every part of an image, seam carving chooses which pixels to remove. This can work well for images with large, simple backgrounds, but it can also distort objects when too much is removed.

## What the code does

1. Loads the image you enter.
2. Converts a copy to grayscale and uses Sobel filters to measure changes in brightness. These changes form an **energy map**: stronger edges have higher energy.
3. Uses **dynamic programming** to find a connected path with the lowest total energy.
4. Shows the selected path in red, then removes it.
5. Recalculates the energy map and repeats until the requested size is reached.
6. Displays the final image.

A vertical seam goes from top to bottom and removes one pixel from each row, reducing the width by one. A horizontal seam goes from left to right and removes one pixel from each column, reducing the height by one. The paths can bend; neighboring pixels on a seam differ by at most one position.

The program reduces the **width first**, then the **height**. The final image stays in color; grayscale is only used to calculate energy.

## Requirements

- A C++ compiler, such as `g++`
- OpenCV with its development files and GUI support
- `pkg-config` to supply the OpenCV compiler and linker flags
- A graphical desktop session to display the image window

## How to compile and run on Ubuntu / Debian

### 1. Install the required packages

```bash
sudo apt update
sudo apt install build-essential pkg-config libopencv-dev
```

### 2. Open a terminal in the project folder and compile

```bash
g++ -std=c++11 -O2 "Seam Carving.cpp" -o seam_carving $(pkg-config --cflags --libs opencv4)
```

Keep the quotes around `Seam Carving.cpp` because the filename contains a space. This command creates an executable named `seam_carving`.

### 3. Start the program

```bash
./seam_carving
```

### 4. Enter the image path and target size

For example, if `photo.jpg` is in the current folder and its original size is 800 pixels wide by 600 pixels tall:

```text
Enter the name of picture:
photo.jpg
Required size of the image:
700
500
```

Enter the target **width first**, followed by the target **height**, both in pixels. This example removes 100 vertical seams and 100 horizontal seams.

You can also enter a path such as `/home/yourname/Pictures/photo.jpg`. The current code reads the path using `cin >> pic_name`, so use a filename and path **without spaces**. Adding quotes at the input prompt does not fix this limitation.

### 5. View the result

The `Seam Carving` window shows each seam in red before removing it, with a 100 ms pause per seam. When resizing finishes, click the image window and press a key to exit.

**The program displays the result but does not save it to a file.**

## Input limits

- Enter positive whole numbers for the dimensions.
- Keep each target dimension less than or equal to the corresponding original dimension. This implementation only shrinks images; it cannot enlarge them.
- The current code does not validate dimension input, so invalid values can cause errors.
- Removing many seams takes longer and may visibly distort the image.

## Main functions

| Function | Purpose |
| --- | --- |
| `calculate_energy()` | Calculates pixel energy using grayscale Sobel gradients. |
| `find_vertical_seam()` | Finds the lowest-energy path from top to bottom. |
| `find_horizontal_seam()` | Finds the lowest-energy path from left to right. |
| `draw_vertical_seam()` / `draw_horizontal_seam()` | Highlights the selected seam in red. |
| `vertical_seam_removal()` / `horizontal_seam_removal()` | Creates an image with the selected seam removed. |
| `main()` | Reads input, repeatedly removes seams, and displays the result. |

## Time and space complexity

For a current image of height `H` and width `W`, finding and removing one seam takes **O(H × W) time** and **O(H × W) extra space**. Removing `K` seams takes at most **O(K × H × W) time**, using the original dimensions for this upper bound. The image gets smaller after each removal. Displaying each seam also adds a 100 ms pause.

## Common problems

- **`opencv2/opencv.hpp` not found or `opencv4` missing from pkg-config:** Install `libopencv-dev` and use the complete compile command above. You can check detection with `pkg-config --modversion opencv4`.
- **Picture could not be opened or found:** Check the image path. Relative paths are resolved from the terminal's current folder. Avoid spaces in the path.
- **The image window does not open:** Run from a graphical desktop with an OpenCV installation that supports GUI windows. A terminal-only server will need a display setup.
