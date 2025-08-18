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

## Step 3: Configure Authorized Domains

**This is the most important step for fixing the current error!**

1. In your Firebase project, go to "Authentication" in the left sidebar
2. Click on the "Settings" tab (gear icon)
3. Scroll down to "Authorized domains" section
4. Click "Add domain"
5. Add the following domains:
   - `localhost` (for local development)
   - `127.0.0.1` (for local development)
   - `saurabh-sir-portfolio.vercel.app` (your Vercel deployment)
   - Any other domains where you'll host the site

**Note**: The error you're seeing is because `saurabh-sir-portfolio.vercel.app` is not in the authorized domains list.

## Step 4: Get Firebase Configuration

1. In your Firebase project, click the gear icon (⚙️) next to "Project Overview"
2. Select "Project settings"
3. Scroll down to "Your apps" section
4. Click the web icon (</>)
5. Register your app with a nickname (e.g., "Saurabh Blog")
6. Copy the firebaseConfig object

## Step 5: Update the Blog Page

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

## Step 6: Configure Google Sign-In

1. In Firebase Console, go to Authentication > Sign-in method
2. Click on Google provider
3. Make sure it's enabled
4. Add your authorized domains (see Step 3 above)

## Step 7: Test the Authentication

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
✅ **Close Button**: Users can close the sign-in overlay without signing in

## Security Notes

- The Firebase config is safe to include in client-side code
- Firebase handles all security aspects of authentication
- User data is stored securely in Firebase
- No sensitive information is stored locally

## Troubleshooting

### Common Errors and Solutions:

1. **"This domain is not authorized for OAuth operations"**
   - **Solution**: Add your domain to authorized domains in Firebase Console
   - Go to Authentication > Settings > Authorized domains
   - Add: `localhost`, `127.0.0.1`, `saurabh-sir-portfolio.vercel.app`

2. **Google Sign-In not working**
   - Make sure you've enabled Google provider in Firebase Console
   - Check that your domain is in the authorized domains list

3. **Email/Password not working**
   - Enable Email/Password provider in Firebase Console
   - Create test users in Firebase Console > Authentication > Users

4. **Configuration errors**
   - Double-check your Firebase config values
   - Make sure you're using the correct project ID

5. **Popup blocked errors**
   - Allow popups for your domain in browser settings
   - Try using a different browser

## Next Steps

You can extend this further by:
- Adding user registration functionality
- Storing user preferences in Firebase
- Adding role-based access control
- Implementing password reset functionality
- Adding social media authentication (Facebook, Twitter, etc.) 