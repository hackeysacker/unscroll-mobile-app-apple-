# FocusShield Mobile App

A gamified attention training iOS app built with React Native (Expo) and native iOS modules.

## Quick Start on Mac

### Prerequisites
- Node.js 18+ (install via `brew install node`)
- Xcode 15+ (from App Store)
- CocoaPods (install via `sudo gem install cocoapods`)

### Setup Steps

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Generate iOS project files:**
   ```bash
   npx expo prebuild --platform ios
   ```

3. **Install CocoaPods dependencies:**
   ```bash
   cd ios && pod install && cd ..
   ```

4. **Open in Xcode:**
   ```bash
   open ios/FocusShield.xcworkspace
   ```

5. **Run from Xcode:**
   - Select your target device or simulator
   - Press Cmd+R to build and run

### Alternative: Run via Expo CLI
```bash
npx expo run:ios
```

## Project Structure

```
├── app/              # Expo Router navigation screens
├── src/
│   ├── components/   # React Native components
│   ├── contexts/     # React contexts (Auth, Game, Settings)
│   ├── lib/          # Core utilities and game mechanics
│   └── types/        # TypeScript type definitions
├── ios/              # Native iOS modules
│   ├── FaceTracking/ # ARKit face tracking module
│   └── FocusShieldModule/ # Native utilities
├── assets/           # Images, fonts, sounds
└── supabase/         # Backend configuration
```

## Native iOS Features

The app includes custom native modules:
- **FaceTracking**: ARKit-based face detection for attention monitoring
- **FocusShieldModule**: Native utilities for iOS features

## Environment Variables

Copy `.env.example` to `.env` and fill in your values:
```bash
cp .env.example .env
```

## Troubleshooting

### Pod install fails
```bash
cd ios
pod deintegrate
pod cache clean --all
pod install
```

### Metro bundler issues
```bash
npx expo start --clear
```

### Xcode build fails
- Clean build folder: Shift+Cmd+K
- Delete DerivedData: `rm -rf ~/Library/Developer/Xcode/DerivedData`
