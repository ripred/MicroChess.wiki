# MicroChess Wiki

Welcome to the MicroChess Wiki! [MicroChess](https://github.com/ripred/MicroChess) is a compact chess engine designed for Arduino-based embedded systems, operating within strict constraints of less than 2K RAM and 32K program flash. It implements full chess rules, including special moves like castling, en passant, and pawn promotion, and uses advanced algorithms such as minimax with alpha-beta pruning for efficient move evaluation. This wiki provides comprehensive documentation to help you understand, set up, and use MicroChess, whether you're an Arduino enthusiast, chess player, or developer interested in game engine design.

## Overview
MicroChess is an educational project showcasing how to build a turn-based game engine optimized for resource-constrained environments. Key features include:
- **Full Chess Implementation**: Supports all standard chess rules and moves.
- **Memory Efficiency**: Uses bit fields and optimized data structures to fit within Arduino’s limitations.
- **Visual Output**: Displays the game board on an 8x8 LED strip using the FastLED library.
- **Serial Interaction**: Allows move input and game monitoring via the Arduino Serial Monitor.
- **AI Algorithm**: Employs minimax with alpha-beta pruning for strategic gameplay.

The project is ideal for learning about chess programming, embedded systems, or algorithm optimization.

## Table of Contents
- [About](About.md): Learn about the project’s goals and technical specifications.
- [Installation](Installation.md): Step-by-step guide to set up MicroChess on your Arduino.
- [Usage](Usage.md): Instructions for playing or watching MicroChess.
- [Code Structure](CodeStructure.md): Overview of the source files and their roles.
- [Board Representation](BoardRepresentation.md): Details on the `board_t` class and memory optimization.
- [Move Generation](MoveGeneration.md): How moves are generated and validated.
- [Game Logic](GameLogic.md): Managing turns, check, and endgame conditions.
- [Evaluation](Evaluation.md): How the engine evaluates board positions.
- [Search Algorithm](SearchAlgorithm.md): Minimax and alpha-beta pruning explained.
- [Visuals](Visuals.md): Understanding the LED strip and serial console outputs.
- [Options](Options.md): Configuring game settings like search depth.
- [Statistics](Statistics.md): Tracking performance metrics.
- [Testing](Testing.md): Unit tests for code reliability.
- [Contributing](Contributing.md): How to contribute to the project.
- [License](License.md): Licensing information (MIT License).
- [FAQ](FAQ.md): Answers to common questions.
- [Changelog](Changelog.md): Version history and updates.

## Visual Demonstration
MicroChess outputs the game state in two ways:
- **LED Strip**: An 8x8 grid displays the board, with pieces represented by colors. See [MicroChessSmall.gif](https://github.com/ripred/MicroChess/blob/main/MicroChessSmall.gif) for a demo.
- **Serial Console**: Move history and board state are printed in the Arduino Serial Monitor. See [MicroChessConsole2.gif](https://github.com/ripred/MicroChess/blob/main/MicroChessConsole2.gif).

## Getting Started
To dive into MicroChess:
1. Follow the [Installation](Installation.md) guide to set up the project.
2. Check the [Usage](Usage.md) page to start playing or observing games.
3. Explore the [Code Structure](CodeStructure.md) and technical pages for a deeper understanding.

For questions or contributions, visit the [GitHub repository](https://github.com/ripred/MicroChess) or see [Contributing](Contributing.md).

---
[Back to Top](#microchess-wiki) | [Next: About](About.md)