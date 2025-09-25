# 📱 Flutter Multi-Page iOS App

A beautiful, modern Flutter application with multi-page navigation, custom UI components, and hot reload support for iOS development.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=ios&logoColor=white)

## ✨ Features

- 🔥 **Hot Reload** - Instant code changes without losing app state
- 📱 **Multi-Page Navigation** - Seamless screen transitions
- 🎨 **Beautiful UI** - Custom widgets with gradients and shadows
- 📐 **Responsive Design** - Optimized for iOS devices
- 🧩 **Reusable Components** - Modular widget architecture

## 🚀 Quick Start

### Prerequisites

- Flutter SDK (3.35.4+)
- Xcode (16.4+)
- iOS Simulator
- macOS development environment

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd "Write One Flutter App"
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run on iOS Simulator**
   ```bash
   flutter run -d "Flutter iPhone"
   ```

## 🔧 Development Commands

### Essential Flutter Commands

| Command | Description | Usage |
|---------|-------------|-------|
| `flutter run -d "Flutter iPhone"` | Start app on iOS simulator | Initial launch |
| `r` | Hot reload 🔥 | Type in terminal while app is running |
| `R` | Hot restart | Type in terminal while app is running |
| `q` | Quit application | Type in terminal while app is running |
| `h` | Show all commands | Type in terminal while app is running |
| `flutter clean` | Clean build files | When having build issues |
| `flutter pub get` | Install dependencies | After updating pubspec.yaml |

### Device Management

```bash
# List available devices
flutter devices

# List available emulators
flutter emulators

# Launch iOS simulator
flutter emulators --launch apple_ios_simulator

# Run on specific device
flutter run -d <device-id>
```

### Debugging Commands

```bash
# Run with verbose output
flutter run -v

# Check Flutter installation
flutter doctor

# Analyze code for issues
flutter analyze

# Run tests
flutter test
```

## 📁 Project Structure

```
lib/
├── main.dart              # App entry point
├── screens/               # Application screens
│   ├── home_screen.dart   # Main landing page
│   └── second_screen.dart # Secondary page with interactions
└── widgets/               # Reusable UI components
    └── custom_card.dart   # Custom card widget
```

## 🎨 UI Components

### Custom Widgets

- **HomeScreen** - Main landing page with navigation
- **SecondScreen** - Interactive page with counter and animations
- **CustomCard** - Reusable card component with gradients

### Design Features

- Material Design 3
- Custom color schemes
- Gradient backgrounds
- Shadow effects
- Smooth animations

## 🔥 Hot Reload Workflow

1. **Start the app**
   ```bash
   flutter run -d "Flutter iPhone"
   ```

2. **Make code changes** in any `.dart` file

3. **Save the file** (Cmd+S)

4. **Hot reload** by typing `r` in the terminal

5. **See changes instantly** in the iOS simulator!

### Hot Reload Tips

- ✅ UI changes reload instantly
- ✅ State is preserved during reload
- ✅ Works with colors, text, layouts
- ❌ Use hot restart (`R`) for structural changes

## 🛠️ Troubleshooting

### Common Issues

**Flutter not found**
```bash
# Add Flutter to PATH in ~/.zshrc
export PATH="$PATH:/path/to/flutter/bin"
source ~/.zshrc
```

**iOS Simulator not detected**
```bash
# Check available devices
flutter devices

# Launch simulator manually
open -a Simulator
```

**Build failures**
```bash
# Clean and rebuild
flutter clean
flutter pub get
flutter run
```

**Code signing issues**
- Ensure project path has no spaces
- Use Xcode to resolve signing certificates

## 📱 Supported Platforms

- ✅ iOS Simulator
- ✅ iOS Device (with proper provisioning)
- ✅ Web (Chrome)
- ✅ macOS Desktop

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Resources

- [Flutter Documentation](https://docs.flutter.dev/)
- [Dart Language Guide](https://dart.dev/guides)
- [iOS Development](https://developer.apple.com/ios/)
- [Material Design](https://material.io/design)

---

**Happy Coding!** 🚀 Built with ❤️ using Flutter
