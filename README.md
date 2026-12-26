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
    function isSignedIn() {
      return request.auth != null;
    }

    function validImageUrl(url) {
      return url is string
        && url.size() <= 350000
        && (
          url == ''
          || (url.size() > 23 && url == 'data:image/jpeg;base64,')
          || (url.size() > 22 && url == 'data:image/png;base64,')
          || (url.size() > 23 && url == 'data:image/webp;base64,')
        );
    }

    function validBoard(data) {
      return data.keys().hasOnly(['ownerName', 'isPublic', 'itemCount', 'uid', 'updatedAt'])
        && data.keys().hasAll(['ownerName', 'isPublic', 'itemCount', 'uid', 'updatedAt'])
        && data.uid is string && data.uid == request.auth.uid
        && data.isPublic is bool && data.isPublic == true
        && data.ownerName is string && data.ownerName.size() <= 80
        && data.itemCount is int && data.itemCount >= 0 && data.itemCount <= 200
        && data.updatedAt == request.time;
    }

    function ownsBoard(appId, boardId) {
      let path = /databases/$(database)/documents/artifacts/$(appId)/public/data/boards/$(boardId);
      return exists(path) && get(path).data.uid == request.auth.uid;
    }

    function validItem(data) {
      return data.keys().hasOnly([
          'boardId', 'uid', 'type', 'xPct', 'yPct', 'wPct', 'hPct',
          'rotation', 'zIndex', 'color', 'pinType', 'pinColor',
          'note', 'imageDataUrl', 'updatedAt'
        ])
        && data.keys().hasAll([
          'boardId', 'uid', 'type', 'xPct', 'yPct', 'wPct', 'hPct',
          'rotation', 'zIndex', 'color', 'pinType', 'pinColor',
          'note', 'imageDataUrl', 'updatedAt'
        ])
        && data.uid is string && data.uid == request.auth.uid
        && data.boardId is string && data.boardId.size() >= 1 && data.boardId.size() <= 80
        && data.type in ['photo', 'postit']
        && data.xPct is number && data.xPct >= -10 && data.xPct <= 100
        && data.yPct is number && data.yPct >= -10 && data.yPct <= 100
        && data.wPct is number && data.wPct >= 5 && data.wPct <= 80
        && data.hPct is number && data.hPct >= 5 && data.hPct <= 80
        && data.rotation is number && data.rotation >= -180 && data.rotation <= 180
        && data.zIndex is int && data.zIndex >= 0 && data.zIndex <= 100000
        && data.color in ['#FEF29C', '#FCE1EA', '#D4F3E5', '#DCEBFF']
        && data.pinType in ['pin', 'tape']
        && data.pinColor in ['#A8242B', '#C89A3F', '#4D735E', '#3B6488']
        && data.note is string && data.note.size() <= 700
        && validImageUrl(data.imageDataUrl)
        && data.updatedAt == request.time;
    }

    match /artifacts/{appId}/public/data/boards/{boardId} {
      allow read: if isSignedIn() && resource.data.isPublic == true;
      allow create: if isSignedIn() && validBoard(request.resource.data);
      allow update: if isSignedIn()
                    && resource.data.uid == request.auth.uid
                    && request.resource.data.uid == resource.data.uid
                    && validBoard(request.resource.data);
      allow delete: if isSignedIn() && resource.data.uid == request.auth.uid;
    }

    match /artifacts/{appId}/public/data/board_items/{itemId} {
      allow read: if isSignedIn();
      allow create: if isSignedIn()
                    && validItem(request.resource.data)
                    && ownsBoard(appId, request.resource.data.boardId);
      allow update: if isSignedIn()
                    && resource.data.uid == request.auth.uid
                    && request.resource.data.uid == resource.data.uid
                    && request.resource.data.boardId == resource.data.boardId
                    && validItem(request.resource.data)
                    && ownsBoard(appId, request.resource.data.boardId);
      allow delete: if isSignedIn() && resource.data.uid == request.auth.uid;
    }
  }
}
```

4. I put `index.html` up on GitHub Pages.

## Recent updates

- Private boards now stay in `localStorage` only instead of being sent to Firestore. Switching a public board back to private (or clearing it) removes it from Firestore too.
- Updated the Firestore rules above to check board ownership (`boardId`), block changing `uid`/`boardId` on updates, and validate fields, sizes, and `data:image` URLs. Visitors still don't have to sign in or go through any verification screen.
- Images are checked to make sure they are `data:image/(jpeg|png|webp);base64` only, and the fallback image uses an inline SVG instead of an external link.
- Added extra JPEG compression steps so photos fit inside Firestore limits, and made sure the parent board doc exists before saving items.
- Fixed text wrapping for line breaks and long words when exporting as PNG (and adjusted polaroid height for notes), and added a warning toast if `localStorage` runs out of space.
