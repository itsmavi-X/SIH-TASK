# Google OAuth Setup Instructions

## Step 1: Create Google OAuth Credentials

1. Go to the [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select an existing one
3. Enable the Google+ API:
   - Go to "APIs & Services" > "Library"
   - Search for "Google+ API" and enable it
4. Create OAuth 2.0 credentials:
   - Go to "APIs & Services" > "Credentials"
   - Click "Create Credentials" > "OAuth 2.0 Client IDs"
   - Choose "Web application"
   - Add authorized redirect URIs:
     - `
     
     
     ` (for development)
     - `https://yourdomain.com/accounts/google/login/callback/` (for production)

## Step 2: Configure Django Settings

Add your Google OAuth credentials to your Django settings:

```python
# In your settings.py file, add these environment variables or directly in settings:

# Google OAuth Settings
SOCIALACCOUNT_PROVIDERS = {
    'google': {
        'SCOPE': [
            'profile',
            'email',
        ],
        'AUTH_PARAMS': {
            'access_type': 'online',
        },
        'OAUTH_PKCE_ENABLED': True,
    }
}

# Add these to your environment variables or directly in settings:
# GOOGLE_OAUTH2_CLIENT_ID = 'your-client-id-here'
# GOOGLE_OAUTH2_SECRET = 'your-client-secret-here'
```

## Step 3: Add Social Application in Django Admin

1. Start your Django server: `python manage.py runserver`
2. Go to http://127.0.0.1:8000/admin/
3. Login with your admin account
4. Go to "Social Applications" under "Social Account"
5. Click "Add Social Application"
6. Fill in:
   - Provider: Google
   - Name: Google
   - Client id: Your Google OAuth Client ID
   - Secret key: Your Google OAuth Client Secret
   - Sites: Select your site (usually "example.com")

## Step 4: Test Google Sign-In

1. Go to http://127.0.0.1:8000/login/
2. Click "Continue with Google"
3. You should be redirected to Google's OAuth consent screen
4. After authorization, you'll be redirected back to your site

## Important Notes

- Make sure your redirect URIs match exactly (including trailing slashes)
- For production, update the redirect URIs to use your actual domain
- The Google OAuth consent screen needs to be configured for your application
- Users will need to be added to your Google Cloud project if it's in testing mode

## Troubleshooting

- If you get "redirect_uri_mismatch" error, check that your redirect URI in Google Console matches exactly
- If you get "access_denied", make sure the Google+ API is enabled
- For production, make sure your domain is verified in Google Console
