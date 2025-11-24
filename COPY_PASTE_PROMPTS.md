# 📋 Copy-Paste Prompts for Claude Code

Đây là các prompts đã viết sẵn mà bạn có thể copy-paste trực tiếp vào Claude Code để implement từng phần của app. Các prompts này đã được optimize để Claude Code hiểu rõ và thực hiện đúng.

---

## 🎬 Phase 1: Project Setup & Authentication

### Prompt 1.1: Initialize Project Structure

```
I'm building a Flutter photo camera app with film filters and social features. I have a complete PROJECT_BRIEF.md with all specifications.

First, let's set up the project structure:

1. Create the following folder structure in lib/:
   - core/ (constants, theme, utils)
   - data/ (models, repositories, services)
   - features/ (auth, camera, feed, profile)
   - shared/ (widgets)
   - filters/ (shader files, filter engine)

2. Create these core files:
   - lib/core/constants/colors.dart (with primary blue #007AFF, text colors)
   - lib/core/theme/app_theme.dart (Material theme with our design system)
   - lib/core/constants/app_constants.dart
   - lib/main.dart (basic setup with Riverpod)

3. Set up the main.dart with:
   - ProviderScope wrapper
   - MaterialApp with our custom theme
   - Basic routing
   - Error handling

Use clean architecture principles and follow Flutter best practices. Start with these files and I'll tell you when to continue to authentication.
```

### Prompt 1.2: Firebase Setup

```
Now let's set up Firebase for authentication:

1. Create firebase configuration files:
   - lib/core/constants/firebase_constants.dart

2. Create authentication service:
   - lib/data/services/auth_service.dart
   - Methods: signUp, signIn, signOut, getCurrentUser
   - Use Firebase Authentication
   - Handle all Firebase exceptions

3. Create user model:
   - lib/data/models/user_model.dart
   - Fields: id, username, email, displayName, avatarUrl, createdAt, isPremium
   - Include toJson/fromJson methods
   - Use freezed for immutability

4. Create auth repository:
   - lib/data/repositories/auth_repository.dart
   - Wrapper around auth_service
   - Add error handling and logging

5. Create auth state management with Riverpod:
   - lib/features/auth/providers/auth_provider.dart
   - AuthState (authenticated, unauthenticated, loading)
   - AuthNotifier with sign in/up/out methods

Implement proper error handling and include detailed comments. Show me the code for each file.
```

### Prompt 1.3: Login & Signup UI

```
Let's create the authentication UI screens:

1. Login Screen (lib/features/auth/screens/login_screen.dart):
   - Email input field
   - Password input field (with visibility toggle)
   - Login button (blue, rounded)
   - "Forgot password?" link
   - "Don't have an account? Sign up" link
   - Loading state when logging in
   - Show error messages
   - Use Riverpod to call auth provider
   - Navigate to home on success

2. Signup Screen (lib/features/auth/screens/signup_screen.dart):
   - Username input
   - Email input
   - Password input (with strength indicator)
   - Confirm password input
   - Signup button
   - Validation for all fields
   - "Already have account? Login" link
   - Loading state
   - Navigate to home on success

3. Shared widgets (lib/shared/widgets/):
   - custom_text_field.dart (reusable input field)
   - custom_button.dart (primary button style)
   - loading_indicator.dart

Design requirements:
- Follow iOS/Material Design guidelines
- Use colors from our theme (primary blue #007AFF)
- Border radius: 12px for inputs, buttons
- Padding: 16px standard
- Font: System font
- Clean, minimal design

Implement form validation:
- Email: valid email format
- Username: 3-20 characters, alphanumeric
- Password: minimum 8 characters

Show me the complete implementation with proper state management.
```

---

## 📷 Phase 2: Camera Module

### Prompt 2.1: Camera Permissions & Setup

```
Let's implement the camera module:

1. Add camera permissions:
   - Update AndroidManifest.xml for camera permission
   - Update Info.plist for iOS camera permission
   - Create permission_service.dart to request permissions
   - Handle denied/restricted cases

2. Create camera state management:
   - lib/features/camera/providers/camera_provider.dart
   - CameraState with: isInitialized, controller, flashMode, cameraDirection
   - CameraNotifier with methods:
     * initializeCamera()
     * toggleFlash()
     * switchCamera()
     * takePicture()
     * dispose()

3. Create camera service:
   - lib/data/services/camera_service.dart
   - Initialize camera with optimal settings
   - Handle camera lifecycle
   - Capture photos with proper quality
   - Save to local storage

Requirements:
- Use camera package
- Handle both front and back cameras
- Default to back camera
- Resolution: 1920x1080 for preview, full resolution for capture
- Handle errors gracefully
- Add logging for debugging

Show implementation with error handling and detailed comments.
```

### Prompt 2.2: Camera UI

```
Create the camera screen UI:

lib/features/camera/screens/camera_screen.dart:

Layout:
- Full screen camera preview
- Status bar at top (time, battery)
- Camera controls at bottom (140px height, dark background with blur)
- Action buttons on right side (flash, settings, flip camera)

Bottom Controls:
1. Filter carousel (horizontal scroll, 80px height):
   - Show filter thumbnails (60x60, rounded 12px)
   - Filter name below thumbnail
   - Active filter has white border
   - Smooth scrolling

2. Capture button (centered, 70px diameter):
   - White circle
   - Border with transparency
   - Tap to capture
   - Animate on press

Right Side Actions (top: 60px from top):
- Flash button (auto/on/off states)
- Settings button
- Flip camera button
- Each button: 44x44, circular, dark background with blur

UI Requirements:
- Dark theme for controls
- Use backdrop filter blur effect
- Smooth animations
- Haptic feedback on interactions
- Show loading during capture
- Navigate to preview screen after capture

Create all necessary widgets:
- lib/features/camera/widgets/camera_controls.dart
- lib/features/camera/widgets/filter_carousel.dart
- lib/features/camera/widgets/capture_button.dart
- lib/features/camera/widgets/action_buttons.dart

Use Riverpod for state. Follow our design system colors and spacing.
```

### Prompt 2.3: Photo Storage & Gallery

```
Implement photo storage and gallery:

1. Create photo model:
   - lib/data/models/photo_model.dart
   - Fields: id, userId, localPath, imageUrl, filterName, filterSettings, beautySettings, caption, createdAt
   - toJson/fromJson methods
   - Use freezed

2. Create storage service:
   - lib/data/services/storage_service.dart
   - Save photo to app documents directory
   - Generate unique filename (UUID + timestamp)
   - Create thumbnail (300x300)
   - Methods:
     * savePhoto(File photo, PhotoModel metadata)
     * getPhotos()
     * deletePhoto(String id)
     * getPhotoPath(String id)

3. Create gallery screen:
   - lib/features/camera/screens/gallery_screen.dart
   - Grid layout (3 columns)
   - Show all captured photos
   - Tap to view full size
   - Long press to delete (with confirmation)
   - Pull to refresh
   - Empty state with message

4. Create photo detail screen:
   - lib/features/camera/screens/photo_detail_screen.dart
   - Full screen photo view
   - Swipe to dismiss
   - Share button
   - Delete button
   - Edit button (navigate to editor later)

5. Photo repository with Riverpod:
   - lib/data/repositories/photo_repository.dart
   - lib/features/camera/providers/gallery_provider.dart
   - Manage list of photos
   - CRUD operations

Use proper state management. Add loading states and error handling.
```

---

## 🎨 Phase 3: Filter System

### Prompt 3.1: Filter Engine Foundation

```
Let's implement the filter system using LUT (Look-Up Table) approach:

1. Create filter models:
   - lib/data/models/filter_preset.dart
   - FilterPreset class with:
     * id, name, displayName
     * lutAssetPath (path to LUT PNG file)
     * defaultAdjustments (exposure, contrast, saturation, etc.)
     * isPremium flag
   - FilterAdjustments class with all adjustment parameters

2. Define filter presets:
   - lib/core/constants/filter_presets.dart
   - Create list of 5 filters:
     1. Original (no LUT, identity)
     2. Vivid Dream (high saturation, vibrant)
     3. Vintage Matte (desaturated, warm, lifted blacks)
     4. Cinema Pro (neutral, skin-tone optimized)
     5. B&W Classic (monochrome, high contrast)

3. Create LUT generator script:
   - Create a Python script to generate 512x512 PNG LUT files
   - For each filter, implement color transformation
   - Save to assets/luts/[filter_name].png

Python script should:
- Take filter specifications (saturation, contrast, temperature, etc.)
- Generate 64x64x64 color cube mapped to 512x512 image
- Apply color transformations
- Export as PNG

Filters specifications:
- Vivid Dream: +30% saturation, +20% contrast, shadow crush
- Vintage Matte: -30% saturation, +20% shadows, +10 warm temperature
- Cinema Pro: neutral, slight contrast, skin tone preservation
- B&W Classic: desaturate, +40% contrast

Show the Python script and the Flutter model classes.
```

### Prompt 3.2: LUT Filter Application

```
Implement LUT filter application to images:

1. Create filter service:
   - lib/data/services/filter_service.dart
   - Method: applyLUTFilter(File inputImage, String lutPath, double intensity)
   - Load LUT image from assets
   - Apply LUT transformation to input image
   - Support intensity (0.0 - 1.0) for blending
   - Return processed image as Uint8List

Algorithm:
- For each pixel (r,g,b) in input image:
  * Map RGB values to LUT coordinates
  * Interpolate between LUT values
  * Blend with original based on intensity
  * Return new RGB value

2. Optimize for performance:
   - Process in isolate to avoid UI blocking
   - Cache loaded LUT images
   - Use efficient pixel operations
   - Target processing time: <100ms for 1920x1080

3. Create filter provider:
   - lib/features/camera/providers/filter_provider.dart
   - Current selected filter
   - Filter intensity
   - Methods to change filter and intensity
   - Apply filter to camera preview or saved photo

4. Test filter application:
   - Create test cases for each filter
   - Verify color transformations
   - Check performance benchmarks

Show complete implementation with detailed comments explaining the LUT mapping algorithm.
```

### Prompt 3.3: Real-Time Filter Preview

```
Implement real-time filter preview in camera:

1. Modify camera provider to support filters:
   - Add current filter state
   - Process camera frames with selected filter
   - Update preview in real-time

2. Camera frame processing:
   - Extract frames from camera stream
   - Apply LUT filter to frame
   - Display filtered frame
   - Target: 30fps minimum

3. Optimization strategies:
   - Reduce preview resolution (720p for preview)
   - Process every 2nd or 3rd frame if needed
   - Use compute isolate for heavy processing
   - Implement frame buffer

4. Update filter carousel:
   - lib/features/camera/widgets/filter_carousel.dart
   - Show thumbnail preview of each filter
   - Generate filter thumbnails from sample image
   - Smooth horizontal scroll
   - Highlight active filter
   - Animate filter change

5. Add filter intensity slider:
   - lib/features/camera/widgets/filter_intensity_slider.dart
   - Show when filter is selected
   - Range 0-100
   - Live preview as user drags
   - Haptic feedback

Handle edge cases:
- Camera not initialized
- Filter loading
- Performance throttling on low-end devices

Show implementation focusing on performance optimization.
```

---

## 💄 Phase 4: Beauty Effects

### Prompt 4.1: Face Detection Integration

```
Integrate ML Kit for face detection:

1. Setup ML Kit:
   - Add google_ml_kit dependency
   - Configure for iOS and Android
   - Set up face detector with options

2. Create beauty service:
   - lib/data/services/beauty_service.dart
   - Initialize face detector with:
     * enableLandmarks: true
     * enableContours: true
     * enableTracking: true
   - Method: detectFaces(InputImage image) returns List<Face>
   - Extract face landmarks (eyes, nose, mouth, jaw)

3. Face detection in camera:
   - Detect faces in camera preview
   - Draw face bounds for debugging (optional)
   - Extract face region
   - Cache face detection results
   - Run detection every 3-5 frames (not every frame)

4. Create beauty state management:
   - lib/features/camera/providers/beauty_provider.dart
   - BeautySettings class:
     * smoothing (0-100)
     * brightening (0-100)
     * slimming (0-100)
     * isEnabled (bool)
   - Methods to update each setting

Requirements:
- Handle multiple faces (process largest face)
- Handle no face detected (disable beauty effects)
- Optimize for real-time performance
- Add logging for debugging

Show complete implementation with ML Kit integration.
```

### Prompt 4.2: Beauty Effect Algorithms

```
Implement beauty effect algorithms:

1. Skin Smoothing (Bilateral Filter):
   - Algorithm: Bilateral filter preserves edges while smoothing
   - Input: face region, intensity (0-100)
   - Apply Gaussian blur with edge preservation
   - Blend with original based on intensity

2. Skin Brightening:
   - Algorithm: Adjust luminance in face region
   - Input: face region, intensity (0-100)
   - Convert to HSV
   - Increase V (value) channel
   - Convert back to RGB
   - Blend with original

3. Face Slimming:
   - Algorithm: Pinch distortion on face sides
   - Input: face landmarks, intensity (0-100)
   - Find face width and center
   - Apply pinch effect on left and right sides
   - Use landmark points as guides
   - Transform pixels inward

Create implementation:
- lib/data/services/beauty_service.dart (add methods)
- applySkinSmoothing(Uint8List image, Face face, int intensity)
- applySkinBrightening(Uint8List image, Face face, int intensity)
- applyFaceSlimming(Uint8List image, Face face, int intensity)

Each method should:
- Process only face region for efficiency
- Return processed image
- Handle edge cases
- Optimize for real-time (target <50ms per effect)

Use image processing libraries efficiently. Show complete implementations with comments explaining algorithms.
```

### Prompt 4.3: Beauty Controls UI

```
Create beauty effects UI:

1. Beauty controls panel:
   - lib/features/camera/widgets/beauty_controls.dart
   - Slide-in panel from right side (320px width)
   - Dark background with blur
   - Toggle button to show/hide panel

Panel contents:
   a. Enable/disable toggle at top
   b. Three sliders:
      - Smoothing (0-100)
      - Brightening (0-100)
      - Slimming (0-100)
   c. Each slider shows:
      - Label and current value
      - Slider control
      - Real-time preview as user drags

2. Beauty toggle button:
   - Add to camera action buttons
   - Icon: sparkle/star
   - Active state when beauty is on
   - Tap to show/hide controls panel

3. Integrate with camera:
   - Apply beauty effects to preview in real-time
   - Update as user adjusts sliders
   - Save beauty settings with captured photo
   - Show processing indicator

4. Custom slider widget:
   - lib/shared/widgets/beauty_slider.dart
   - Custom track (blue gradient)
   - Custom thumb (larger, shadow)
   - Value label
   - Smooth animations
   - Haptic feedback

Design requirements:
- Smooth 60fps animations
- Backdrop blur effect
- Modern iOS-style design
- Proper spacing and sizing
- Responsive to gestures

Show complete UI implementation with state management and animations.
```

---

## 👥 Phase 5: Social Features

### Prompt 5.1: Friend System Backend

```
Implement friend system with Firebase:

1. Database schema in Firestore:
   Collections:
   - users/{userId}
     * username, email, displayName, avatarUrl, createdAt
   - friendships/{friendshipId}
     * userId, friendId, status (pending/accepted/blocked), createdAt

2. Create friend service:
   - lib/data/services/friend_service.dart
   - Methods:
     * searchUsers(String query) - search by username
     * sendFriendRequest(String friendId)
     * acceptFriendRequest(String requestId)
     * rejectFriendRequest(String requestId)
     * getFriends(String userId)
     * getPendingRequests(String userId)
     * removeFriend(String friendId)
     * blockUser(String userId)

3. Create friendship model:
   - lib/data/models/friendship_model.dart
   - Fields: id, userId, friendId, status, createdAt
   - toJson/fromJson

4. Create friend repository:
   - lib/data/repositories/friend_repository.dart
   - Wrapper around friend service
   - Handle errors
   - Add caching

5. Security rules (Firestore):
   - Users can only modify their own friend requests
   - Both users must accept for friendship to be active
   - Blocked users can't send requests

Show complete backend implementation with proper error handling and security considerations.
```

### Prompt 5.2: Friend UI Screens

```
Create friend management UI:

1. Friends screen:
   - lib/features/profile/screens/friends_screen.dart
   - Tabs: Friends | Requests | Add
   - Friends tab:
     * List of accepted friends
     * Avatar, name, username
     * Tap to view profile
     * Swipe to remove (with confirmation)
   - Requests tab:
     * Pending incoming requests
     * Accept/Reject buttons
     * Show requester info
   - Add tab:
     * Search bar
     * Search results
     * Send request button
     * Loading states

2. User search:
   - lib/features/profile/widgets/user_search.dart
   - Debounced search input
   - Show matching users
   - Display: avatar, name, username
   - "Add Friend" button
   - States: not friend, pending, already friend

3. Friend list widget:
   - lib/features/profile/widgets/friend_list_item.dart
   - Reusable friend card
   - Avatar (circular)
   - Name and username
   - Action buttons (context-dependent)
   - Swipe actions

4. State management:
   - lib/features/profile/providers/friends_provider.dart
   - FriendsState (friends list, requests, search results)
   - Methods for all friend actions
   - Real-time updates from Firestore

Design:
- Clean list design
- Pull to refresh
- Loading skeletons
- Empty states with illustrations
- Error handling with retry

Show complete implementation with all screens and state management.
```

### Prompt 5.3: Photo Sharing System

```
Implement photo sharing to friends:

1. Photo sharing backend:
   - Firestore schema:
     * photos/{photoId}
       - userId, imageUrl, filterName, settings, caption, createdAt
     * photo_shares/{shareId}
       - photoId, senderId, receiverId, viewedAt, createdAt

2. Create share service:
   - lib/data/services/share_service.dart
   - Methods:
     * uploadPhoto(File photo, PhotoModel metadata)
     * sharePhotoToFriends(String photoId, List<String> friendIds)
     * getSharedPhotos(String userId)
     * markPhotoAsViewed(String shareId)

3. Storage:
   - Upload to Firebase Storage
   - Path: users/{userId}/photos/{photoId}.jpg
   - Generate thumbnail (300x300)
   - Get download URLs
   - Update Firestore with URLs

4. Share modal UI:
   - lib/features/camera/widgets/share_modal.dart
   - Bottom sheet with:
     * Caption input
     * Friend selector (checkboxes)
     * "Select All" option
     * Share button
     * Loading state
     * Success message

5. Share flow:
   - After capturing photo
   - Show share modal
   - User selects friends and adds caption
   - Upload photo with progress indicator
   - Share to selected friends
   - Send push notifications
   - Update widget
   - Navigate to feed

Implement:
- Progress indicator during upload
- Handle upload failures
- Retry mechanism
- Offline queue (save and retry later)

Show complete sharing implementation with proper error handling.
```

### Prompt 5.4: Feed Screen

```
Create the social feed:

1. Feed screen:
   - lib/features/feed/screens/feed_screen.dart
   - Show photos from friends (chronological)
   - Pull to refresh
   - Infinite scroll (pagination)
   - Empty state if no friends or photos

2. Photo card widget:
   - lib/features/feed/widgets/photo_card.dart
   - Layout:
     * Header: avatar, name, timestamp, menu (⋮)
     * Photo (full width, aspect ratio 4:3)
     * Actions: like, comment, share buttons
     * Like counter
     * Caption (if exists)
     * "View comments" (if comments > 0)
   - Tap photo to open detail view
   - Tap avatar to view user profile

3. Photo detail screen:
   - lib/features/feed/screens/photo_detail_screen.dart
   - Full screen photo
   - Swipeable carousel if multiple photos
   - Bottom sheet with:
     * Caption
     * Like count
     * Comments list
     * Comment input
   - Swipe down to dismiss

4. Reactions:
   - Quick emoji reactions: ❤️ 😂 😮 😢 👍
   - Show count per reaction type
   - User's reaction highlighted
   - Tap to add/change reaction
   - Animated reaction picker

5. Comments:
   - lib/features/feed/widgets/comment_list.dart
   - Show all comments
   - Avatar, username, comment text, timestamp
   - Delete button (own comments only)
   - Real-time updates
   - Comment input at bottom

6. Feed state management:
   - lib/features/feed/providers/feed_provider.dart
   - Load photos (paginated)
   - Real-time updates (new photos appear at top)
   - Optimistic updates for reactions/comments
   - Cache for offline viewing

Design:
- Instagram-like card design
- Smooth animations
- Loading states
- Error handling
- Efficient image loading (cached_network_image)

Show complete feed implementation with all interactions.
```

### Prompt 5.5: Push Notifications

```
Implement push notifications with Firebase Cloud Messaging:

1. Setup FCM:
   - Configure for iOS and Android
   - Request notification permissions
   - Get FCM token
   - Save token to user document in Firestore

2. Create notification service:
   - lib/data/services/notification_service.dart
   - Initialize FCM
   - Handle foreground notifications
   - Handle background notifications
   - Handle notification taps
   - Methods:
     * initNotifications()
     * requestPermission()
     * getToken()
     * onMessage (foreground)
     * onMessageOpenedApp (background tap)

3. Notification types:
   - New photo from friend
   - New friend request
   - Friend request accepted
   - New reaction on your photo
   - New comment on your photo
   - Daily reminder (if inactive)

4. Cloud Functions (or server-side):
   - Trigger on photo share → send to recipients
   - Trigger on friend request → notify user
   - Trigger on reaction/comment → notify photo owner
   
   (If using Cloud Functions, provide Node.js code)

5. In-app notification:
   - lib/shared/widgets/notification_badge.dart
   - Show red dot on Feed tab if unread
   - In-app banner for new photos while app is open
   - Notification settings screen

6. Notification payload:
   ```json
   {
     "notification": {
       "title": "New photo from Sarah",
       "body": "Sarah shared a new photo"
     },
     "data": {
       "type": "new_photo",
       "photoId": "123",
       "senderId": "456"
     }
   }
   ```

7. Handle notification actions:
   - Parse data payload
   - Navigate to appropriate screen:
     * new_photo → Photo detail
     * friend_request → Friends screen
     * reaction/comment → Photo detail
   - Update UI state
   - Mark as read

Show complete notification implementation for both client and server (if needed).
```

---

## 📲 Phase 6: Widget Implementation

### Prompt 6.1: iOS Widget (WidgetKit)

```
Create iOS home screen widget using WidgetKit:

1. Setup:
   - Create widget extension in Xcode
   - Add to iOS project
   - Configure app groups for data sharing

2. Widget implementation:
   - File: ios/PhotoWidget/PhotoWidget.swift
   - Widget size: Small (170x170)
   - Layout:
     * Photo image (fills most of widget)
     * Sender name overlay (bottom)
     * App icon badge (top right)
   
3. Widget data:
   - Share data between app and widget using App Groups
   - UserDefaults with app group identifier
   - Store: latest photo URL, sender name, timestamp

4. Widget timeline:
   - Provider: PhotoWidgetProvider
   - Timeline entries every 15 minutes
   - Update immediately when new photo arrives
   - Handle empty state (no photos)

5. Update widget from Flutter:
   - Use home_widget package
   - Method: updateWidget(photoUrl, senderName)
   - Call when:
     * New photo received
     * User views photo
     * App launches

6. Widget interaction:
   - Deep link to app on tap
   - Open to photo detail screen
   - Pass photo ID via URL scheme

Swift code structure:
```swift
struct PhotoWidget: Widget {
    let kind: String = "PhotoWidget"
    
    var body: some WidgetConfiguration {
        StaticConfiguration(kind: kind, provider: Provider()) { entry in
            PhotoWidgetEntryView(entry: entry)
        }
        .configurationDisplayName("Friend Photos")
        .description("See latest photos from your friends")
        .supportedFamilies([.systemSmall])
    }
}

struct PhotoEntry: TimelineEntry {
    let date: Date
    let photoUrl: String?
    let senderName: String?
}
```

Show complete Swift implementation and Flutter integration code.
```

### Prompt 6.2: Android Widget (AppWidgetProvider)

```
Create Android home screen widget:

1. Setup:
   - Create widget XML layout
   - Create widget provider class
   - Register in AndroidManifest.xml
   - Configure widget info

2. Widget layout:
   - File: android/app/src/main/res/layout/photo_widget.xml
   - Size: 2x2 grid (approximately 170x170dp)
   - Components:
     * ImageView for photo (rounded corners)
     * TextView for sender name (bottom overlay)
     * Container with rounded background

3. Widget provider:
   - File: android/app/src/main/kotlin/.../PhotoWidgetProvider.kt
   - Extend AppWidgetProvider
   - Override onUpdate, onReceive
   - Load photo from shared preferences
   - Update widget RemoteViews

4. Widget data sharing:
   - Use SharedPreferences
   - Store: photoPath, senderName, timestamp
   - Update from Flutter using home_widget package

5. Update mechanism:
   - Periodic updates (every 30 minutes)
   - Immediate update on new photo
   - Handle no photo state

6. Widget click handling:
   - PendingIntent to launch app
   - Pass photo ID via intent extras
   - Open to photo detail screen

Kotlin code structure:
```kotlin
class PhotoWidgetProvider : AppWidgetProvider() {
    override fun onUpdate(
        context: Context,
        appWidgetManager: AppWidgetManager,
        appWidgetIds: IntArray
    ) {
        for (appWidgetId in appWidgetIds) {
            updateWidget(context, appWidgetManager, appWidgetId)
        }
    }
    
    private fun updateWidget(
        context: Context,
        appWidgetManager: AppWidgetManager,
        appWidgetId: Int
    ) {
        // Load data and update views
    }
}
```

Show complete Kotlin implementation and Flutter integration.
```

### Prompt 6.3: Widget Update Flow

```
Implement complete widget update system:

1. Widget service in Flutter:
   - lib/data/services/widget_service.dart
   - Methods:
     * initWidget() - setup on app start
     * updateWidget(photoUrl, senderName)
     * clearWidget() - remove photo
   - Use home_widget package

2. Update triggers:
   a. When friend shares photo:
      - Receive push notification
      - Download photo to local storage
      - Update widget with new photo
      - Show notification badge

   b. When user views photo:
      - Mark as viewed
      - Update timestamp
      - Refresh widget

   c. Periodic refresh:
      - Check for new photos every 15 minutes
      - Update if new photo available

3. Widget provider setup:
   - lib/features/widget/providers/widget_provider.dart
   - Track widget state
   - Handle update requests
   - Queue updates if app is closed

4. Background handling:
   - iOS: Background fetch
   - Android: WorkManager for periodic updates
   - Handle app in background/closed state

5. Edge cases:
   - No internet connection - show last cached photo
   - No photos available - show empty state
   - Multiple photos - show most recent
   - Photo deleted - update to next photo or empty state

6. Testing:
   - Test widget updates in various app states
   - Test deep links
   - Test on different iOS/Android versions
   - Test with multiple widgets

Implementation flow:
```dart
// When new photo received
Future<void> onNewPhotoReceived(PhotoModel photo) async {
  // 1. Download photo to local storage
  final localPath = await downloadPhoto(photo.imageUrl);
  
  // 2. Update widget data
  await HomeWidget.saveWidgetData(
    'photo_url', localPath
  );
  await HomeWidget.saveWidgetData(
    'sender_name', photo.senderName
  );
  
  // 3. Request widget update
  await HomeWidget.updateWidget(
    name: 'PhotoWidget',
    iOSName: 'PhotoWidget',
    androidName: 'PhotoWidgetProvider',
  );
  
  // 4. Show notification
  await showNotification(photo);
}
```

Show complete widget update system with all edge cases handled.
```

---

## 💎 Phase 7: Premium Features & Polish

### Prompt 7.1: Additional Filters

```
Generate 15 additional filters (total 20):

1. Python script to generate LUTs:
   Create LUT files for:
   
   Vivid Series:
   - vivid_sunset.png (warm tones, +40% saturation)
   
   Vintage Series:
   - classic_film.png (faded, grain, low contrast)
   - retro_gold.png (sepia tone, warm)
   
   Cinema Series:
   - cinema_blue.png (cool tones, desaturated)
   - dark_moody.png (crushed blacks, high contrast)
   
   B&W Series:
   - bw_bold.png (dramatic contrast)
   
   Experimental:
   - golden_hour.png (warm glow, golden)
   - arctic_blue.png (cool, bright)
   - soft_pink.png (pastel pink)
   - fresh_mint.png (vibrant green)
   - purple_dream.png (purple haze)
   - neon_pink.png (bold magenta)
   - fog.png (muted, low contrast)
   - sunset_glow.png (orange/red)
   
   Premium (mark isPremium: true):
   - soft_focus.png (gaussian blur, dreamy)
   - pro_grade.png (professional color grading)

2. Update filter presets:
   - lib/core/constants/filter_presets.dart
   - Add all 15 new filters
   - Set isPremium flag for premium filters

3. Filter thumbnails:
   - Generate preview thumbnails for filter carousel
   - Use same sample image for all
   - Size: 60x60
   - Save to assets/filter_thumbnails/

For each filter, specify:
- Color adjustments (saturation, contrast, brightness, temperature)
- Curve adjustments (highlights, shadows, blacks, whites)
- Special effects (grain, vignette, blur)

Show Python script to generate all LUTs with proper color science.
```

### Prompt 7.2: In-App Purchases

```
Implement in-app purchases and subscriptions:

1. Setup:
   - Add in_app_purchase package
   - Configure App Store Connect (iOS)
   - Configure Google Play Console (Android)
   - Create product IDs

2. Products:
   - premium_monthly: $2.99/month subscription
   - premium_yearly: $24.99/year subscription (save 30%)
   - filter_pack_vivid: $0.99 one-time
   - filter_pack_vintage: $0.99 one-time
   - filter_pack_cinema: $0.99 one-time
   - beauty_pro: $4.99 one-time (advanced beauty)

3. Create purchase service:
   - lib/data/services/purchase_service.dart
   - Initialize IAP
   - Load products
   - Methods:
     * getProducts()
     * purchaseProduct(productId)
     * restorePurchases()
     * checkSubscriptionStatus()
     * cancelSubscription()

4. Premium state management:
   - lib/features/premium/providers/premium_provider.dart
   - PremiumState: isPremium, features, expiryDate
   - Check premium status on app launch
   - Listen for purchase updates
   - Update UI based on premium status

5. Paywall UI:
   - lib/features/premium/screens/premium_screen.dart
   - Beautiful premium landing page
   - Features list:
     * All 20+ filters
     * Advanced beauty effects
     * Unlimited friends
     * No ads
     * HD export
     * Priority support
   - Pricing options (monthly/yearly)
   - "Start Free Trial" button (7 days)
   - Restore purchases link
   - Terms and privacy links

6. Premium gates:
   - lib/shared/widgets/premium_lock.dart
   - Show lock icon on premium filters
   - Tap to show premium screen
   - Check before allowing premium features
   - Graceful upgrade prompts

7. Receipt validation:
   - Verify purchases server-side
   - Store premium status in Firestore
   - Sync across devices
   - Handle subscription expiry

Show complete IAP implementation with proper error handling and security.
```

### Prompt 7.3: Onboarding Flow

```
Create beautiful onboarding experience:

1. Onboarding screens:
   - lib/features/onboarding/screens/onboarding_screen.dart
   - 4 pages with swipe gesture
   
   Page 1: Welcome
   - Hero image: Camera icon
   - Title: "Capture Moments with Style"
   - Subtitle: "Professional film filters at your fingertips"
   
   Page 2: Filters
   - Hero image: Filter showcase
   - Title: "20+ Film-Inspired Filters"
   - Subtitle: "Vivid, Vintage, Cinema, and more"
   
   Page 3: Social
   - Hero image: Friends sharing
   - Title: "Share with Close Friends"
   - Subtitle: "Instant photo sharing to home screen widgets"
   
   Page 4: Beauty
   - Hero image: Beauty effects demo
   - Title: "AI-Powered Beauty"
   - Subtitle: "Look your best with smart enhancements"

2. UI components:
   - Smooth page transitions
   - Page indicators (dots at bottom)
   - Skip button (top right)
   - Next/Get Started button (bottom)
   - Beautiful gradients and animations

3. Permission requests:
   - After onboarding, request permissions:
     * Camera permission (with explanation)
     * Photo library permission
     * Notifications permission
   - Custom permission screens with illustrations
   - Handle denied permissions gracefully

4. First-time experience:
   - Camera tutorial overlay (first time opening camera)
   - Highlight filter selector
   - Show how to apply beauty effects
   - Quick tips

5. State management:
   - Save onboarding completed flag
   - Skip onboarding on subsequent launches
   - Allow viewing onboarding again from settings

Design:
- Modern, colorful design
- Smooth animations (page transitions, parallax)
- Lottie animations (if available)
- Match app brand colors

Show complete onboarding implementation with beautiful UI.
```

### Prompt 7.4: Settings & Profile

```
Create comprehensive settings and profile screens:

1. Settings screen:
   - lib/features/profile/screens/settings_screen.dart
   - Sections:
   
   Account:
   - Edit profile (name, username, avatar)
   - Email (display only)
   - Phone number (optional)
   - Change password
   
   Camera:
   - Photo quality (High/Medium/Low)
   - Grid overlay (on/off)
   - Save to camera roll (on/off)
   - Default filter
   
   Privacy:
   - Private account (on/off)
   - Who can send friend requests
   - Who can see my photos
   - Blocked users list
   
   Notifications:
   - Push notifications (on/off)
   - New photos
   - Friend requests
   - Reactions
   - Comments
   - Daily reminder
   
   Premium:
   - Current plan
   - Upgrade button
   - Manage subscription
   - Restore purchases
   
   Storage:
   - Cache size
   - Clear cache button
   - Delete all local photos (with confirmation)
   
   About:
   - App version
   - Privacy policy
   - Terms of service
   - Help & support
   - Rate app
   - Logout

2. Edit profile screen:
   - lib/features/profile/screens/edit_profile_screen.dart
   - Avatar picker (camera/gallery)
   - Upload to Firebase Storage
   - Edit display name
   - Edit username (check availability)
   - Save button
   - Loading states

3. Change password:
   - Current password
   - New password
   - Confirm password
   - Validation
   - Update in Firebase Auth

4. Blocked users:
   - List of blocked users
   - Unblock button
   - Search blocked users

5. Settings provider:
   - lib/features/profile/providers/settings_provider.dart
   - Load settings from SharedPreferences
   - Update settings
   - Sync critical settings to Firestore

Design:
- iOS Settings app style
- Clear sections
- Toggle switches
- Navigation to sub-screens
- Confirmation dialogs for destructive actions

Show complete settings implementation.
```

### Prompt 7.5: Final Polish & Animations

```
Polish the entire app with animations and improvements:

1. Add animations throughout:
   - Page transitions (slide, fade)
   - List item animations (staggered fade-in)
   - Button press animations (scale down)
   - Loading animations (shimmer effects)
   - Success animations (checkmark, confetti)

2. Micro-interactions:
   - Haptic feedback:
     * Button presses
     * Filter change
     * Photo capture
     * Like/reaction
   - Sound effects (optional):
     * Shutter sound
     * Share sound
     * Notification sound

3. Loading states:
   - Skeleton loaders for:
     * Feed items
     * Gallery
     * Friends list
   - Custom loading indicators
   - Progress bars for uploads

4. Error handling:
   - Beautiful error screens
   - Retry buttons
   - Helpful error messages
   - Illustrations for errors

5. Empty states:
   - No photos in gallery
   - No friends yet
   - No feed items
   - Empty search results
   - Each with custom illustration and CTA

6. Performance optimization:
   - Image caching
   - Lazy loading
   - Pagination
   - Memory management
   - Reduce app size
   - Fast app startup

7. Accessibility:
   - Screen reader support
   - Larger text support
   - High contrast mode
   - Reduced motion option

8. Dark mode support:
   - Create dark theme
   - Use system theme by default
   - Theme toggle in settings
   - Update all screens for dark mode

9. Create animation widgets:
   - lib/shared/widgets/animations/
   - fade_in_animation.dart
   - scale_animation.dart
   - slide_animation.dart
   - shimmer_loading.dart

10. Review and polish:
    - Consistent spacing
    - Consistent colors
    - Consistent fonts
    - Smooth transitions
    - No janky animations
    - Fast and responsive

Show implementation of key animations and polish improvements.
```

---

## 🚀 Phase 8: Testing & Launch

### Prompt 8.1: Testing

```
Create comprehensive test suite:

1. Unit tests:
   - test/unit/
   - Test all services:
     * auth_service_test.dart
     * camera_service_test.dart
     * filter_service_test.dart
     * beauty_service_test.dart
   - Test all repositories
   - Test all providers
   - Test utility functions
   - Target coverage: >80%

2. Widget tests:
   - test/widget/
   - Test all major widgets:
     * login_screen_test.dart
     * camera_screen_test.dart
     * feed_screen_test.dart
     * filter_selector_test.dart
   - Test user interactions
   - Test state changes

3. Integration tests:
   - integration_test/
   - Test complete user flows:
     * app_test.dart (signup → camera → share)
     * auth_flow_test.dart
     * camera_flow_test.dart
     * social_flow_test.dart
   - Test on real device

4. Performance tests:
   - Measure filter application time
   - Measure camera frame rate
   - Measure app startup time
   - Memory usage profiling
   - Network efficiency

Show test examples and testing strategy.
```

### Prompt 8.2: App Store Preparation

```
Prepare for App Store and Play Store launch:

1. App metadata:
   - App name: [Your chosen name]
   - Short description (80 chars)
   - Full description (4000 chars)
   - Keywords
   - Category: Photo & Video
   - Age rating: 12+ (social features)

2. App icon:
   - 1024x1024 for iOS
   - Adaptive icon for Android
   - Design: Camera/filter inspired
   - Follow design guidelines

3. Screenshots:
   - iPhone 6.7" and 6.5" required
   - Android: Phone and tablet
   - Showcase:
     * Camera with filters
     * Feed with photos
     * Widget on home screen
     * Beauty effects
     * Premium features
   - Add text overlays explaining features

4. Preview video:
   - 15-30 seconds
   - Show key features
   - Professional quality
   - Portrait orientation

5. Privacy policy:
   - What data we collect
   - How we use it
   - Third-party services (Firebase, ads)
   - User rights (GDPR)
   - Contact information
   - Host on website

6. Terms of service:
   - Usage rules
   - User content rights
   - Prohibited activities
   - Account termination
   - Liability limitations

7. App Store Connect setup:
   - Create app record
   - Upload build from Xcode
   - Fill in metadata
   - Upload screenshots
   - Set pricing
   - Select countries
   - Submit for review

8. Google Play Console setup:
   - Create app
   - Upload AAB file
   - Fill in store listing
   - Upload screenshots
   - Content rating questionnaire
   - Set pricing & distribution
   - Publish to production

Provide templates for descriptions, privacy policy, and terms of service.
```

---

## 📝 Additional Prompts

### Debugging Prompt

```
I'm encountering [issue description]. The error is:
```
[paste error message]
```

The issue occurs when [steps to reproduce].

Current implementation:
```
[paste relevant code]
```

Please:
1. Identify the root cause
2. Explain why it's happening
3. Provide a fix with explanation
4. Suggest how to prevent similar issues
```

### Optimization Prompt

```
The [feature] is performing slowly. Current metrics:
- [metric 1]: [value]
- [metric 2]: [value]

Target metrics:
- [metric 1]: [target]
- [metric 2]: [target]

Current implementation:
```
[paste code]
```

Please analyze and optimize:
1. Identify bottlenecks
2. Suggest optimization strategies
3. Implement optimizations
4. Explain trade-offs
```

### Refactoring Prompt

```
Please refactor the following code to be more:
- Maintainable
- Testable
- Following best practices
- Following Flutter/Dart conventions

Current code:
```
[paste code]
```

Provide refactored version with explanations of improvements.
```

---

## 🎯 Usage Tips

1. **Copy the whole prompt** including the triple backticks
2. **Paste directly** into Claude Code
3. **Wait for complete response** before asking follow-up
4. **Review the code** before integrating
5. **Test thoroughly** after each implementation
6. **Iterate** if something doesn't work

## 📚 Order of Execution

Use prompts in this order for best results:
1. Phase 1: Project setup & Auth (1.1 → 1.2 → 1.3)
2. Phase 2: Camera (2.1 → 2.2 → 2.3)
3. Phase 3: Filters (3.1 → 3.2 → 3.3)
4. Phase 4: Beauty (4.1 → 4.2 → 4.3)
5. Phase 5: Social (5.1 → 5.2 → 5.3 → 5.4 → 5.5)
6. Phase 6: Widgets (6.1 → 6.2 → 6.3)
7. Phase 7: Premium (7.1 → 7.2 → 7.3 → 7.4 → 7.5)
8. Phase 8: Testing & Launch (8.1 → 8.2)

Good luck! 🚀
