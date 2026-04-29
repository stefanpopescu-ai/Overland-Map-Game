# Overland - The Land Border Geography Game

![Overland Game Header](image_0.png)

## Overview

**Overland** is an interactive, browser-based geography puzzle that challenges players to connect countries using only their shared land borders. Starting from a randomly assigned origin, your goal is to type in a sequence of neighboring countries to reach the specified destination in the fewest possible steps.

It is a simple yet addictive educational tool designed to test your spatial knowledge of global political borders. This project was notably developed with the assistance of advanced Large Language Models, utilizing both **Claude** and **Google Gemini AI** to rapidly prototype, write, and refine the code and UI.

## Key Features

* **Contiguous Pathfinding:** Navigate from Start to End by building a seamless chain of adjacent countries.
* **Border Validation:** The game logic instantaneously verifies that your guessed country shares a land border with your previous location.
* **Dynamic Interactive Map:** Powered by D3.js and TopoJSON, the map provides a responsive visual interface, highlighting your current path, start/end goals, and successful routes.
* **Optimal Path Calculation:** Behind the scenes, Overland uses a Breadth-First Search (BFS) algorithm to determine the absolute shortest route, allowing you to compare your performance against perfection.
* **Multiple Difficulty Modes:**
    * **Easy:** Complete world map with country names shown on hover.
    * **Medium:** Complete map, but country names are hidden (no tooltips).
    * **Hard:** The map is hidden. Only the countries you have successfully guessed become visible, plus the start and end points.
* **Quality of Life Tools:** Includes an autocomplete text input with dropdown suggestions for all valid countries, step and attempt counters, and an "Undo" feature for your path.

## How to Play

1.  A new puzzle generates a random `Start Country` (green) and `Destination Country` (red).
2.  Your task is to enter a country that borders the current country in your path (initially the start country).
3.  Type the name of a bordering country into the input box and click "Add Route."
4.  If valid, the new country is added to your visual trail and the map updates. If invalid, an error message appears.
5.  Repeat this process, chaining neighbors together, until your path successfully reaches the `Destination Country`.
6.  Try to solve the puzzle in the minimum steps calculated by the optimal route!

## Live Demo

*[Live Demo](https://stefanpopescu-ai.github.io/Overland-Map-Game/)*

## Installation & Local Usage

Overland is a simple "vanilla" web application (HTML, CSS, JS). No complex installation is required.

### Pre-requisites
* A modern web browser.
* A simple HTTP server (like Python's built-in server or Live Server in VS Code) for running TopoJSON data locally without CORS issues.

### Steps
1.  Clone the repository:
    ```bash
    git clone [https://github.com/yourusername/overland.git](https://github.com/yourusername/overland.git)
    cd overland
    ```
2.  Start a local server in the project directory. If you have Python installed, you can use:
    ```bash
    # For Python 3
    python -m http.server
    ```
    *(Alternatively, using an extension like 'Live Server' in Visual Studio Code is the easiest way).*
3.  Open your browser and navigate to the local address (e.g., `http://localhost:8000`).

## Technologies & Tools Used

* **HTML5 / CSS3:** Structure and modern UI styling.
* **JavaScript (Vanilla):** Game logic, BFS algorithm, interaction, state management.
* **D3.js (v7):** Map projection, rendering, and dynamic updates via SVG.
* **TopoJSON:** Efficient storage and rendering of world map data.
* **AI Assistance:** App built and iterated upon using **Claude** and **Google Gemini AI** for logic optimization, code generation, and UI/UX design improvements.

## Contributing

Contributions are welcome! If you have suggestions for new features, code improvements, or want to report bugs, please open an issue or submit a pull request. We are always looking for ways to make geography more fun and accessible.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.
