# Introduction
Accurate and timely monitoring of glucose is very much essential for the proper management of diabetes. Using real-time data has redefined diabetes care with CGM systems, hence enabling users to be proactive in their health management. We are able to seamlessly communicate between the device and the app to send and receive information in real time.
The below represents my implementation of the login system-a pretty important part in any application that deals with private user data. This system, based on Firebase Authentication, will help users log in securely to receive personalized glucose monitoring data. The introduction here outlines the importance of secure authentication in health applications and provides an overview approach to how this might look within our project.
# OBJECTIVES OF THE LOG IN SYSTEM
# Objectives of the Login System

The login system for our glucose monitoring app plays an important role in ensuring that users can securely and personally access their health information. This system gives the user an opportunity to create an account or log in if they already have an account by using Firebase Authentication. 

## Objectives

### 1. Secure Access to User Data:

- Protect sensitive health information by ensuring only authenticated users can access their data.
- Leveraging Firebase's strong authentication to block unauthorized access.

### 2. Personal Tracking and Visualization
- Link each user account with the user's particular glucose monitoring information to display personalized insights on health.
- Allow the user to retrieve and manage their information every time they log in.

### 3. User-Friendly Account Management
- Ease into creating and logging into an account using Firebase's email/password authentication.
- Improve the user experience in login and sign-up with clear feedback.

### 4. Scalable and Reliable Authentication
- Leverage Firebase's scalable infrastructure to handle user authentication reliably, even as the app grows in its user base.
- Ensure the login system works seamlessly with other features of the app, including real-time glucose data updates.

This login system will create a safe, smooth, and comfortable entry point for all users into their personalized glucose monitoring experience.

# Tools and Technologies Used 
To develop the login system for the app I used a wide variety of tools needed to develop an authentication system for an app . The tools were selected for their scalability, security features, and ease of integration to provide a seamless experience for the users. Each one played an important role in combining the functionality of the app: from building the app to handling user authentication. Below is a summary of the key tools and how they contributed toward the project.

**React Native:**
React Native is the framework used to build the mobile app. It allowed me to create a cross-platform application that works on both Android and iOS devices with a single codebase. This ensured the app’s accessibility to a wider audience while maintaining high performance.

**Expo:**
One can use react native without a framework. However it is recommended that most developers benefit from using a React Native Framework like Expo. Expo provides features like file-based routing, high-quality universal libraries, and the ability to write plugins that modify native code without having to manage native files.

**Expo CLI:**
Expo CLI was used to simplify the setup, testing, and deployment process. It enabled me to quickly initialize the React Native app and focus on the core functionality without worrying about complex configurations.

**React Navigation:**
To handle navigation between screens such as login, signup, and the main dashboard, I used React Navigation. It provided smooth transitions between views and ensured that users could easily navigate through the app.

**TS/.tsx**
TypeScript was used alongside React Native to create strongly-typed components (.tsx files). This ensured that properties and states were explicitly defined, reducing potential bugs and making it easier to scale the app in the future. Also gives us better type safety.

**Firebase**
Firebase is a platform developed by Google that provides a suite of tools for building, managing, and scaling applications. For this project, we used Firebase Authentication to implement the login system in our app. It allowed us to securely handle user account creation and login processes using email and password authentication. Firebase simplifies backend functionality by managing user authentication, ensuring secure storage of credentials, and providing real-time authentication state updates. Its ease of integration with React Native made it the ideal choice for this feature, enabling us to create a robust and scalable authentication system for our app.

# Implementation

At first, we set up a new React Native project with the following steps:

### 1. We first create a React Native project using the command:

```
npx create-expo-app [name] -t expo-template-blank-typescript

```
This creates a blank expo app with typescript. npx runs the tool without globally installing it, ensuring you use the latest version. 

### 2. Then we need to install firebase in order to implement authentication for the login system:
```
npx expo install firebase
```
**expo install:**
This is an Expo-specific command for installing dependencies.It automatically selects compatible versions of the library (in this case, Firebase) to work seamlessly with your project's Expo SDK version.

**Firebase:** 
Refers to the Firebase JavaScript SDK. This library allows you to connect your app to Firebase's backend services.

### 3. We need to install the firebase dependencies that will allow us work with firebase and navigate our pages from log in to some other page
```
npm install @react-navigation/native @react-navigation/native-stack
```
The command installs the core navigation library and the stack navigator module for React Native applications. These libraries allow one to implement stack-based navigation that enables smooth transitions between screens, such as the login, signup, and main application interface. In a login system, the structure would ensure that users remain on-screen, either unauthenticated on the login screen, routing them to the main interface upon login. Structuring screens in a stack, this system of navigation provides intuition to the flow that might enable users to move across different screens seamlessly while maintaining flow logically and an intuitive, user-friendly app experience.
Then we run this command ,
```
npx expo install react-native-screens react-native-safe area-context
```
The command installs the two dependencies that are basically required by React Navigation to work as expected in a React Native app. The library react-native-screens improves performance, using native views for navigation, hence reducing memory usage and smoothing transitions between screens. The react-native-safe-area-context library will make sure the app content respects safe areas on the device by not overlapping the status bar, navigation bar, or screen notches. These libraries are very important in making a smooth and articulate-looking navigation system, let alone in the login system, where screens like login, signup, and the main interface need to portray properly on different devices, thus providing a smooth experience for the user.

### 4. Create Firebase project:
In order  to use firebase services we need to create an account with firebase and create a project with firebase on the firebase website. In my case I named the project app2. We can create a project depending on what platform one might use. So, for the login system I did it for the web as it is both android and ios compatible.

![Screenshot 2024-12-11 010802](https://github.com/user-attachments/assets/3ca6ccd6-5786-4e09-b6f5-b3f0694daf12)
