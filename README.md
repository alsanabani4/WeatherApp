# Weather App

Author: Mohammed Al-Sanabani

## Project Description

This is a modern and intuitive weather application built with Flutter. It provides users with real-time weather information based on their current geographical location. The application leverages a BLoC (Business Logic Component) architecture for robust state management, ensuring a clear separation of concerns and a scalable codebase.

### Core Technologies/Frameworks:
- **Flutter:** A UI toolkit for building natively compiled applications for mobile, web, and desktop from a single codebase.
- **Dart:** The programming language used by Flutter.
- **BLoC (flutter_bloc):** A popular state management solution for Flutter that helps in separating business logic from UI.
- **geolocator:** A Flutter plugin for accessing location services on iOS, Android, and web.
- **weather:** A Dart package for fetching current and forecast weather data from OpenWeatherMap.

### Key Features:
- Displays current temperature in Celsius.
- Shows main weather condition (e.g., "Clouds", "Rain").
- Provides accurate sunrise and sunset times.
- Presents daily maximum and minimum temperatures.
- Dynamically updates weather information based on the device's current location.
- Handles location permissions gracefully.

## Setup & Installation

To get this project up and running on your local machine, follow these steps:

### Prerequisites

Before you begin, ensure you have the following installed:
- **Flutter SDK:** [Install Flutter](https://flutter.dev/docs/get-started/install)
- **Dart SDK:** (Comes with Flutter SDK)
- **A Weather API Key:** This application uses the OpenWeatherMap API. You will need to obtain a free API key from [OpenWeatherMap](https://openweathermap.org/api).

### Step-by-step Installation Instructions

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/weather_app.git
    cd weather_app
    ```
2.  **Install dependencies:**
    Navigate to the project root and run:
    ```bash
    flutter pub get
    ```
3.  **Create a `.env` file:**
    In the root directory of your project, create a new file named `.env`.
4.  **Add your API Key:**
    Open the `.env` file and add your OpenWeatherMap API key in the following format:
    ```
    OPEN_WEATHER_API_KEY=YOUR_OPENWEATHERMAP_API_KEY
    ```
    Replace `YOUR_OPENWEATHERMAP_API_KEY` with the actual API key you obtained from OpenWeatherMap.

## Usage

### Running the Project

To run the application in development mode:

```bash
flutter run
```

When prompted by your device, grant location permissions to allow the app to fetch weather data for your current location.

## Project Purpose

This project aims to provide a simple yet effective solution for users to quickly check real-time weather conditions without any manual input of location. It addresses the common need for immediate weather information for daily planning.

### Target Audience:
- General mobile users who need a quick and easy way to access weather updates.
- Developers looking for a practical example of Flutter development with BLoC architecture, API integration, and location services.

## Project Structure

The project follows a standard Flutter project structure with a focus on modularity:

```
weather_app/
├── android/              # Android specific project files
├── assets/               # Image assets used in the application
├── lib/                  # Main application source code
│   ├── bloc/             # BLoC (Business Logic Component) related files (events, states, bloc)
│   ├── data/             # Data related files (e.g., API key) - will be refactored
│   ├── screens/          # UI screens of the application
│   └── main.dart         # Application entry point and initial setup
└── pubspec.yaml          # Project dependencies and metadata
```