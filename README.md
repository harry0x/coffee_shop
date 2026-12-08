# ☕ Coffee House: Coffee Ordering App

A React Native coffee shop app where users browse coffees and beans, add them to a cart, save favourites, pay and see their order history. Built as a clean, dark-themed mobile UI with persisted local state.

![React Native](https://img.shields.io/badge/React%20Native-0.73-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?logo=typescript&logoColor=white)
![Zustand](https://img.shields.io/badge/State-Zustand-orange)

## ✨ Features

- **Browse**
  - Home screen with coffee list and coffee beans list
  - Category filter and search
  - Details screen with description, sizes and prices
- **Cart and payment**
  - Add to cart with size and price handling
  - Cart total calculation
  - Payments screen with Credit Card and other payment modes
  - Success animation (Lottie) after payment
- **Favourites**
  - Mark and unmark coffees or beans as favourite
- **Order history**
  - Past orders saved on the device
- **Profile**
  - Profile screen with list options
- **Polish**
  - Bottom tab navigation with custom icon font
  - Gradient and blur backgrounds, Lottie animations, splash screen

## 🛠 Tech Stack

| Part | Used |
|---|---|
| Framework | React Native 0.73, React 18 |
| Language | TypeScript |
| Navigation | React Navigation (native stack + bottom tabs) |
| State | Zustand with persist middleware, Immer |
| Storage | AsyncStorage |
| UI | react-native-linear-gradient, @react-native-community/blur, Lottie, vector icons |
| Splash | react-native-bootsplash |

## 📁 Project Structure

```
coffee_shop/
├── App.tsx
├── src/
│   ├── components/   # cards, header, payment widgets, icons
│   ├── data/         # CoffeeData.ts, BeansData.ts
│   ├── navigators/   # TabNavigator.tsx
│   ├── screens/      # Home, Details, Cart, Favorite, OrderHistory, Payment, Profile
│   ├── store/        # Zustand store
│   ├── theme/        # colors, spacing, fonts
│   ├── lottie/       # animations
│   └── assets/       # images and fonts
├── android/
└── ios/
```

## 🚀 Run Locally

Requires Node 18+ and a React Native environment (Android Studio / Xcode).

```bash
npm install

# iOS only
cd ios && pod install && cd ..

npm start
npm run android
npm run ios
```

App id (Android): `com.coffe_shop`

## 👤 Developer

**Hari Krishan** ([@harry0x](https://github.com/harry0x)), Full-Stack Developer
