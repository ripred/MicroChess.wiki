# Contributing

Thank you for your interest in contributing to [MicroChess](https://github.com/ripred/MicroChess)! This open-source project welcomes contributions from the community to improve the chess engine, add features, fix bugs, or enhance documentation. This page outlines how you can contribute while ensuring compatibility with Arduino’s constraints (less than 2K RAM).

## Ways to Contribute
You can contribute in several ways:
- **Code Improvements**: Add features, optimize performance, or fix bugs in the codebase.
- **Documentation**: Enhance this wiki, add examples, or clarify instructions.
- **Testing**: Write or expand unit tests in `test/unit_test_001.cpp`.
- **Bug Reports**: Report issues with detailed steps to reproduce.
- **Feature Requests**: Suggest new functionality or improvements.
- **Visual Aids**: Propose or create additional demos (e.g., new GIFs for LED strip output).

## Getting Started
1. **Explore the Project**:
   - Review the [Code Structure](CodeStructure.md) to understand the codebase.
   - Check the [Installation](Installation.md) and [Usage](Usage.md) guides to set up MicroChess.
2. **Check Issues**:
   - Visit the [GitHub Issues page](https://github.com/ripred/MicroChess/issues) to find open tasks or report new ones.
   - Look for issues labeled “good first issue” for beginner-friendly tasks.
3. **Fork the Repository**:
   - Fork the MicroChess repository on GitHub.
   - Clone your fork:
     ```bash
     git clone https://github.com/your-username/MicroChess.git
     ```

## Contribution Guidelines
To ensure smooth collaboration, follow these guidelines:

### Code Contributions
- **Coding Standards**:
  - Use C++ consistent with the existing style (e.g., camelCase for variables, clear comments).
  - Keep memory usage low to stay within 2K RAM (e.g., avoid large arrays, use bit fields).
  - Optimize for Arduino’s limited processing power (e.g., minimize loops, use efficient algorithms).
- **File Structure**:
  - Place new functionality in appropriate files (e.g., move-related code in `move.h/cpp`).
  - Update `MicroChess.h` for new enums, structs, or prototypes.
- **Testing**:
  - Add unit tests in `test/unit_test_001.cpp` for new features or bug fixes.
  - Ensure tests pass on Arduino hardware (see [Testing](Testing.md)).
- **Pull Requests**:
  - Create a branch for your changes: `git checkout -b feature/your-feature`.
  - Commit changes with clear messages (e.g., “Add en passant validation in move.cpp”).
  - Push to your fork and submit a pull request (PR) to the main repository.
  - Include a description of changes, referencing related issues (e.g., “Fixes #12”).
- **Review Process**:
  - PRs are reviewed for functionality, memory efficiency, and adherence to standards.
  - Address feedback promptly to facilitate merging.

### Documentation Contributions
- **Wiki Updates**:
  - Edit existing Markdown files (e.g., `Home.md`, `Usage.md`) or add new ones.
  - Follow the existing structure and link to relevant pages.
- **Visual Aids**:
  - Create GIFs or images demonstrating features (e.g., LED strip animations).
  - Ensure assets are lightweight and hosted in the repository.
- **Submitting Changes**:
  - Propose wiki changes via PRs, editing files in the wiki or repository.
  - Clearly describe the purpose (e.g., “Clarify Serial Monitor setup in Installation.md”).

### Bug Reports
- Use the [GitHub Issues page](https://github.com/ripred/MicroChess/issues).
- Provide:
  - A clear title (e.g., “Crash when entering invalid move”).
  - Steps to reproduce (e.g., “Enter ‘e2e5’ in Serial Monitor”).
  - Expected vs. actual behavior.
  - Arduino model and setup details (e.g., Uno, FastLED version).
- Check for existing issues to avoid duplicates.

### Feature Requests
- Submit ideas via GitHub Issues, labeled as “enhancement.”
- Describe the feature, its benefits, and potential implementation challenges.
- Example: “Add support for custom LED color schemes in led_strip.cpp.”

## Development Environment
- **Tools**: Arduino IDE, Git, FastLED library (see [Installation](Installation.md)).
- **Testing**: Use Serial Monitor for output and AUnit for unit tests (optional).