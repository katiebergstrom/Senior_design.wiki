# Introduction
Accurate and timely glucose monitoring is essential for effective diabetes management. Continuous Glucose Monitoring (CGM) systems have transformed diabetes care by utilizing real-time data, enabling users to take proactive control of their health. However, for such systems to be secure, user-specific, and reliable, personalized accounts are critical. A secure login system forms the backbone of this personalization, ensuring that each user can access their data privately and accurately.

This document introduces the implementation of a secure login system, a very important feature for applications handling sensitive health information. This system, based on Firebase Authentication, will help users log in securely to receive personalized glucose monitoring data. The introduction here outlines the importance of secure authentication in health applications and provides an overview approach to how this might look within our project.

# Objectives of the Login System

The login system for our glucose monitoring app plays an important role in ensuring that users can securely and personally access their health information. This system gives the user an opportunity to create an account or log in if they already have an account by using Firebase Authentication. 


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
To develop the login system for the app, there are a wide variety of tools that are needed. The tools were selected for their scalability, security features, and ease of integration to provide a seamless experience for the users. Each one played an important role in combining the functionality of the app: from building the app to handling user authentication. Below is a summary of the key tools and how they contributed toward the project.

**React Native:**
React Native is the framework used to build the mobile app. It allows one to create a cross-platform application that works on both Android and iOS devices with a single codebase. This ensured the app’s accessibility to a wider audience while maintaining high performance.

**Expo:**
One can use react native without a framework. However it is recommended that most developers benefit from using a React Native Framework like Expo. Expo provides features like file-based routing, high-quality universal libraries, and the ability to write plugins that modify native code without having to manage native files.

**Expo CLI:**
Expo CLI was used to simplify the setup, testing, and deployment process. It enables one to quickly initialize the React Native app and focus on the core functionality without worrying about complex configurations.

**React Navigation:**
To handle navigation between screens such as login, signup, and the main dashboard, React Navigation was used. It provided smooth transitions between views and ensured that users could easily navigate through the app.

**TS/.tsx:**
TypeScript was used alongside React Native to create strongly-typed components (.tsx files). This ensured that properties and states were explicitly defined, reducing potential bugs and making it easier to scale the app in the future. Also gives us better type safety.

**Firebase:**
Firebase is a platform developed by Google that provides a suite of tools for building, managing, and scaling applications. For this project, we used Firebase Authentication to implement the login system in our app. It allowed us to securely handle user account creation and login processes using email and password authentication. Firebase simplifies backend functionality by managing user authentication, ensuring secure storage of credentials, and providing real-time authentication state updates. Its ease of integration with React Native made it the ideal choice for this feature, enabling us to create a robust and scalable authentication system for our app.

# Implementation

At first, setting up a new React Native project is necessary. The steps are as follows:

### 1. First create a React Native project using the command:

```
npx create-expo-app [name] -t expo-template-blank-typescript

```
This creates a blank expo app with typescript. npx runs the tool without globally installing it, ensuring the latest version. 

### 2. Then install firebase in order to implement authentication for the login system:
```
npx expo install firebase
```
**expo install:**
This is an Expo-specific command for installing dependencies. It automatically selects compatible versions of the library (in this case, Firebase) to work seamlessly with the project's Expo SDK version.

**Firebase:** 
Refers to the Firebase JavaScript SDK. This library allows one to connect the app to Firebase's backend services.

### 3. Next, install the firebase dependencies that will allow to work with firebase and navigate the pages from log in to some other page
```
npm install @react-navigation/native @react-navigation/native-stack
```
The command installs the core navigation library and the stack navigator module for React Native applications. These libraries allow one to implement stack-based navigation that enables smooth transitions between screens, such as the login, signup, and main application interface. In a login system, the structure would ensure that users remain on-screen, either unauthenticated on the login screen, routing them to the main interface upon login. Structuring screens in a stack, this system of navigation provides intuition to the flow that might enable users to move across different screens seamlessly while maintaining flow logically and an intuitive, user-friendly app experience.
Then, run the following command ,
```
npx expo install react-native-screens react-native-safe area-context
```
The command installs the two dependencies that are basically required by React Navigation to work as expected in a React Native app. The library react-native-screens improves performance, using native views for navigation, hence reducing memory usage and smoothing transitions between screens. The react-native-safe-area-context library will make sure the app content respects safe areas on the device by not overlapping the status bar, navigation bar, or screen notches. These libraries are very important in making a smooth and articulate-looking navigation system, let alone in the login system, where screens like login, signup, and the main interface need to portray properly on different devices, thus providing a smooth experience for the user.

### 4. Create Firebase project:
In order  to use firebase services, creating a firebase account and making a project with firebase on the firebase website is necessary. In my case I named the project app2. We can create a project depending on what platform one might use. So, for the login system I did it for the web as it is both android and ios compatible.

![Screenshot 2024-12-11 010802](https://github.com/user-attachments/assets/3ca6ccd6-5786-4e09-b6f5-b3f0694daf12)

### 5.Firebase Config:
![Screenshot 2024-12-11 011138](https://github.com/user-attachments/assets/92acf188-88e6-4235-834c-f88440fdca61)


This configuration is provided by Firebase to initialize and connect the application to the specific Firebase project created in the Firebase console. It establishes a link between the app and Firebase's backend services (such as Authentication, Firestore, Realtime Database, or Cloud Storage) by using the project-specific credentials provided in the firebaseConfig object. Without this setup, the cannot use any Firebase features because it wouldn't know which Firebase project to interact with.

* **Firebase Config:**  
  * The code initializes Firebase in the app using the `initializeApp` function from the `firebase/app` package.  
  * Firebase Configuration Object (`firebaseConfig`):  
  * This object contains the unique credentials and identifiers for the Firebase project:  
    * `apiKey`: The API key for the Firebase project, used to authenticate requests.  
    * `authDomain`: The domain for Firebase Authentication, enabling login and other authentication services.  
    * `projectId`: A unique identifier for the Firebase project.  
    * `storageBucket`: Specifies the URL of the Firebase Storage bucket, used for storing files.  
    * `messagingSenderId`: Identifies the sender for Firebase Cloud Messaging.  
    * `appId`: A unique identifier for the specific app in the Firebase ecosystem.

This snippet should be included in the project (typically in a file like `FirebaseConfig.ts`) to initialize Firebase and enable its features, such as Authentication, Firestore, or Realtime Database etc.

### 6. Creating login screen:

Now that everything is initialized and ready. Create the login page, which users will use to log into the app.
```
`import { View, TextInput, StyleSheet, ActivityIndicator, Button, KeyboardAvoidingView, Text, TouchableOpacity } from 'react-native';`

`import React, { useState } from 'react';`

`import { FIREBASE_AUTH } from '../../FirebaseConfig';`

`import { createUserWithEmailAndPassword, signInWithEmailAndPassword } from 'firebase/auth';`

`const Login = () => {`

   `const [email, setEmail] = useState('');`

   `const [password, setPassword] = useState('');`

   `const [loading, setLoading] = useState(false);`

   `const auth = FIREBASE_AUTH;`

   `const signIn = async () => {`

       `setLoading(true);`

       `try {`

           `const response = await signInWithEmailAndPassword(auth, email, password);`

           `console.log(response);`

       `} catch (error:any) {`

           `console.log(error);`

           `alert('Sign in failed: ' + error.message);`

       `} finally {`

           `setLoading(false);`

       `}`

   `};`

   `const signUp = async () => {`

       `setLoading(true);`

       `try {`

           `const response = await createUserWithEmailAndPassword(auth, email, password);`

           `console.log(response);`

           `alert('Check your emails');`

       `} catch (error:any) {`

           `console.log(error);`

           `alert('Sign up failed: ' + error.message);`

       `} finally {`

           `setLoading(false);`

       `}`

   `};`
```
Since, dependencies using firebase auth has been installed. This allows the usage of them in the login screen. This code defines a *Login* component in React Native, which provides functionality for users to log in or sign up using Firebase Authentication. It uses state variables to manage user input (email and password) and loading status during authentication. The *signIn* function handles user login by calling Firebase's *signInWithEmailAndPassword* method, while the *signUp* function registers new users using *createUserWithEmailAndPassword*. Both functions manage errors by displaying alerts if the process fails, ensuring feedback is provided to the user. The component's user interface consists of *TextInput* fields for email and password, buttons to trigger login or sign-up actions, and a loading spinner displayed during authentication. Overall, this component integrates Firebase Authentication with a user-friendly UI to enable secure login and registration. This code allows us to create the login page the user can sign in or sign up.

![Screenshot 2024-12-11 011539](https://github.com/user-attachments/assets/54768ca3-66b2-4589-818a-bb6112eed190)


### 7.Creating Auxiliary Screens

It seems logical to create some pages that the user can see after logging in. Most apps will have users route to a different page after logging in or inside the app. In this case, it is supposed to be a page where the user can enter their information such as height, weight etc. But, for now, just make do with some dummy pages to make sure that the login system is actually working. So, create an arbritary dummy page called List.tsx. There isn’t much to see on it. Just the idea is to show that we can route to different pages after logging in. 

**List.tsx:**
```
`import { View, Text, TouchableOpacity, StyleSheet } from 'react-native';`

`import React from 'react';`

`import { NavigationProp } from '@react-navigation/native';`

`import { FIREBASE_AUTH } from '../../FirebaseConfig';`

`interface RouterProps {`

   `navigation: NavigationProp<any, any>;`

`}`

`const List = ({ navigation }: RouterProps) => {`

   `const handleLogout = () => {`

       `FIREBASE_AUTH.signOut();`

   `};`

   `return (`

       `<View style={styles.container}>`

           `<Text style={styles.title}>Welcome! You are logged in.</Text>`

          `<TouchableOpacity style={styles.button} onPress={() => navigation.navigate('details')}>`

               `<Text style={styles.buttonText}>Open Details</Text>`

           `</TouchableOpacity>`

           `<TouchableOpacity style={[styles.button, styles.logoutButton]} onPress={handleLogout}>`

               `<Text style={styles.logoutButtonText}>Logout</Text>`

           `</TouchableOpacity>`

       `</View>`

   `);`

`};`

`export default List;`
```
The List component in React Native serves as a screen for logged-in users, providing navigation to a "details" screen and a logout option. It uses the navigation prop from React Navigation to allow the user to navigate to the "details" screen by pressing the "Open Details" button. The logout functionality is implemented through the handleLogout function, which calls FIREBASE\_AUTH.signOut() to log the user out via Firebase Authentication. Once the user logs out, the authentication state changes, and the app's `onAuthStateChanged` listener redirects them back to the login screen. The UI includes a welcome message and two buttons styled with TouchableOpacity one for navigating to the "details" screen and another for logging out. This component is an essential part of the authenticated section of the app, enabling navigation and session management for the user.

![Screenshot 2024-12-11 011728](https://github.com/user-attachments/assets/e0a3ffb4-afcd-4279-9027-efe165965666)

### 8. Routing navigation using App.tsx
After creating the login page, routing the login page to some other page is necessary. So, after logging in the user should move to a different screen. In order to do that, there needs to be something to handle navigation of the app. Which can be done in App.tsx. This is the routing center of our app. How the user goes from one page to another is being handled here.
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';

```
import Login from './app/screens/Login';
import List from './app/screens/List';
import Details from './app/screens/Details';
import { useEffect, useState } from 'react';
import { onAuthStateChanged, User } from 'firebase/auth';
import { FIREBASE_AUTH } from './FirebaseConfig';
console.log(Login);


const Stack= createNativeStackNavigator();


const InsideStack = createNativeStackNavigator();
function InsideLayout()
{
 return(
   <InsideStack.Navigator>
     <InsideStack.Screen name="My todos" component={List}/>
     <InsideStack.Screen name="details" component={Details}/>
   </InsideStack.Navigator>
 )
}
export default function App() {
 const [user,setUser]= useState<User | null >(null);


 useEffect(() => {
   const unsubscribe = onAuthStateChanged(FIREBASE_AUTH, (user) => {
     console.log('user', user);
     setUser(user); // Update the state with the current user
   });
}, []);
 return (
  <NavigationContainer>
   <Stack.Navigator
     initialRouteName='Login'>
       {user ?
         <Stack.Screen
         name='Inside'
         component ={InsideLayout}
         options={{headerShown: false}}/>
       :
         <Stack.Screen
           name='Login'
           component ={Login}
           options={{headerShown: false}}/>
       }
   </Stack.Navigator>
  </NavigationContainer>
 );
};
```
This code manages the app's navigation and user authentication flow, combining React Navigation and Firebase Authentication to create a dynamic and user-friendly structure. The InsideStack is a secondary navigation stack created using createNativeStackNavigator, and it is used to handle navigation between screens in the authenticated part of the app, such as the "My todos" (List) screen and the "details" (Details) screen. This stack allows users to move seamlessly between these screens once they have logged in. The onAuthStateChanged function, provided by Firebase Authentication, listens for changes in the user's authentication state, such as logging in or out. It updates the user state with the current user's information or sets it to null if no user is logged in. This mechanism ensures that the app dynamically adjusts its navigation structure: if a user is authenticated, they are shown the InsideLayout, while unauthenticated users remain on the Login screen. The NavigationContainer serves as the root container for React Navigation, enabling navigation functionality throughout the app. This setup ensures that the app presents the appropriate screens based on the user's authentication status, providing both a secure and intuitive experience.

# Authentication by Firebase
Now that the app is working and everything is set up. One should be able to log in just like any other login system and go into the app. Now one might wonder how this is happening? What exactly is firebase doing that allows one to securely create an account and log in. How is the authentication happening behind the scenes? Well, there is a great answer to that.

Firebase handles user authentication and account management by providing a secure backend service that ensures user data is protected during creation, storage, and access. When a user signs up using `createUserWithEmailAndPassword`, their email and password are transmitted securely over HTTPS to Firebase, which validates the input and hashes the password using an industry-standard algorithm like bcrypt. This hashing ensures that even if the database were compromised, raw passwords remain inaccessible. Firebase also generates a unique identifier (UID) for each user, which is used to associate the user with other data in Firebase services like Firestore or Realtime Database. Similarly, when users log in using `signInWithEmailAndPassword`, Firebase securely verifies their credentials, and if correct, issues a signed and encrypted ID token. This token acts as proof of authentication, allowing the app to recognize and verify the user throughout their session. Additionally, Firebase updates the user's metadata, such as their last sign-in time, which is visible in the Firebase console.

Firebase also manages the user’s authentication state through features like the `onAuthStateChanged` listener, which tracks whether the user is logged in or logged out and adjusts the app’s interface accordingly. For instance, logged-in users can be directed to the main app interface, while unauthenticated users remain on the login screen. The authentication state is securely persisted across sessions using mechanisms like token encryption and secure storage, ensuring users do not need to log in repeatedly. Firebase synchronizes this information with its backend, which is reflected in the Authentication section of the Firebase console, showing user emails, UIDs, creation dates, and last sign-in times. This data is encrypted at rest and in transit, providing additional layers of security. Furthermore, access to the Firebase console is restricted to authorized administrators, ensuring that only those with the correct permissions can view or manage user accounts. With these robust features, Firebase provides a reliable and secure system for handling authentication and protecting user data.

![Screenshot 2024-12-11 012009](https://github.com/user-attachments/assets/b8b069a7-ec59-47af-bfb8-9c3f73db6854)
Once someone creates an account in the app, it shows up on the firebase backend. The user information displayed in the Firebase Authentication console, such as email, creation date, last sign-in date, and unique user ID (UID), is securely stored in Firebase’s **Authentication backend**, which is part of Google Cloud’s managed infrastructure. Firebase saves this data in an encrypted database, ensuring passwords are hashed using secure algorithms like bcrypt and that all data is encrypted at rest and transmitted over HTTPS to prevent interception. This backend also tracks metadata, such as the user’s authentication method and activity history, which is synced in real-time with the Firebase console for administrative management. Only authorized administrators can access and manage this data via the console, where they can perform actions such as resetting passwords, deleting users, or adding new accounts. By relying on Firebase’s backend, developers offload the complexity of managing and securing authentication data while leveraging Google's robust cloud security measures.

# Security

Now that we have that figured out and know how firebase works. How about security? Is it secure? Is it doing some shady stuff in the back and saving one’s information? How secure is firebase authentication? Those are valid questions, but there is a reason it is so widely used. Firebase handles security through a combination of encryption, authentication, access control, and secure infrastructure. All data transmitted between the client and Firebase servers is encrypted using HTTPS, protecting it from interception during transit. Passwords are securely hashed using algorithms like bcrypt before being stored, ensuring that even if the database is compromised, raw passwords remain protected. Firebase issues short-lived, signed, and encrypted authentication tokens, which verify the user’s identity and prevent tampering. Access to Firebase services such as Firestore and Realtime Database is controlled through security rules that allow developers to restrict data access based on authentication status or user roles. Additionally, Firebase supports advanced features like multi-factor authentication (MFA) to enhance account security. The platform is hosted on Google Cloud, leveraging Google’s global infrastructure and stringent security practices, including automated threat detection and compliance with international security standards, ensuring the safety of user data and app functionality.

# Pitfalls

While Firebase provides robust security features, there are some potential pitfalls that developers should be aware of:

1. Misconfigured Security Rules:  
   * Firebase allows developers to define security rules for Firestore, Realtime Database, and Cloud Storage. However, improper configuration (e.g., setting overly permissive rules like allow read, write: true) can expose sensitive data to unauthorized users.  
2. Token Mismanagement:  
   * Firebase issues authentication tokens to manage user sessions. If tokens are improperly stored on the client-side, such as in unsecured local storage, they can be vulnerable to theft or misuse.  
3. Dependency on Developer Practices:  
   * While Firebase provides secure defaults, poor development practices, such as hardcoding API keys or leaving debugging logs in production, can lead to security vulnerabilities.  
4. Lack of Two-Factor Authentication (2FA) for All Apps:  
   * Multi-factor authentication (MFA) is available for Firebase Authentication, but it must be explicitly implemented. Without it, accounts relying solely on email and password are more vulnerable to phishing or credential-stuffing attacks.  
5. Email and Password Authentication Limitations:  
   * If password policies are not enforced (e.g., requiring strong passwords), users might choose weak passwords, increasing the likelihood of brute force attacks.  
6. Cross-Origin Resource Sharing (CORS) Issues:  
   * If Firebase functions or APIs are not configured correctly for CORS, attackers could exploit vulnerabilities in web apps, such as exposing sensitive data to malicious origins.  
7. Scalability Challenges with Security Rules:  
   * Complex security rules can become difficult to manage and test as an app scales, potentially leading to accidental misconfigurations.  
8. Reliance on Firebase Services:  
   * While Firebase is secure, it is a third-party service. If the account managing Firebase credentials is compromised, the entire app’s backend could be at risk.  
9. Client-Side Validation Only:  
   * If developers rely solely on client-side validation for inputs without server-side checks, attackers could bypass validation and send malicious requests directly to Firebase.

### How to Mitigate These Pitfalls

* Regularly review and test security rules.  
* Store authentication tokens securely, such as using Secure Storage.  
* Implement strong password policies and enable multi-factor authentication (MFA).  
* Avoid hardcoding sensitive information and use environment variables instead.  
* Configure CORS settings properly and restrict API access to trusted origins.  
* Perform regular audits and penetration testing to identify vulnerabilities.

# Future Expandability

Now that the app works and it is evident how secure it is through firebase. For the purpose of the senior design project reusing components of the log in system will be crucial. The team members need to be able to implement the login system themselves if they need to and then route their own pages after. The login system, albeit simple, can be sometimes tricky to implement if one does't have knowledge of how the app.tsx works. The existing login system is designed to be modular and easy to expand, allowing developers to repurpose the structure for future use cases. The navigation logic in *`App.tsx`* is central to this flexibility, as it uses React Navigation to manage routes dynamically based on the user's authentication state. Specifically, the *`Stack.Navigator` in `App.tsx`* defines the flow of screens, such as directing users to the `Login` screen when unauthenticated and to the *`InsideLayout`* when authenticated. To replace the "List" page with a user information page, developers can modify the *`InsideLayout`* function by swapping the *`List`* component with a user information component. For instance, they can replace *`<InsideStack.Screen name="My todos" component={List} />`* with *`<InsideStack.Screen name="User Info" component={UserInfo} />`.* This approach makes it easy to route users to any new page by simply adding or modifying the *`Stack.Screen`* definitions in *`App.tsx`*, ensuring seamless integration of new features while maintaining the core authentication flow.

# Future Improvements

Currently the login system works fine. It works how a login system is expected to work. But, it is quite simple. In order to be a production grade product, there are some improvements that can be done, which are geared toward user friendliness. Such as, being able to recover passwords if someone forgets it, or if someone prefers to use a different service to log in other than email. These are things that are quite common nowadays. Adding support for third-party logins through providers like Google, Microsoft, or Facebook would be an excellent future improvement to the existing login system. This feature, known as **social authentication**, allows users to log in using accounts they already have with these platforms, making the process faster and more convenient. Firebase makes it straightforward to integrate these options by supporting OAuth-based authentication for major providers. To implement this, developers would need to enable the desired provider in the Firebase Authentication console, configure the client ID and secret provided by the third-party platform, and update the app to include additional buttons on the login screen (e.g., "Sign in with Google"). These buttons would trigger Firebase's OAuth flow, securely authenticating the user and retrieving their credentials. Incorporating social logins not only enhances the user experience by reducing friction during sign-up but also broadens accessibility, as users are more likely to log in if they don’t need to create a new account. This improvement would make the system more versatile and appealing for a wider audience.  

# Sources:  
1. [https://firebase.google.com/docs/auth](https://firebase.google.com/docs/auth)

2. [https://firebase.google.com/docs/firestore/security/get-started](https://firebase.google.com/docs/firestore/security/get-started)

3. [https://cloud.google.com/security/](https://cloud.google.com/security/)

4. [https://rnfirebase.io/](https://rnfirebase.io/)

5. [https://owasp.org/API-Security/editions/2023/en/0x11-t10/](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)

