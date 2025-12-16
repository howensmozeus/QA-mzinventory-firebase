# Firestore Collections Setup

## Manual Setup Instructions

### 1. Go to Firebase Console
- Visit https://console.firebase.google.com/
- Select your `mzinventory-firebase` project
- Go to "Firestore Database"

### 2. Create Collections

#### Collection: `devices`
Click "Start collection" → Enter `devices`

**Sample Document:**
```json
{
  "serialNumber": "ABC123456",
  "model": "iPad 11th Gen A16",
  "owner": "MoZeus",
  "imei": "123456789012345",
  "phoneNumber": "+1-555-0123",
  "location": "Storage Room A",
  "verified": "Yes",
  "notes": "Sample device for testing",
  "status": "available",
  "createdDate": "2025-01-05T12:00:00Z"
}
```

#### Collection: `config`
Create collection → Enter `config`
Create document with ID: `dropdowns`

**Document content:**
```json
{
  "users": ["Tim", "Nick", "Harrison"],
  "programs": [
    "Secunia - Driving Experience",
    "Secunia - Automotive Next",
    "Secunia - GPS", 
    "GAR - PNC Bank",
    "Secunia - IBT"
  ],
  "models": [
    "Surface Pro 9",
    "Surface Pro 7",
    "iPad 11th Gen A16", 
    "iPad 6th Gen"
  ],
  "owners": ["MoZeus", "Verizon", "Gali and Rice", "Other"]
}
```

#### Collection: `activity`
Create collection → Enter `activity`

**Sample Document:**
```json
{
  "type": "check-out",
  "serialNumber": "ABC123456",
  "user": "Tim",
  "program": "Secunia - GPS",
  "timestamp": "2025-01-05T12:00:00Z"
}
```

## Security Rules
Go to "Rules" tab and replace with:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Allow read access to all authenticated users
    match /{document=**} {
      allow read: if true;
      allow write: if true;
    }
  }
}
```

## Test Data
After setup, your app should automatically populate dropdowns and be ready for use.