# Curved Product Book Archive

Open `index.html` over HTTPS or a localhost web server. The archive starts empty and uses the owner's uploads for every cover and product page. The HTML contains the frontend, including the embedded fonts, styles, and JavaScript.

## Connect a Firebase project

1. Create a Firebase project on the Blaze plan. Add a Web app, create the default Cloud Firestore database, and provision the Firebase Storage bucket. Copy the Web app settings into `CONFIG.firebase` in [index.html](index.html). Use the exact bucket name shown by Firebase.
2. In **Authentication → Sign-in method**, enable Google. Sign in as the owner once or add that Google account through your Firebase onboarding flow, then copy its **UID** from **Authentication → Users**. Use that value for `CONFIG.ownerUid` and for `REPLACE_WITH_OWNER_UID` in [firestore.rules](firestore.rules) and [storage.rules](storage.rules). Add the site hostname to **Authentication → Settings → Authorized domains**. Add `localhost` there if you sign in from a localhost preview.
3. Put the Web API key and bucket name in `functions/.env.PROJECT_ID`, replacing `PROJECT_ID` in the filename with the Firebase project ID.

   ```dotenv
   ARCHIVE_FIREBASE_API_KEY=YOUR_WEB_API_KEY
   ARCHIVE_STORAGE_BUCKET=YOUR_FIREBASE_STORAGE_BUCKET
   ```

   Allow the Identity Toolkit API for the server-side key if you use API restrictions. A key restricted by browser referrer cannot be reused by the function. In that case, use a separate key from the same project for `ARCHIVE_FIREBASE_API_KEY`.
4. Enable the IAM Service Account Credentials API. Grant the function's runtime identity `roles/iam.serviceAccountTokenCreator` on its own service account so it can mint the scoped Firebase media-reader credential. For the second-generation default, the runtime identity is typically `PROJECT_NUMBER-compute@developer.gserviceaccount.com`. Confirm the runtime identity in Google Cloud.

   ```sh
   gcloud services enable iamcredentials.googleapis.com --project PROJECT_ID
   gcloud iam service-accounts add-iam-policy-binding RUNTIME_EMAIL \
     --member="serviceAccount:RUNTIME_EMAIL" \
     --role="roles/iam.serviceAccountTokenCreator" --project PROJECT_ID
   ```

5. Deploy the rules and media function. Accept Firebase's request to let Storage Rules check Firestore records when prompted.

   ```sh
   npm ci --prefix functions
   firebase deploy --project PROJECT_ID --only firestore:rules,storage,functions:archiveMedia
   ```

6. Copy the deployed `archiveMedia` function URL into `CONFIG.mediaEndpoint` in `index.html`. Fill in the brand and any About, Journal, or social content in the same config. To get the owner UID from a first Google sign-in before setting it, you can serve the configured HTML once Google sign-in is enabled. The default placeholder owner has no management access.
7. Replace the example HTTPS origin in [cors.json](cors.json) with the deployed frontend origin. Keep the localhost origin only if needed for development. Apply the policy to the bucket so the editor can verify staged uploads with the Firebase SDK.

   ```sh
   gcloud storage buckets update gs://YOUR_FIREBASE_STORAGE_BUCKET --cors-file=cors.json
   ```

8. Serve `index.html` from a static web host. To preview locally from this directory, use `npx http-server . -p 8000` and open `http://localhost:8000`.

Firebase setup references cover [Google sign-in](https://firebase.google.com/docs/auth/web/google-signin), [Firebase web configuration](https://firebase.google.com/docs/web/setup), [Storage CORS](https://firebase.google.com/docs/storage/web/download-files), [cross-service Storage Rules](https://firebase.google.com/docs/storage/security/rules-conditions), and [custom-token signing permissions](https://firebase.google.com/docs/auth/admin/create-custom-tokens).

## Media and saves

The browser uploads and verifies images using the Storage SDK. Book and page documents hold Storage paths. A Firestore transaction publishes the book, ordered pages, and media registrations together. Files use unique paths, and a revision check prevents an older editor session from overwriting another device's save. Failed saves retain the draft in the editor. The limit is 100 interior pages and 12 MiB per JPEG, PNG, WebP, AVIF, or GIF image.

Storage's Firebase download API can issue durable tokens. The public `archiveMedia` endpoint keeps those tokens on the server. It reads Storage using a scoped Firebase Auth identity, and Storage Rules allow that identity to read an object only while its book and media registration exist. The endpoint forwards the image bytes and content type, and the browser displays the bytes using a temporary object URL. The Firebase SDK's direct Storage read is available to the owner for upload verification.

Replacement and deletion commits remove the retired media registrations and record cleanup work atomically. Revocation applies immediately to new reads. **Manage Books → Retry media cleanup** retries outstanding physical deletions, including after a refresh. A file from an interrupted upload that was never published stays owner-only.

## Verify the deployed project

1. As the owner, open the menu, sign in with Google, and create a book with three images. Confirm the first image is the cover and the other two are ordered pages. Preview, save, reload, and open the reader.
2. In a signed-out browser, open the published book and confirm that its images and text display. In a second browser account, sign in with a different Google identity and confirm it has visitor access.
3. Replace an image and save. Confirm the replacement is readable and a fresh request for the previous image through the media endpoint returns 404. Delete the book and confirm that it disappears from the shelf and its media endpoint URLs return 404.
4. If Storage cleanup reports an error, retry it from Manage Books. The deleted media registration keeps the image unavailable to visitors while cleanup is pending.

Embedded font notices are in [FONT-LICENSES.txt](FONT-LICENSES.txt).
