# Curved Product Book Archive

The archive is a single HTML file with a curved shelf, a book reader, an owner editor, and expiring client access codes. It uses Firebase Authentication and Cloud Firestore. It can run on the Firebase Spark plan within Firestore's free quota.

## Firebase setup

1. Create a Firebase project and register a Web app. Copy its Web configuration into `CONFIG.firebase` in [index.html](index.html). The archive is currently configured for `my-work-9587c`.
2. In **Authentication → Sign-in method**, enable **Google** for the owner, **Email/Password** for client codes, and **Anonymous** for reporting rejected attempts. In **Authentication → Settings → Authorized domains**, add your site hostname and `localhost` if you use a local preview.
3. Sign in to the archive once. Copy your UID from **Authentication → Users** and use it for `CONFIG.ownerUid` in the HTML and the `owner()` check in [firestore.rules](firestore.rules). The current archive owner's UID is already configured.
4. In **Firestore Database**, create the default database in Standard edition if it does not exist. Publish [firestore.rules](firestore.rules) using the Firestore **Rules** tab or the Firebase CLI.

   ```sh
   firebase deploy --project my-work-9587c --only firestore:rules
   ```

5. Serve `index.html` from GitHub Pages or another HTTPS host. For a local preview, run `npx http-server . -p 8000` and open `http://localhost:8000`.

For an existing public deployment, publish the updated HTML first so visitors have the code entry form when you activate the new Firestore rules.

## Client access

Choose **Owner Google sign-in**, then open the archive menu and select **Client Access**. Enter a client name, choose an expiration date and time in your local timezone, and select **Generate code**. Copy the full generated code and share it directly with that client. The code is shown once. Clients paste it into **Private archive** to open a browser session.

Use **Save expiration** to change the deadline for an issued code or **Revoke** to remove its access immediately. Firestore checks expiration against server time. Firebase Auth handles credentials, and Firestore stores the client label and expiration.

Open **Activity** in the owner menu to see successful client sign-ins and rejected entries submitted through the website. The panel uses your browser's local time. A successful entry shows the label and short code ID from **Client Access**. Rejected entries show the time and outcome. Firestore does not store submitted passwords or codes.

Choose **Delete** next to a record and confirm to remove that entry.

Rejected entries are reported by the website in a separate anonymous Firebase session and are limited to 30 per session per hour. The log covers new events and cannot identify the person behind a rejected attempt or capture sign-in requests made outside the website.

## Add a work

Open the archive menu, sign in with the owner's Google account, and choose **Manage Books → New Book**. The first image in the selection becomes the cover. Each remaining image becomes a separate page. Enter a title, preview the reader, and click **Save Book**.

The editor accepts JPEG, PNG, WebP, AVIF, and GIF files up to 12 MiB and fits each saved image within 900 KiB. Larger images are resized and compressed as needed. A GIF that needs compression is saved as a still image.

## About Me

Open **About Me → Edit profile** as the owner to add an introduction, racing experience, and licenses. Enter one race, series, or license per line. Only the owner can save changes, and clients with an active code can read the saved profile.

## Publishing and access

Image bytes are stored in separate Firestore documents and stay private during staging. A Firestore transaction publishes the book, pages, and image registrations together. The owner and clients with an active code can read catalog content and fetch published photos. The frontend displays photos using temporary object URLs.

A revision check keeps a stale editor from overwriting a newer save. Retired images become unavailable to new client reads immediately. If deletion fails after a save or book removal, **Manage Books → Retry media cleanup** retries the pending deletes.

To verify a deployment, save a book as the owner and generate a client code. Confirm that a signed-out browser asks for the code and that the valid code opens the book and photos. Revoke the code and confirm the client returns to the sign-in screen. Replace and delete a photo and confirm the reader updates for authorized accounts.

See [Firestore limits](https://firebase.google.com/docs/firestore/quotas) and the [embedded font notices](FONT-LICENSES.txt).
