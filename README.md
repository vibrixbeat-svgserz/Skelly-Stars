# Firebase chat setup

1. Create a Firebase project at https://console.firebase.google.com/.
2. Add a Web app and copy its config into `FIREBASE` in the repository-root `config.js`.
3. In Authentication → Sign-in method, enable **Anonymous**.
4. In Firestore Database, create a database (production mode).
5. In Firestore → Rules, paste `firestore.rules` from this folder and Publish.
6. Deploy the GitHub Pages site again. Open the app and select **Чат**.

The chat uses Firebase's hosted Firestore and anonymous authentication. No self-managed server, Railway, or Cloudflare Worker is required for chat. Firestore security rules allow everyone to read, authenticated users to post, only message owners to delete, and nobody to edit messages. For production, enable Firebase App Check and configure usage alerts/budget limits.
