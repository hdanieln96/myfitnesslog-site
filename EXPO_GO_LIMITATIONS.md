# Expo Go Limitations & Future Dev Build Upgrades

This document tracks features and libraries that were adjusted for Expo Go compatibility. When transitioning to a development build (`eas build`), these can be upgraded for better performance.

## Current Workarounds

### 1. Database: expo-sqlite instead of WatermelonDB

**What we changed:**
- Using `expo-sqlite` (synchronous API) instead of `@nozbe/watermelondb`
- Created custom repository layer in `src/repositories/local/LocalWorkoutRepository.ts`
- Database setup in `src/database/sqlite.ts`

**Why:**
WatermelonDB requires native modules (JSI) that aren't available in Expo Go.

**To upgrade (dev build):**
1. Install WatermelonDB: `npx expo install @nozbe/watermelondb`
2. Enable JSI in `src/database/index.ts`: `jsi: true`
3. Update repository to use WatermelonDB models and queries
4. Benefits: Lazy loading, optimized queries, built-in sync primitives

**When to upgrade:**
- 1,000+ workout records causing performance issues
- Adding cloud sync (Phase 2)
- Need offline-first sync capabilities

---

## Future Features Requiring Dev Build

### Planned (Not Yet Implemented)

| Feature | Library | Why Dev Build Needed |
|---------|---------|---------------------|
| Background sync | `expo-background-fetch` | Native background tasks |
| Push notifications | `expo-notifications` | Works in Expo Go, but limited |
| Biometric auth | `expo-local-authentication` | Works in Expo Go |
| Haptic feedback | `expo-haptics` | Works in Expo Go |
| Health integration | `react-native-health` | Requires native module |

---

## How to Create a Development Build

When ready to upgrade:

```bash
# Install EAS CLI
npm install -g eas-cli

# Login to Expo
eas login

# Configure build
eas build:configure

# Create development build for iOS simulator
eas build --profile development --platform ios

# Create development build for physical device
eas build --profile development-simulator --platform ios

# For Android
eas build --profile development --platform android
```

Then install the custom build on your device instead of using Expo Go.

---

## Migration Checklist

When switching to dev build:

- [ ] Re-enable WatermelonDB with JSI (`jsi: true`)
- [ ] Update `LocalWorkoutRepository.ts` to use WatermelonDB models
- [ ] Test data migration from expo-sqlite to WatermelonDB
- [ ] Enable any blocked native features
- [ ] Update this document

---

*Last updated: Initial MVP (expo-sqlite)*
