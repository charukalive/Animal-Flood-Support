# Animal Flood Support

## Local configuration

The app loads Firebase and Google Maps browser configuration from `config.js`.
Copy `config.example.js` to `config.js` and fill in the values from the relevant
cloud project before running the page. `config.js` is ignored by Git and should
not be committed.

Browser configuration is visible to visitors at runtime; it is not a place for
secrets. Restrict the Google Maps key to the deployed site and only the APIs
required by this app. Protect Firebase data with Firestore and Storage security
rules.

Admin edit, delete, status-update, and unlink actions are disabled in this
version. Do not re-enable them with a client-side password. Before restoring
admin actions, add Firebase authentication and enforce admin privileges in
Firestore security rules or a trusted backend.
