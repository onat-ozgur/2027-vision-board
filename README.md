# 2027 Vision Board (Dilek Panosu)

I made a simple vision board site for 2027 so my friends and I could put together our own corkboards and see what everyone else is wishing for next year. 

Live site: https://onat-ozgur.github.io/2027-vision-board/

## What's on the site

- A countdown to 2027 at the top, with New Year ornaments along the top edge 
- A corkboard where you can add your name, drag items around, resize them, and rotate them with a mouse or on mobile.
- A side panel with two tabs: upload photos from your device or add pastel post-it notes in 4 colors. Photos show up as polaroids and you can write notes underneath them.
- Each item can be pinned with a colored pushpin or tape.
- Buttons to download the board as a PNG , clear everything, switch between private and public, or copy a link to share your board.
- A public gallery below the board showing mini previews of other people's boards, including notes under photos. When you open a board, clicking any photo or post-it zooms in on it, and there's a scrollable strip at the bottom so you can still open notes buried under other items.

The cork texture, wood frame, background wall, and top decorations are all drawn on canvas in JS instead of using image files.

## Firebase setup

The whole project is a single `index.html` file (Tailwind CDN + Google Fonts: `Plus Jakarta Sans`, `Kalam`, and `Caveat`).

To sync public boards across different devices instead of only saving in one browser, it uses Firebase with **Anonymous Auth** and **Cloud Firestore**. If no Firebase config is set, it falls back to `localStorage` and still works locally.

Uploaded photos are resized and compressed to JPEG in the browser before saving so they fit inside Firestore documents without needing Firebase Storage.

Firestore paths used:
- `artifacts/{appId}/public/data/boards` (owner name, visibility, item count)
- `artifacts/{appId}/public/data/board_items` (photos, notes, positions, colors, pins)

How I set it up:

1. I created a Firebase project, added a web app, and put the config inside `CUSTOM_FIREBASE_CONFIG` in `index.html`.
2. In **Authentication → Sign-in method**, I turned on **Anonymous** sign-in.
3. I set up a **Cloud Firestore** database with these rules so signed-in users can read boards and items, while only the creator can create, update, or delete their own:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /artifacts/{appId}/public/data/{col}/{docId} {
      allow read: if request.auth != null && col in ['boards', 'board_items'];
      allow create: if request.auth != null && col in ['boards', 'board_items']
                    && request.resource.data.uid == request.auth.uid;
      allow update, delete: if request.auth != null && col in ['boards', 'board_items']
                            && resource.data.uid == request.auth.uid;
    }
  }
}
```

4. I put `index.html` up on GitHub Pages.
```

5. Open `index.html` locally or host it with GitHub Pages.
