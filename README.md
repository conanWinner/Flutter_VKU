# 🚀 Flutter Intermediate Project Set (10 Projects)

This repository contains 10 Flutter projects, each in its own git branch. Each project demonstrates different Flutter concepts and best practices.

## 📋 Projects Overview

### Week 1 – Core UI, State & Navigation

1. **Project 1: Personal Profile App** (`project-1-personal-profile`)
   - Basic layout with Column, ListTile, CircleAvatar, Card
   - Responsive UI with dark mode toggle
   - Skills display with progress indicators

2. **Project 2: Todo App** (`project-2-todo-app`)
   - StatefulWidget with local state management
   - ListView.builder for dynamic lists
   - SharedPreferences for local storage
   - Add, complete, and delete tasks

3. **Project 3: News Reader App** (`project-3-news-reader`)
   - REST API integration with http package
   - FutureBuilder for async data
   - Error handling and loading indicators
   - NewsAPI.org integration (with mock data fallback)

4. **Project 4: Chat UI Clone** (`project-4-chat-ui`)
   - Complex layouts with scrolling
   - Dynamic message bubbles
   - ListView with custom message UI
   - Real-time chat interface simulation

5. **Project 5: Note App** (`project-5-note-app`)
   - Provider for state management
   - ChangeNotifier pattern
   - Create, edit, and delete notes
   - Real-time updates across the app

### Week 2 – Networking, Persistence & Integration

6. **Project 6: Weather App** (`project-6-weather-app`)
   - Geolocation with geolocator package
   - Weather API integration (OpenWeatherMap)
   - FutureBuilder for async operations
   - Location permissions handling

7. **Project 7: Expense Tracker** (`project-7-expense-tracker`)
   - Local storage with Hive
   - Charts with fl_chart package
   - Expense tracking with categories
   - Pie chart visualization

8. **Project 8: Photo Gallery App** (`project-8-photo-gallery`)
   - Image picker integration
   - Permission handler for camera/gallery access
   - GridView for gallery display
   - Image preview and deletion

9. **Project 9: Reminder App** (`project-9-reminder-app`)
   - Local notifications with flutter_local_notifications
   - DateTimePicker for scheduling
   - Timezone handling
   - Scheduled notifications

10. **Project 10: Firebase Login App** (`project-10-firebase-login`)
    - Firebase Authentication integration
    - StreamBuilder for auth state
    - Login/Register functionality
    - User profile display

## 🛠️ Getting Started

### Prerequisites
- Flutter SDK (3.8.1 or higher)
- Dart SDK
- Git

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Flutter_VKU
```

2. Checkout a project branch:
```bash
git checkout project-1-personal-profile
```

3. Install dependencies:
```bash
flutter pub get
```

4. Run the project:
```bash
flutter run
```

## 📁 Project Structure

Each project is in its own branch:
- `main` - Initial Flutter project setup
- `project-1-personal-profile` - Personal Profile App
- `project-2-todo-app` - Todo App
- `project-3-news-reader` - News Reader App
- `project-4-chat-ui` - Chat UI Clone
- `project-5-note-app` - Note App
- `project-6-weather-app` - Weather App
- `project-7-expense-tracker` - Expense Tracker
- `project-8-photo-gallery` - Photo Gallery App
- `project-9-reminder-app` - Reminder App
- `project-10-firebase-login` - Firebase Login App

## 🔑 API Keys & Configuration

Some projects require API keys or configuration:

### Project 3: News Reader App
- Get API key from [NewsAPI.org](https://newsapi.org/)
- Replace `YOUR_API_KEY_HERE` in `lib/main.dart`

### Project 6: Weather App
- Get API key from [OpenWeatherMap](https://openweathermap.org/api)
- Replace `YOUR_API_KEY_HERE` in `lib/main.dart`

### Project 10: Firebase Login App
- Set up Firebase project at [Firebase Console](https://console.firebase.google.com/)
- Add `google-services.json` for Android
- Add `GoogleService-Info.plist` for iOS
- Follow [Firebase Flutter setup guide](https://firebase.google.com/docs/flutter/setup)

## 📚 Learning Resources

- [Flutter Official Docs](https://docs.flutter.dev/)
- [Flutter Packages](https://pub.dev/)
- [freeCodeCamp Flutter Course](https://www.freecodecamp.org/news/learn-flutter-full-course/)

## 🎯 Key Concepts Covered

- **UI Components**: Column, Row, ListView, GridView, Card, ListTile
- **State Management**: StatefulWidget, Provider, setState()
- **Navigation**: Routes, Navigator
- **Local Storage**: SharedPreferences, Hive
- **Networking**: HTTP requests, REST APIs, JSON parsing
- **Device Features**: Camera, Gallery, Geolocation, Notifications
- **Firebase**: Authentication, StreamBuilder
- **Charts**: fl_chart for data visualization
- **Permissions**: Permission handling for device features

## 📝 Notes

- Each project is self-contained and can be run independently
- Projects include error handling and loading states
- Code follows Flutter best practices and Material Design 3
- Some projects include mock data for demonstration when API keys are not configured

## 🤝 Contributing

Feel free to fork this repository and create your own versions of these projects!

## 📄 License

This project is for educational purposes.

---

**Happy Coding! 🎉**
