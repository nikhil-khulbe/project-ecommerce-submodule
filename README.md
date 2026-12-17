<div align="center">

# 🛒 SwiftCart

**A mobile e-commerce app built with React Native, inspired by Flipkart.**

![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Zustand](https://img.shields.io/badge/State-Zustand-433E38?style=flat-square)
![React Navigation](https://img.shields.io/badge/React_Navigation-6B52AE?style=flat-square&logo=react&logoColor=white)
![Platform](https://img.shields.io/badge/Android_%7C_iOS-3DDC84?style=flat-square&logo=android&logoColor=white)

</div>

---

## 📌 Project Description

**SwiftCart** is a cross-platform shopping app for Android and iOS. Users can sign up and log in, browse a product catalogue, open a product page, mark favourites, add items to a cart and place an order, with a smooth, animated interface and a choice of theme and language.

**Core objectives**

- Build a complete shopping flow on mobile: browse, view details, favourite, add to cart, order.
- Handle authentication properly with Firebase Authentication and secure on-device token storage.
- Keep the code organised: screens, navigators, global stores and context providers in separate folders.

## ✨ Key Features

- 🔐 **Authentication:** sign-up and login screens backed by Firebase Authentication, with the session token kept in the device keychain.
- 🛍️ **Product listing:** a responsive home screen that loads products from a public product API and renders them in a scrollable list.
- 🔎 **Single-product page:** a details screen for each product with add-to-cart.
- ❤️ **Favourites:** save products to a dedicated favourites screen.
- 🧺 **Cart and order placement:** cart state managed with Zustand, plus an animated empty-cart state (Lottie).
- 🎨 **Theme and language:** theme and language context providers, with a settings screen to change them.
- 👤 **Profile screen** and drawer plus bottom-tab navigation.
- ✅ **Form validation** on auth forms with React Hook Form and Yup.

## 🛠️ Tech Stack

| Area | Technology |
|---|---|
| Framework | React Native (React Native CLI), TypeScript |
| Navigation | React Navigation (native stack, bottom tabs, drawer) |
| State management | Zustand stores, React Context (theme, language) |
| Authentication | Firebase Authentication (React Native Firebase) |
| Secure storage | react-native-keychain, AsyncStorage |
| Forms and validation | React Hook Form, Yup |
| UI and animation | Lottie, Reanimated, Gesture Handler, Vector Icons |
| Testing and quality | Jest, ESLint, Prettier |

## 📁 Project Structure

```text
src/
├── App.tsx            # App entry, providers
├── Context/           # Theme and language context
├── Navigator/         # Stack and tab navigators
├── Store/             # Zustand stores (cart, auth token)
└── screens/           # Home, Details, Cart, Favorite, Login, SignUp, Profile, Setting
```

## ⚙️ Setup and Installation

### Prerequisites

- Node.js (LTS) and npm
- Android Studio with an Android emulator or a physical device (for Android)
- Xcode and CocoaPods (for iOS, macOS only)
- A Firebase project with Authentication enabled
- The standard [React Native environment setup](https://reactnative.dev/docs/set-up-your-development-environment)

### Steps

1. **Clone the repository and switch to the default branch**

   ```bash
   git clone https://github.com/nikhil-khulbe/project-ecommerce-submodule.git
   cd project-ecommerce-submodule
   git checkout nikhil
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Configure Firebase**

   Create a Firebase project, add an Android app with the package name com.projectecommerce, enable the sign-in method used by the app in **Authentication**, and place your own google-services.json in android/app/.

4. **Start Metro**

   ```bash
   npm start
   ```

5. **Run the app**

   ```bash
   # Android
   npm run android

   # iOS (macOS only)
   bundle install
   cd ios && bundle exec pod install && cd ..
   npm run ios
   ```

### Useful scripts

| Command | What it does |
|---|---|
| npm start | Starts the Metro bundler |
| npm run android | Builds and runs the app on Android |
| npm run ios | Builds and runs the app on iOS |
| npm test | Runs the Jest tests |
| npm run lint | Lints the project with ESLint |

## 🖼️ Demo

SwiftCart is a mobile app, so there is no hosted web demo. Run it locally with the steps above. The full-stack projects on my profile have live demos: [FieldRun](https://github.com/nikhil-khulbe/field-run), [Shipment Tracker](https://github.com/nikhil-khulbe/shipment-tracker) and [Fixo](https://github.com/nikhil-khulbe/service-booking).

## 🚧 Possible Improvements

- Connect the cart to a real order backend with payments.
- Add search, filters and sorting on the product list.
- Add more automated tests for the stores and screens.

## 👤 Author

**Nikhil Khulbe**, Full-Stack Developer (React Native and Node.js)

[![GitHub](https://img.shields.io/badge/GitHub-nikhil--khulbe-181717?style=flat-square&logo=github)](https://github.com/nikhil-khulbe) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nikhil-khulbe-a461b5282/)
