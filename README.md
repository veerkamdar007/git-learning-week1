# Git Learning Project

A C++ project for learning Git fundamentals, version control, and collaboration workflows.

## Project Structure

```
.
├── src/              # Source files
│   ├── main.cpp      # Main application entry point
│   └── utils.cpp     # Utility function implementations
├── include/          # Header files
│   └── utils.h       # Utility function declarations
├── build/            # Build output directory (ignored by git)
├── docs/             # Documentation files
│   ├── NOTES.md      # Project notes
│   └── CONTRIBUTING.md # Contribution guidelines
├── .gitignore        # Git ignore rules
├── LICENSE           # MIT License
└── README.md         # This file
```

## Features

- **Greeting Function**: `greet(name)` - Returns a personalized greeting
- **Math Operations**: 
  - `add(a, b)` - Addition
  - `subtract(a, b)` - Subtraction
  - `multiply(a, b)` - Multiplication
- **String Utilities**: `toUpperCase(str)` - Convert string to uppercase

## Prerequisites

- C++ compiler (g++, clang, or MSVC)
- CMake (version 3.10 or higher) - optional
- Git (for version control)

## Build Instructions

### Using CMake

```bash
# Create build directory
mkdir build
cd build

# Generate build files
cmake ..

# Build the project
cmake --build .

# Run the executable
./git_learning_project
```

### Using g++ directly (Linux/Mac)

```bash
# Compile the project
g++ -I./include src/main.cpp src/utils.cpp -o main

# Run the executable
./main
```

### Using g++ directly (Windows)

```bash
# Compile the project
g++ -I./include src/main.cpp src/utils.cpp -o main.exe

# Run the executable
main.exe
```

### Using Visual Studio (Windows)

1. Open Visual Studio
2. Create a new C++ Console Application project
3. Add all source files from `src/` directory
4. Add include directory to project settings
5. Build and run

## Git Workflow

This project demonstrates various Git concepts:

- **Branching**: `master`, `dev`, `feature/math-operations`, `feature/string-utils`
- **Merging**: Combining feature branches into dev
- **Conflict Resolution**: Handling merge conflicts
- **Rebasing**: Creating linear history
- **Tagging**: Version releases (v0.1.0, v0.2.0, v1.0.0)

### Branch Strategy

- `master`: Production-ready code
- `dev`: Development integration branch
- `feature/*`: Feature-specific branches

## Version History

- **v1.0.0**: Complete project with .gitignore and multiple features
- **v0.2.0**: Added utility functions with greet
- **v0.1.0**: Initial version with basic project structure

## Contributing

Please read [CONTRIBUTING.md](docs/CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Learning Objectives

- ✅ Git initialization and configuration
- ✅ Creating commits with meaningful messages
- ✅ Branch creation and management
- ✅ Merging and resolving conflicts
- ✅ Rebasing for clean history
- ✅ Using .gitignore effectively
- ✅ Version tagging
- ✅ Documentation with README

## Contact

For questions or feedback, please open an issue in the repository.
