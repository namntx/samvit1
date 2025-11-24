# 🚀 Quick Start Guide - Using Claude Code

## Step 1: Copy Files to Claude Code

1. **Open Claude Code** (terminal-based AI coding tool)
2. Create a new Flutter project directory
3. Copy these files into your project:
   - `PROJECT_BRIEF.md` - Complete project specification
   - `pubspec.yaml` - Dependencies
   - `photo_app_ui_mockups.html` - Visual reference

## Step 2: Initial Project Setup

Paste this to Claude Code to initialize:

```
I want to create a Flutter photo app based on the PROJECT_BRIEF.md file. 

First, please:
1. Review the PROJECT_BRIEF.md to understand the full scope
2. Set up the initial Flutter project structure following the folder organization in the brief
3. Create the core theme, colors, and constants files
4. Implement the basic navigation structure
5. Create placeholder screens for: Splash, Onboarding, Login, Signup, Camera, Feed, Profile

Let's start with Phase 1 MVP features only. Focus on clean code, proper state management with Riverpod, and following Flutter best practices.

After setup, we'll implement features in this order:
- Authentication (Firebase)
- Camera module
- Basic filters
- Social features
- Widgets
- Premium features

Are you ready to begin? Start with the project structure setup.
```

## Step 3: Implementing Authentication (Week 1-2)

After project structure is ready:

```
Now let's implement Firebase Authentication:

1. Set up Firebase in the Flutter project (iOS & Android)
2. Create authentication repository with Riverpod
3. Implement login screen with email/password
4. Implement signup screen with username, email, password
5. Add form validation
6. Create user model and Firestore integration
7. Add forgot password flow
8. Implement auto-login if token exists

Follow these requirements:
- Use Riverpod for state management
- Follow the UI design in photo_app_ui_mockups.html
- Use the color scheme from PROJECT_BRIEF.md
- Handle all error cases gracefully
- Add loading states

Start with setting up Firebase configuration files.
```

## Step 4: Camera Module (Week 3-4)

```
Let's implement the camera functionality:

1. Request camera permissions
2. Create camera screen with real-time preview
3. Add camera controls:
   - Capture button
   - Flash toggle
   - Front/back camera switch
   - Grid overlay
4. Implement photo capture and save to local storage
5. Create a basic gallery to view captured photos
6. Add delete functionality

Requirements:
- Use the camera package
- Handle permissions properly
- Implement proper error handling
- Follow the camera UI design from the mockups
- Test on both iOS and Android

Focus on getting a working camera first, without filters.
```

## Step 5: Filter System (Week 5-6)

```
Now let's add the filter system:

1. Create filter engine using GLSL shaders or image processing
2. Implement LUT (Look-Up Table) filter application
3. Create 5 basic filters:
   - Original (no filter)
   - Vivid Dream (high saturation)
   - Vintage Matte (desaturated, warm)
   - Cinema Pro (neutral)
   - B&W Classic (black & white)

4. Generate LUT files for each filter (512x512 PNG format)
5. Create filter selector UI (horizontal carousel)
6. Add real-time filter preview in camera
7. Add filter intensity slider
8. Allow applying filters to saved photos

Technical requirements:
- Use GPU acceleration if possible
- Target 30fps for real-time preview
- Cache filter textures for performance
- Follow the filter UI from mockups

Start by generating the LUT files for these 5 filters.
```

## Step 6: Beauty Effects (Week 7-8)

```
Let's add AI-powered beauty effects:

1. Integrate Google ML Kit for face detection
2. Implement face detection in camera preview
3. Create beauty effect algorithms:
   - Skin smoothing (bilateral filter)
   - Skin brightening
   - Face slimming
4. Add beauty controls UI (side panel with sliders)
5. Allow adjusting intensity per effect (0-100)
6. Apply beauty effects in real-time
7. Save beauty settings with photos

Requirements:
- Use ML Kit Face Detection API
- Implement custom image processing for beauty effects
- Optimize for real-time performance
- Add toggle to enable/disable beauty mode
- Test with various face types and lighting

Start with face detection integration.
```

## Step 7: Social Features (Week 9-10)

```
Let's implement the social features:

1. Create friend system:
   - Search users by username
   - Send friend requests
   - Accept/reject requests
   - View friends list
   - Remove/block friends

2. Implement photo sharing:
   - Share photo to selected friends
   - Add caption
   - Upload to Firebase Storage
   - Save metadata to Firestore

3. Create feed screen:
   - Display friends' photos chronologically
   - Pull to refresh
   - Infinite scroll
   - Photo detail view

4. Add reactions & comments:
   - Quick emoji reactions
   - Text comments
   - Like counter
   - Comment list

5. Implement push notifications:
   - New photo from friend
   - New friend request
   - New reaction/comment

Follow the social UI designs from mockups. Use Firebase Cloud Firestore for database and Firebase Cloud Messaging for notifications.
```

## Step 8: Widget Implementation (Week 11-12)

```
Let's create the home screen widget (Locket-style):

1. iOS Widget (WidgetKit):
   - Create small widget (170x170)
   - Show latest photo from friends
   - Display sender name
   - Update automatically
   - Handle tap to open app

2. Android Widget (AppWidgetProvider):
   - Create 2x2 grid widget
   - Same functionality as iOS
   - Background updates
   - Handle tap intent

3. Widget update flow:
   - Friend shares photo → push notification → widget updates
   - Implement periodic refresh
   - Handle empty state

Requirements:
- Use home_widget package
- Test on both platforms
- Optimize image size for widget
- Handle network errors gracefully

Start with iOS widget implementation.
```

## Step 9: Additional Features & Polish (Week 13-16)

```
Final phase - polish and premium features:

1. Add 15 more filters (total 20):
   - Vivid Sunset, Classic Film, Retro Gold
   - Cinema Blue, Dark Moody
   - B&W Bold
   - Golden Hour, Arctic Blue, Soft Pink, etc.
   - Generate LUT files for each

2. Implement premium system:
   - In-app purchases integration
   - Subscription management ($2.99/month)
   - Free vs Premium feature gates
   - Premium filter locks

3. Polish all screens:
   - Add animations
   - Improve loading states
   - Better error messages
   - Add haptic feedback

4. Create onboarding flow:
   - 3-4 intro slides
   - Request permissions
   - Quick tutorial

5. Settings screen:
   - Account settings
   - Privacy controls
   - Notification preferences
   - Help & support

6. Testing & optimization:
   - Fix all bugs
   - Optimize performance
   - Test on multiple devices
   - Prepare for app store submission

Focus on user experience and making everything feel polished.
```

## Tips for Working with Claude Code

### 1. Be Specific
❌ "Add filters"
✅ "Implement LUT-based filter system with 5 filters: Original, Vivid Dream, Vintage Matte, Cinema Pro, and B&W Classic. Generate 512x512 PNG LUT files for each filter."

### 2. Reference the Brief
Always mention: "Following the specifications in PROJECT_BRIEF.md..."

### 3. Ask for Explanations
"Explain the filter rendering pipeline and how we achieve 30fps"

### 4. Request Tests
"Write unit tests for the filter application logic"

### 5. Iterate
Don't try to build everything at once. Build one feature, test it, then move to the next.

### 6. Show Visual Reference
"Follow the camera UI design in photo_app_ui_mockups.html"

### 7. Handle Issues
If something doesn't work:
"The real-time filter is laggy. Optimize the rendering pipeline to achieve 30fps by:
1. Reducing preview resolution
2. Using GPU acceleration
3. Caching filter textures"

## Common Commands for Claude Code

### Start Development
```bash
flutter create photo_app
cd photo_app
flutter pub get
```

### Run on Device
```bash
# iOS
flutter run -d ios

# Android
flutter run -d android

# Web (for testing)
flutter run -d chrome
```

### Generate Code
```bash
# For Riverpod and Freezed
flutter pub run build_runner build --delete-conflicting-outputs

# Watch mode (auto-regenerate)
flutter pub run build_runner watch
```

### Testing
```bash
# Unit tests
flutter test

# Integration tests
flutter test integration_test/
```

### Build for Release
```bash
# iOS
flutter build ios --release

# Android
flutter build apk --release
flutter build appbundle --release
```

## Project Milestones Checklist

### Milestone 1: Authentication ✓ (Week 1-2)
- [ ] Firebase setup
- [ ] Login screen
- [ ] Signup screen
- [ ] User model
- [ ] Auth state management

### Milestone 2: Camera ✓ (Week 3-4)
- [ ] Camera permissions
- [ ] Camera preview
- [ ] Photo capture
- [ ] Basic gallery
- [ ] Camera controls

### Milestone 3: Filters ✓ (Week 5-6)
- [ ] Filter engine
- [ ] 5 LUT files generated
- [ ] Filter selector UI
- [ ] Real-time preview
- [ ] Filter intensity

### Milestone 4: Beauty ✓ (Week 7-8)
- [ ] Face detection
- [ ] Skin smoothing
- [ ] Face slimming
- [ ] Beauty controls UI

### Milestone 5: Social ✓ (Week 9-10)
- [ ] Friend system
- [ ] Photo sharing
- [ ] Feed screen
- [ ] Reactions & comments
- [ ] Push notifications

### Milestone 6: Widget ✓ (Week 11-12)
- [ ] iOS widget
- [ ] Android widget
- [ ] Widget updates
- [ ] Push integration

### Milestone 7: Premium & Launch ✓ (Week 13-16)
- [ ] 15 more filters
- [ ] In-app purchases
- [ ] Onboarding
- [ ] Polish
- [ ] App store submission

## Troubleshooting

### Issue: Claude Code doesn't understand the context
**Solution:** Paste relevant sections from PROJECT_BRIEF.md in your prompt

### Issue: Code doesn't compile
**Solution:** "Fix the compilation errors in [file]. The error is: [paste error]"

### Issue: Need to change approach
**Solution:** "The current approach for [feature] isn't working because [reason]. Let's refactor it to use [new approach]"

### Issue: Performance problems
**Solution:** "Profile the app and identify performance bottlenecks. Optimize [specific area]"

## Best Practices

1. **Commit Often**: Use git and commit after each working feature
2. **Test on Real Devices**: Emulators don't show real performance
3. **Start Simple**: Get MVP working before adding advanced features
4. **Read Claude's Explanations**: Understand the code, don't just copy-paste
5. **Iterate**: Build → Test → Fix → Improve

## Resources

- PROJECT_BRIEF.md - Complete specifications
- photo_app_ui_mockups.html - Visual reference
- pubspec.yaml - Dependencies list
- Flutter docs: https://docs.flutter.dev
- Firebase docs: https://firebase.google.com/docs/flutter

## Ready to Start?

1. Copy PROJECT_BRIEF.md, pubspec.yaml, and photo_app_ui_mockups.html
2. Open Claude Code in your terminal
3. Paste the Step 2 prompt to initialize the project
4. Follow the implementation steps in order
5. Build incrementally and test frequently

Good luck building your photo app! 🚀📸
