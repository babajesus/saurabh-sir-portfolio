# 🔥 Firebase Domain Authorization Fix

## Current Error
```
Firebase: This domain is not authorized for OAuth operations for your Firebase project. 
Edit the list of authorized domains from the Firebase console. (auth/unauthorized-domain).
```

## Quick Fix Steps

### 1. Go to Firebase Console
- Visit: https://console.firebase.google.com/
- Select your project: `saurabh-sir-2fd78`

### 2. Navigate to Authentication Settings
- Click "Authentication" in the left sidebar
- Click the "Settings" tab (gear icon ⚙️)
- Scroll down to "Authorized domains" section

### 3. Add Your Domains
Click "Add domain" and add these domains:
- ✅ `localhost` (for local development)
- ✅ `127.0.0.1` (for local development)  
- ✅ `saurabh-sir-portfolio.vercel.app` (your Vercel deployment)

### 4. Save and Test
- Click "Add" for each domain
- Wait a few minutes for changes to propagate
- Test the Google sign-in again

## Why This Happened
Firebase requires all domains that will use OAuth (Google sign-in) to be explicitly authorized for security reasons. When you deployed to Vercel, the new domain `saurabh-sir-portfolio.vercel.app` wasn't in the authorized list.

## Alternative Solutions
If you can't access Firebase Console right now:
1. **Use localhost**: Run `npm start` and test at `http://localhost:3000/blog.html`
2. **Use a different domain**: If you have another domain, add it to the authorized list
3. **Temporary workaround**: Users can still use email/password sign-in (if enabled)

## Verification
After adding the domains, the Google sign-in should work without any errors! 