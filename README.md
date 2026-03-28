# My Music Player

A simple and clean music player application built with Flutter. This project was created to learn the fundamentals of audio playback, asset management, and UI design in Flutter.

## Project Screenshot

![App Screenshot](assets/images/Bairn.jpg)

## Overview

This app features a minimalist dark-themed interface for playing local audio files. It currently plays a single track with full playback control (Play, Pause, and Stop) and displays custom album art.

## Features

*   **Audio Playback:** High-quality audio streaming from local assets.
*   **Playback Controls:** Intuitive buttons to start, pause, and stop the music.
*   **Dark Mode UI:** A sleek, modern dark theme for better visual comfort.
*   **Album Art:** Dynamic display of song covers for an enhanced user experience.

## Tech Stack & Libraries

*   **Flutter & Dart:** The core framework and language.
*   **just_audio:** A feature-rich audio player plugin used for its reliability and low-latency performance.
*   **Material Design 3:** For modern UI components and styling.

## Project Structure & Implementation

I structured the project to be as modular as possible for a single-page app:

1.  **Assets Management:** All audio files and images are organized in the `assets/audio/` and `assets/images/` directories and registered in `pubspec.yaml`.
2.  **Audio Logic:** I used the `AudioPlayer` class from `just_audio` to handle the playback state. The initialization happens in `initState` to ensure the audio is ready when the app starts.
3.  **UI Components:** 
    *   The **Album Art** is contained within a decorated `Container` with rounded corners.
    *   The **Controls** are managed through a `Row` of `IconButton` widgets that update the UI state using `setState`.

## How to Run This Project

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/kavya7011/my_music_project.git
    ```
2.  **Install dependencies:**
    ```bash
    flutter pub get
    ```
3.  **Run the app:**
    Connect a device or start an emulator and run:
    ```bash
    flutter run
    ```

## Key Learnings

Building this project helped me understand:
*   How to integrate third-party packages in Flutter.
*   Handling asynchronous operations like loading audio files.
*   Managing application state to reflect real-time playback changes.
*   Customizing themes and using the Material 3 design system.
