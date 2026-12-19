# Proposed Firebase rules

Nothing here is active. Saving these files does not change the live project.

1. **Save the photos first.** In the Firebase console for this project open
   Storage, then the `wedding-photos` folder, and download everything to a
   place you back up. Do the same for the guestbook messages in Firestore
   (`wedding-messages`).
2. Open Firestore → Rules and Storage → Rules. Copy the current text of both
   somewhere safe so you can go back.
3. Compare them with `firestore.rules` and `storage.rules` here. These allow
   only what the page does: look, add a photo or video up to 50 MB, add a
   message. Nobody can change or delete anything from the page.
4. Use the Rules Playground in the console before publishing. These files were
   written from the code in `index.html` and have not been run against Firebase.
5. After publishing, upload one photo and send one message to check.

If guests no longer need to add anything, change each `allow create` line to
`allow create: if false;`. The gallery and guestbook keep working.
