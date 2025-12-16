# MoZeus Inventory System - Phase 1 Setup

## Overview
This is the Phase 1 implementation of your professional inventory management system. It includes all the core functionality from your screenshots but with a modern, professional UI.

## Features Implemented
✅ **Modern Professional UI** - Clean, responsive design with professional styling
✅ **Check-Out/Check-In System** - Streamlined device assignment and return
✅ **Device Registration** - Add new devices with all required fields
✅ **Bulk CSV Import** - Import multiple devices at once
✅ **Admin Panel** - Password-protected dropdown management
✅ **Real-time Statistics** - Live device counts and availability
✅ **Recent Activity Log** - Track all check-ins and check-outs
✅ **Mobile Responsive** - Works perfectly on phones and tablets
✅ **Toast Notifications** - Instant feedback for all actions

## Firebase Setup Instructions

### 1. Create Firebase Project
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Create a project" or "Add project"
3. Enter project name (e.g., "mozeus-inventory")
4. Enable Google Analytics (optional)
5. Click "Create project"

### 2. Enable Firestore Database
1. In your Firebase project, go to "Firestore Database"
2. Click "Create database"
3. Choose "Start in test mode" (we'll secure it later)
4. Select a location (choose closest to your location)
5. Click "Done"

### 3. Enable Firebase Hosting
1. In Firebase Console, go to "Hosting"
2. Click "Get started"
3. Install Firebase CLI if you haven't already:
   ```bash
   npm install -g firebase-tools
   ```
4. Login to Firebase:
   ```bash
   firebase login
   ```
5. Initialize Firebase in your project:
   ```bash
   firebase init
   ```
   - Select "Firestore" and "Hosting"
   - Choose your existing project
   - Accept defaults for Firestore rules and indexes
   - Set public directory to "public"
   - Choose "No" for single-page app
   - Don't overwrite existing files

### 4. Configure Firebase
1. In Firebase Console, go to Project Settings (gear icon)
2. Scroll down to "Your apps" section
3. Click the web app icon `</>` or "Add app"
4. Register your app with a name (e.g., "MoZeus Inventory")
5. Copy the Firebase configuration object
6. Open `public/firebase-config.js` and replace the placeholder values with your actual configuration

### 5. Security Rules (Important!)
Update your Firestore security rules to protect your data:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Allow read access to all users for devices and config
    match /devices/{document} {
      allow read: if true;
      allow write: if request.auth != null || 
                     request.auth.token.admin == true;
    }
    
    match /config/{document} {
      allow read: if true;
      allow write: if request.auth != null || 
                     request.auth.token.admin == true;
    }
    
    match /activity/{document} {
      allow read: if true;
      allow write: if request.auth != null || 
                     request.auth.token.admin == true;
    }
  }
}
```

### 6. Deploy Your Application
```bash
firebase deploy
```

Your application will be available at: `https://your-project-id.web.app`

## Usage Instructions

### For Regular Users (30 company employees)
- **View Equipment**: Just open the web app to see real-time device availability
- **Check Statistics**: View total devices, available count, and checked-out devices
- **Recent Activity**: See latest check-ins and check-outs

### For IT Administrators (You + 2 colleagues)
- **Check-Out Device**: Select user, program, enter/scan serial number
- **Check-In Device**: Enter/scan serial number to return device
- **Add New Device**: Register new equipment with all details
- **Bulk Import**: Upload CSV files with multiple devices
- **Admin Panel**: Password-protected access to manage dropdown options

### Admin Panel Access
- Default password: `admin123` (change this in `firebase-config.js`)
- Manage users, programs, device models, and equipment owners
- Updates are saved instantly to Firebase

## CSV Import Format
Your CSV file should have these columns:
- **Serial Number** (Required)
- **Model** (Required)
- **Equipment Owner** (Required)
- **IMEI Number** (Optional)
- **Phone Number** (Optional)
- **Location** (Optional)
- **Verified** (Optional: Yes/No)
- **Notes** (Optional)

## Next Steps - Phase 2
- Database viewer with search and filtering
- Advanced reporting and analytics
- User authentication system
- Barcode/QR code scanning
- Email notifications
- Export capabilities

## Support
The system is designed to be self-service, but if you need help:
1. Check the browser console for any error messages
2. Verify Firebase configuration is correct
3. Ensure Firestore rules allow your operations
4. Test with a simple device first

## Security Notes
- Change the admin password in `firebase-config.js`
- Update Firestore security rules for production
- Consider implementing user authentication for Phase 2
- Keep your Firebase API keys secure

Enjoy your new professional inventory management system! 🚀