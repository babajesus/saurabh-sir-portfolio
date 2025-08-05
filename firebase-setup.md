# Firebase Setup Guide for Blog Authentication

## Step 1: Create a Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Create a project" or "Add project"
3. Enter your project name (e.g., "saurabh-blog")
4. Choose whether to enable Google Analytics (optional)
5. Click "Create project"

## Step 2: Enable Authentication

1. In your Firebase project, go to "Authentication" in the left sidebar
2. Click "Get started"
3. Go to the "Sign-in method" tab
4. Enable the following providers:
   - **Google**: Click "Enable" and configure with your Google Cloud project
   - **Email/Password**: Click "Enable" to allow email/password sign-in

## Step 3: Get Firebase Configuration

1. In your Firebase project, click the gear icon (⚙️) next to "Project Overview"
2. Select "Project settings"
3. Scroll down to "Your apps" section
4. Click the web icon (</>)
5. Register your app with a nickname (e.g., "Saurabh Blog")
6. Copy the firebaseConfig object

## Step 4: Update the Blog Page

Replace the placeholder configuration in `blog.html` with your actual Firebase config:

```javascript
const firebaseConfig = {
    apiKey: "your-actual-api-key",
    authDomain: "your-project.firebaseapp.com",
    projectId: "your-project-id",
    storageBucket: "your-project.appspot.com",
    messagingSenderId: "your-sender-id",
    appId: "your-app-id"
};
```

## Step 5: Configure Google Sign-In (Optional)

If you want to use Google Sign-In:

1. In Firebase Console, go to Authentication > Sign-in method
2. Click on Google provider
3. Enable it and add your authorized domain
4. For local testing, add `localhost` to authorized domains

## Step 6: Test the Authentication

1. Open `blog.html` in your browser
2. Try signing in with Google
3. Try signing in with email/password (you'll need to create users in Firebase Console first)

## Features Included

✅ **Google Sign-In**: Users can sign in with their Google account
✅ **Email/Password Authentication**: Traditional email/password sign-in
✅ **User Profile Display**: Shows user name, email, and avatar when signed in
✅ **Sign Out Functionality**: Users can sign out from the blog page
✅ **Persistent Authentication**: Users stay signed in across browser sessions
✅ **Responsive Design**: Works on mobile and desktop

## Security Notes

- The Firebase config is safe to include in client-side code
- Firebase handles all security aspects of authentication
- User data is stored securely in Firebase
- No sensitive information is stored locally

## Troubleshooting

1. **Google Sign-In not working**: Make sure you've enabled Google provider in Firebase Console
2. **Email/Password not working**: Enable Email/Password provider and create test users
3. **Configuration errors**: Double-check your Firebase config values
4. **Domain not authorized**: Add your domain to authorized domains in Firebase Console

## Next Steps

You can extend this further by:
- Adding user registration functionality
- Storing user preferences in Firebase
- Adding role-based access control
- Implementing password reset functionality
- Adding social media authentication (Facebook, Twitter, etc.) 