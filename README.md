# RooMatch - College Housing & Roommate Marketplace

A cross-platform mobile app built with React Native and Expo for college students to find rooms and roommates.

## Features

### Phase 1 - Core Functionality

#### Authentication
- Mock .edu email authentication
- Automatic username and college parsing from email
- User verification status display

#### Navigation
- Bottom tab navigation with 5 tabs:
  - **Home**: Unified feed of rooms and roommate profiles
  - **Saved**: User's saved posts with filtering
  - **Add**: Multi-step forms to create posts
  - **Inbox**: Messaging system with conversations
  - **Profile**: User profile and post management

#### Posts & Feed
- **Room Listings**: Price, location, amenities, house rules, availability
- **Roommate Profiles**: Budget range, lifestyle preferences, move-in dates
- **Sponsored & Urgent** post boosting
- **Ad insertion** every 5-6 organic posts
- **Smart ranking**: Sponsored → Urgent → Newest
- **Advanced filtering**: Type, price, college, preferences
- **Search functionality**: Title, location, username

#### Messaging
- Real-time conversation interface
- Message history and unread indicators
- User-to-user messaging for post inquiries

#### User Management
- Profile editing with photos, major, bio
- Post management (edit, delete, archive)
- Saved posts organization
- Settings and preferences

## Tech Stack

- **React Native** with Expo
- **TypeScript** for type safety
- **React Navigation** for routing
- **AsyncStorage** for local persistence
- **Context API** for state management

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the development server:
   ```bash
   npm start
   ```

3. Open in:
   - iOS Simulator
   - Android Emulator  
   - Expo Go app on your device

## Demo Accounts

For testing, use these demo .edu emails:
- `sarah.chen@ucsd.edu` - UCSD student with posts
- `mike.johnson@usc.edu` - USC student  
- `emma.davis@ucla.edu` - UCLA student (unverified)

## Project Structure

```
roomatch_v2/
├── app/                    # Expo Router pages
│   ├── (tabs)/            # Tab navigation screens
│   └── _layout.tsx        # Root layout with providers
├── components/            # Reusable UI components
│   ├── PostCard.tsx       # Post display component
│   ├── AuthScreen.tsx     # Authentication screen
│   └── ui/               # Base UI components
├── contexts/             # React Context providers
│   ├── AuthContext.tsx   # Authentication state
│   └── AppStateContext.tsx # App-wide state
├── data/                 # Mock data
│   └── dummyData.ts      # Sample users, posts, conversations
└── types/               # TypeScript definitions
    └── index.ts         # Core type definitions
```

## Key Features Implemented

✅ Mock .edu email authentication with college parsing  
✅ 5-tab bottom navigation (Home, Saved, Add, Inbox, Profile)  
✅ Feed with post ranking (Sponsored → Urgent → Newest)  
✅ Ad insertion every 5-6 posts  
✅ Advanced filtering and search  
✅ Save/unsave posts functionality  
✅ Multi-step forms for creating room/roommate posts  
✅ Real-time messaging interface  
✅ Profile management and editing  
✅ Post management (edit/delete)  
✅ Trust & verification badges  
✅ Comprehensive dummy data  

## Future Enhancements

- Photo upload and management
- Push notifications
- Real backend integration
- Student ID verification flow
- Payment integration
- Advanced matching algorithms
- In-app video calls

## Development Notes

This is a frontend-only implementation using dummy data. All functionality works locally without requiring a backend service. The app demonstrates the complete user experience and UI/UX flows planned for the full application.# roomatch_v2
