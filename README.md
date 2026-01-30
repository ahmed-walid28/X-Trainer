<div align="center">

# 🏋️ X-Trainer

### Your AI-Powered Personal Fitness Companion

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com)
[![ML Kit](https://img.shields.io/badge/ML_Kit-Pose_Detection-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://developers.google.com/ml-kit)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

<p align="center">
  <strong>Track workouts • AI pose detection • Meal planning • Sleep tracking</strong>
</p>

---

</div>

## 📱 Overview

**X-Trainer** is a comprehensive fitness application built with Flutter that combines traditional workout tracking with cutting-edge AI-powered pose detection. Whether you're a beginner or a fitness enthusiast, X-Trainer helps you achieve your fitness goals with personalized guidance and real-time feedback.

---

## ✨ Features

### 🤖 AI-Powered Workout
| Feature | Description |
|---------|-------------|
| **Real-time Pose Detection** | Uses Google ML Kit to analyze your form during exercises |
| **Rep Counter** | Automatically counts repetitions for supported exercises |
| **Form Feedback** | Get instant feedback on your exercise technique |
| **Voice Guidance** | Text-to-speech instructions during workouts |

### 🏃 Workout Tracking
- 📊 **Progress Dashboard** - Track your fitness journey
- 📅 **Workout Scheduler** - Plan your weekly routines
- 🎯 **Goal Setting** - Set and achieve fitness milestones
- 📈 **Performance Analytics** - Visualize your improvements

### 🍎 Nutrition & Meal Planning
- 🥗 **Meal Planner** - Organize your daily meals
- 📋 **Meal Schedules** - Create weekly meal plans
- 🔍 **Food Details** - View nutritional information
- 💡 **AI Diet Suggestions** - Smart meal recommendations

### 😴 Sleep Tracker
- ⏰ **Sleep Schedules** - Set consistent sleep times
- 🔔 **Smart Alarms** - Wake up at optimal times
- 📊 **Sleep Analytics** - Monitor sleep patterns

### 👤 Profile & Progress
- 📸 **Photo Progress** - Visual body transformation tracking
- 🔄 **Before/After Comparison** - Side-by-side progress photos
- ⚙️ **Customizable Profile** - Personalize your experience

---

## 🏋️ Supported Exercises

| Exercise | AI Detection | Rep Counting |
|----------|:------------:|:------------:|
| Squats | ✅ | ✅ |
| Push-ups | ✅ | ✅ |
| Bicep Curls | ✅ | ✅ |
| Lateral Raises | ✅ | ✅ |
| Jumping Jacks | ✅ | ✅ |
| Shoulder Press | ✅ | ✅ |
| Lunges | ✅ | ✅ |

---

## 🛠️ Tech Stack

```
┌─────────────────────────────────────────────────────────┐
│                      X-Trainer                          │
├─────────────────────────────────────────────────────────┤
│  Frontend                                               │
│  ├── Flutter 3.x                                        │
│  ├── Dart                                               │
│  └── Provider (State Management)                        │
├─────────────────────────────────────────────────────────┤
│  Backend & Services                                     │
│  ├── Firebase Authentication                            │
│  ├── Cloud Firestore                                    │
│  └── Firebase Core                                      │
├─────────────────────────────────────────────────────────┤
│  AI & ML                                                │
│  ├── Google ML Kit (Pose Detection)                     │
│  ├── Camera Plugin                                      │
│  └── Flutter TTS (Text-to-Speech)                       │
├─────────────────────────────────────────────────────────┤
│  UI Libraries                                           │
│  ├── FL Chart (Data Visualization)                      │
│  ├── Carousel Slider                                    │
│  ├── Animated Toggle Switch                             │
│  └── Simple Progress Bars                               │
└─────────────────────────────────────────────────────────┘
```

---

## 📂 Project Structure

```
lib/
├── main.dart                 # App entry point
├── firebase_options.dart     # Firebase configuration
├── pose_painter.dart         # AI pose visualization
├── utils.dart                # Utility functions
│
├── common/                   # Shared utilities
│   ├── color_extension.dart  # Color themes
│   └── common.dart           # Common functions
│
├── common_widget/            # Reusable UI components
│   ├── round_button.dart
│   ├── round_textfield.dart
│   ├── workout_row.dart
│   └── ... (25+ widgets)
│
├── providers/                # State management
│   └── profile_provider.dart
│
├── screens/                  # AI Workout screens
│   ├── exercise_selection_screen.dart
│   ├── workout_screen.dart
│   └── workout_result_screen.dart
│
├── services/                 # External services
│   └── websocket_service.dart
│
└── view/                     # Feature modules
    ├── home/                 # Home & dashboard
    ├── login/                # Authentication
    ├── main_tab/             # Navigation
    ├── meal_planner/         # Nutrition
    ├── on_boarding/          # Onboarding flow
    ├── photo_progress/       # Progress photos
    ├── profile/              # User profile
    ├── sleep_tracker/        # Sleep features
    └── workout_tracker/      # Workout management
```

---

## 🚀 Getting Started

### Prerequisites

- Flutter SDK (3.x or higher)
- Dart SDK (3.x or higher)
- Android Studio / VS Code
- Firebase project (for authentication)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/ahmed-walid28/X-Trainer.git
   cd X-Trainer
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Configure Firebase**
   - Create a Firebase project at [Firebase Console](https://console.firebase.google.com)
   - Download `google-services.json` (Android) and `GoogleService-Info.plist` (iOS)
   - Place them in respective platform folders

4. **Run the app**
   ```bash
   # For Android
   flutter run -d android
   
   # For iOS
   flutter run -d ios
   
   # For Web
   flutter run -d chrome
   
   # For Windows
   flutter run -d windows
   ```

---

## 📸 Screenshots

<div align="center">

### 🚀 Onboarding & Authentication
| Welcome | Login | Sign Up | Profile Setup |
|:-------:|:-----:|:-------:|:-------------:|
| <img src="screenshots/01_onboarding.jpg" width="180"/> | <img src="screenshots/02_login.jpg" width="180"/> | <img src="screenshots/03_signup.jpg" width="180"/> | <img src="screenshots/04_profile_setup.jpg" width="180"/> |

### 🏠 Main Features
| Home Dashboard | Workout Tracker | Workout Details | Exercise Guide |
|:--------------:|:---------------:|:---------------:|:--------------:|
| <img src="screenshots/06_home.jpg" width="180"/> | <img src="screenshots/07_workout_tracker.jpg" width="180"/> | <img src="screenshots/08_workout_detail.jpg" width="180"/> | <img src="screenshots/09_exercise.jpg" width="180"/> |

### 🤖 AI-Powered Workout
| AI Exercise Detection | Real-time Pose Tracking |
|:---------------------:|:-----------------------:|
| <img src="screenshots/10_ai_workout.jpg" width="180"/> | <img src="screenshots/ai_detection/photo_6010377960331873162_y (2).jpg" width="180"/> |

### 🍎 Nutrition & Sleep
| Meal Planner | Meal Details | Sleep Tracker |
|:------------:|:------------:|:-------------:|
| <img src="screenshots/11_meal_planner.jpg" width="180"/> | <img src="screenshots/12_meal_detail.jpg" width="180"/> | <img src="screenshots/13_sleep_tracker.jpg" width="180"/> |

### 👤 Profile & Progress
| Profile | Progress Tracking |
|:-------:|:-----------------:|
| <img src="screenshots/14_profile.jpg" width="180"/> | <img src="screenshots/15_progress.jpg" width="180"/> |

</div>

---

## 🎯 Roadmap

- [x] Basic workout tracking
- [x] AI pose detection for exercises
- [x] Meal planning features
- [x] Sleep tracking
- [x] Photo progress tracking
- [ ] Social features (share progress)
- [ ] Wearable device integration
- [ ] Custom workout builder
- [ ] Advanced analytics dashboard
- [ ] Offline mode support

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Ahmed Walid**

[![GitHub](https://img.shields.io/badge/GitHub-ahmed--walid28-181717?style=flat-square&logo=github)](https://github.com/ahmed-walid28)

---

<div align="center">

### ⭐ Star this repo if you find it helpful!

**Made with ❤️ and Flutter**

</div>
