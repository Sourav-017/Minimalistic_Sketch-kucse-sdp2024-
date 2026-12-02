# Minimalistic Sketch 🎨

A simple desktop paint application built with Java Swing and AWT. Draw, experiment with colors, and save your artwork through a straightforward interface.

Developed for the **KUCSE Software Development Project, 2024**.

## Features

- **Freehand drawing** on a scrollable canvas.
- **Brush colors** with preset buttons and a custom color chooser.
- **Adjustable brush size** using a slider.
- **Eraser tool** for removing parts of a drawing.
- **Undo and redo** for drawing strokes.
- **Zoom in, zoom out, and reset** to adjust the canvas view.
- **Custom background colors** with presets and a color chooser.
- **Clear canvas** to start a new drawing.
- **Local saving** through the File menu.

## Screenshots

### Application Overview

The drawing canvas and tool panel, with a sample sketch on a custom background.

![Minimalistic Sketch showing the drawing canvas, sample artwork, and tool panel](docs/screenshots/application-overview.png)

### Artwork in Detail

A closer view of the same sketch, showing multiple brush colors and thicker strokes.

![A closer view of colorful artwork in Minimalistic Sketch](docs/screenshots/artwork-detail.png)

## Getting Started

### Requirements

- **Java 18 or later** — the project configuration targets Java 18.
- A desktop environment to display the application window.
- A **JDK** if you want to compile the source code.

### Run the Packaged Application

1. [Download the repository ZIP](https://github.com/Sourav-017/Minimalistic_Sketch-kucse-sdp2024-/archive/refs/heads/master.zip) and extract it.
2. Open a terminal in the extracted project folder.
3. Run:

   ```bash
   java -jar Minimalistic_Sketch.jar
   ```

You can check your installed Java version with:

```bash
java -version
```

### Compile and Run from Source

Clone the repository and enter its folder:

```bash
git clone https://github.com/Sourav-017/Minimalistic_Sketch-kucse-sdp2024-.git
cd Minimalistic_Sketch-kucse-sdp2024-
```

Compile the Java files from the project root:

```bash
javac -d out src/main.java src/minimalistic/sketch/controller/*.java src/minimalistic/sketch/model/*.java src/minimalistic/sketch/view/*.java
```

Launch the application:

```bash
java -cp out main
```

The repository also includes NetBeans project configuration in `nbproject/`.

## How to Use

1. Choose a brush color using the upper **Color Chooser** or a preset color button.
2. Adjust the brush size with the slider.
3. Click and drag on the canvas to draw.
4. Use **Eraser**, **Undo**, and **Redo** to revise your sketch.
5. Use **+**, **−**, and **Reset** to change or restore the zoom level.
6. Change the canvas background using the lower **Color Chooser** or background color buttons.
7. Select **File → Save** to save your artwork locally.

Use **Clear** when you want to start a new drawing.

## Project Structure

```text
Minimalistic_Sketch-kucse-sdp2024-/
├── docs/
│   └── screenshots/               # Application screenshots
├── nbproject/                    # NetBeans project configuration
├── src/
│   ├── main.java                 # Application entry point
│   ├── minimalistic/sketch/
│   │   ├── controller/           # Input handling and application actions
│   │   ├── model/                # Brush and canvas logic
│   │   └── view/                 # Swing interface and drawing canvas
│   └── resources/                # Image resources
├── Archi pattern.pdf             # Architecture documentation
├── checklist.pdf                 # Project checklist
├── Minimalistic_Sketch.jar        # Packaged application
├── manifest.mf                   # JAR manifest template
└── README.md
```

## Built With

- **Java**
- **Swing and AWT** for the desktop interface and drawing
- **Model–View–Controller organization** for separating application responsibilities

## Contributors

Thanks to everyone who contributed to Minimalistic Sketch.

See the [contributors page](https://github.com/Sourav-017/Minimalistic_Sketch-kucse-sdp2024-/graphs/contributors) for the project team.
