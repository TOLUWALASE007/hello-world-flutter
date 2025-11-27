# Hello World Flutter App

A basic Flutter application that displays "Hello World" centered on the screen.

## Features

- Single screen application
- Centered "Hello World" text display
- Default text styling

## Requirements

- Flutter SDK (stable channel)
- Dart SDK (included with Flutter)
- Git

## Installation

1. Clone or download this project
2. Navigate to the project directory
3. Install dependencies:
   ```bash
   flutter pub get
   ```

## Running the App

To run the app, use one of the following commands:

### Web (Chrome)
```bash
flutter run -d chrome
```

### Windows Desktop
```bash
flutter run -d windows
```

### List Available Devices
```bash
flutter devices
```

## Project Structure

```
flutter/
├── lib/
│   └── main.dart      # Main application entry point
├── pubspec.yaml       # Project dependencies and configuration
└── README.md          # This file
```

## Code Overview

The app consists of a single `main.dart` file that:
- Creates a `MaterialApp` widget
- Displays a `Scaffold` with a centered `Text` widget
- Shows "Hello World" in the center of the screen

## Development

This is a basic Flutter starter project. You can extend it by:
- Adding more screens
- Implementing navigation
- Adding state management
- Creating custom widgets
- Adding dependencies in `pubspec.yaml`

## License

This project is open source and available for educational purposes.

