# 🎯 Quick Reference - Photo App Project

## 📦 Files Overview

| File | Size | Purpose | When to Use |
|------|------|---------|-------------|
| **README.md** | 13KB | Start here! Complete guide | First thing to read |
| **PROJECT_BRIEF.md** | 24KB | Complete specifications | Reference during development |
| **COPY_PASTE_PROMPTS.md** | 42KB | Ready-to-use prompts | Every development session |
| **CLAUDE_CODE_GUIDE.md** | 11KB | Tips & best practices | When stuck or starting |
| **photo_app_ui_mockups.html** | 54KB | Visual designs | When implementing UI |
| **pubspec.yaml** | 2KB | Flutter dependencies | Project setup |

## ⚡ Quick Start (Copy-Paste This!)

### Step 1: First Prompt for Claude Code

```
I'm building a Flutter photo camera app with film filters, beauty effects, and social sharing. I have complete documentation.

Create the initial project structure following Flutter best practices with:
- lib/core/ (theme, constants, utils)
- lib/data/ (models, repositories, services)
- lib/features/ (auth, camera, feed, profile)
- lib/shared/ (widgets)
- lib/filters/ (filter engine)

Setup:
1. Basic app structure with Riverpod
2. Theme with primary color #007AFF
3. Navigation structure
4. Placeholder screens for: Auth, Camera, Feed, Profile

Start with this. I'll provide detailed specs for each feature next.
```

### Step 2: After Project Structure is Ready

Open **COPY_PASTE_PROMPTS.md** and use:
- **Prompt 1.2** for Firebase setup
- **Prompt 1.3** for Login/Signup UI

## 🎨 Design System Quick Reference

```dart
// Colors
primaryBlue: #007AFF
textPrimary: #1D1D1F
textSecondary: #8E8E93
background: #F5F5F7
success: #34C759
error: #FF3B30

// Spacing (8px grid)
xs: 8, s: 12, m: 16, l: 20, xl: 24, 2xl: 32

// Border Radius
small: 8, medium: 12, large: 16, xlarge: 20

// Typography
display: 32/700
heading1: 24/600
heading2: 20/600
body: 16/400
caption: 14/400
```

## 📱 Features Checklist

### Phase 1: Auth (Week 1-2)
- [ ] Firebase setup
- [ ] Login screen
- [ ] Signup screen
- [ ] User model
- [ ] Auth provider (Riverpod)

### Phase 2: Camera (Week 3-4)
- [ ] Camera permissions
- [ ] Camera preview
- [ ] Photo capture
- [ ] Gallery screen
- [ ] Camera UI

### Phase 3: Filters (Week 5-6)
- [ ] Generate 5 LUT files
- [ ] Filter engine
- [ ] Filter selector UI
- [ ] Real-time preview
- [ ] Filter intensity

### Phase 4: Beauty (Week 7-8)
- [ ] ML Kit face detection
- [ ] Skin smoothing
- [ ] Face slimming
- [ ] Beauty controls UI

### Phase 5: Social (Week 9-10)
- [ ] Friend system
- [ ] Photo sharing
- [ ] Feed screen
- [ ] Reactions & comments
- [ ] Push notifications

### Phase 6: Widgets (Week 11-12)
- [ ] iOS widget
- [ ] Android widget
- [ ] Widget updates
- [ ] Deep linking

### Phase 7: Premium (Week 13-14)
- [ ] 15 more filters
- [ ] In-app purchases
- [ ] Premium gates
- [ ] Subscription management

### Phase 8: Polish (Week 15-16)
- [ ] Onboarding
- [ ] Settings screen
- [ ] Animations
- [ ] Testing
- [ ] App store prep

## 🔑 Key Technical Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| Framework | Flutter | Cross-platform, single codebase |
| State Management | Riverpod | Type-safe, modern, performant |
| Backend | Firebase | Fast MVP, managed services |
| Filters | LUT-based | Professional quality, GPU-accelerated |
| Face Detection | ML Kit | On-device, fast, free |
| Widget | home_widget | Cross-platform support |

## 📊 MVP Scope (First 6 Weeks)

**Must Have:**
- ✅ Authentication
- ✅ Camera with 5 filters
- ✅ Basic gallery
- ✅ Photo capture

**Should Have:**
- ✅ Beauty effects
- ✅ Friend system
- ✅ Basic feed

**Nice to Have:**
- ⚪ Widget
- ⚪ Premium features
- ⚪ Additional filters

## 🚀 Development Commands

```bash
# Create project
flutter create photo_app
cd photo_app

# Get dependencies
flutter pub get

# Run app
flutter run

# Generate code (Riverpod, Freezed)
flutter pub run build_runner build --delete-conflicting-outputs

# Watch mode
flutter pub run build_runner watch

# Run tests
flutter test

# Build release
flutter build apk --release  # Android
flutter build ios --release  # iOS
```

## 💡 Prompt Templates

### For New Features
```
Implement [feature name] following PROJECT_BRIEF.md section [X].

Requirements:
- [requirement 1]
- [requirement 2]
- Follow the UI design in photo_app_ui_mockups.html
- Use Riverpod for state management
- Add error handling and loading states

Provide:
1. Complete implementation
2. State management setup
3. Error handling
4. Unit tests
```

### For Debugging
```
I have an issue with [feature]:

Error: [paste error]

Code:
[paste code]

Please:
1. Identify the problem
2. Explain the fix
3. Provide corrected code
```

### For Optimization
```
Optimize [feature] for better performance.

Current: [metrics]
Target: [targets]

Code:
[paste code]

Provide optimized version with explanation.
```

## 🎯 Critical Paths

### User Authentication Flow
```
Splash → Onboarding → Signup → Camera Screen
              ↓
           Login → Camera Screen
```

### Photo Capture Flow
```
Camera → Select Filter → Apply Beauty → Capture → Share Modal → Upload
                                            ↓
                                         Gallery
```

### Social Interaction Flow
```
Feed → Photo Detail → React/Comment
                 ↓
              Add Friend → Friend Request → Accept
                                      ↓
                                   Share Photo
                                      ↓
                                Widget Updates
```

## ⚠️ Common Pitfalls

1. **Don't** implement all features at once
   - Build incrementally, test frequently

2. **Don't** skip real device testing
   - Emulator performance != real device

3. **Don't** forget error handling
   - Every async operation needs error handling

4. **Don't** ignore performance early
   - Optimize camera preview from the start

5. **Don't** use copyrighted names
   - Avoid Fujifilm, Sony in filter names

## 🔥 Hot Tips

1. **Use COPY_PASTE_PROMPTS.md religiously**
   - Save hours of prompt writing

2. **Reference PROJECT_BRIEF.md in every prompt**
   - Gives Claude Code full context

3. **Check photo_app_ui_mockups.html before UI work**
   - Match design exactly

4. **Commit after each working feature**
   - Use git frequently

5. **Test on real devices daily**
   - Catch issues early

## 📈 Success Metrics

### Week 2 Target
- [ ] Auth working end-to-end
- [ ] Users can signup/login
- [ ] Data saved to Firebase

### Week 4 Target
- [ ] Camera captures photos
- [ ] Gallery shows photos
- [ ] Basic UI polished

### Week 6 Target (MVP)
- [ ] 5 filters working
- [ ] Real-time preview smooth (>25fps)
- [ ] Can share photos locally

### Week 12 Target (Beta)
- [ ] All core features working
- [ ] Widget updates
- [ ] Ready for beta testing

### Week 16 Target (Launch)
- [ ] App submitted to stores
- [ ] Premium features live
- [ ] Marketing materials ready

## 🎓 Learning Checklist

By the end of this project, you'll know:
- [ ] Flutter app architecture
- [ ] Riverpod state management
- [ ] Firebase integration
- [ ] Camera APIs
- [ ] Image processing
- [ ] ML Kit
- [ ] LUT color grading
- [ ] Shaders (GLSL)
- [ ] Widgets (iOS/Android)
- [ ] In-app purchases
- [ ] Push notifications
- [ ] App store deployment

## 🆘 Emergency Commands

### If Claude Code seems lost
```
Let's reset. I'm building a photo app per PROJECT_BRIEF.md.

Current status: [what's done]
Next task: [specific task]

Reference PROJECT_BRIEF.md section [X] and implement [task] with:
- [specific requirement 1]
- [specific requirement 2]

Start fresh with this task.
```

### If code doesn't work
```
This code isn't working:
[paste code]

Error:
[paste error]

Expected behavior:
[describe what should happen]

Please debug and fix.
```

### If performance is bad
```
Performance issue in [feature]:
Current: [metric]
Target: [metric]

Profile and optimize this code:
[paste code]
```

## 📞 Quick Links

- Flutter docs: https://docs.flutter.dev
- Firebase docs: https://firebase.google.com/docs/flutter  
- Riverpod docs: https://riverpod.dev
- ML Kit docs: https://developers.google.com/ml-kit

## 🎉 Final Checklist Before Starting

- [ ] Read README.md
- [ ] Scanned PROJECT_BRIEF.md
- [ ] Viewed photo_app_ui_mockups.html
- [ ] Flutter installed
- [ ] Claude Code ready
- [ ] Firebase account created
- [ ] Excited to build!

## 🚀 You're Ready!

**Next Action:**
1. Open Claude Code
2. Paste the "Step 1" prompt above
3. Follow COPY_PASTE_PROMPTS.md
4. Build awesome app!

Good luck! 🎉📸

---

**Remember:** 
- Start with MVP
- Test frequently  
- Use the prompts
- Reference the brief
- Have fun!
