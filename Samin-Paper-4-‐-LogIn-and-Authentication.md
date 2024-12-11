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

## 1. We first create a React Native project using the command:

```bash
npx create-expo-app [name] -t expo-template-blank-typescript

This creates a blank expo app with typescript. npx runs the tool without globally installing it, ensuring you use the latest version. 



