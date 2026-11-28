# StudyBit

A responsive StudyBit frontend prototype for school and competitive-exam study materials.

## Run locally

Open `index.html` in a browser, or serve this folder with any static file server. No build step is required.

## Included prototype features

- Responsive student-facing landing page and study material library.
- Search, class/subject filters, and material type categories.
- Monthly plan cards: Free Demo, ₹299 Premium, ₹399 Pro Learning, and ₹149 Live Doubts.
- Seller submission form with the agreed Class 10 commission schedule and Class 12 commission set to ₹10 above Class 10. Other class/subject combinations are marked as admin-configured.
- Local demo submission queue with admin review controls (double-click the seller section heading area or right-click inside the upload form to open the demo review panel).
- Demo practice-test choices, progress visualization, responsive mobile navigation, and notification/chat prompts.

## Important production note

This is a frontend-only prototype. It does **not** implement real user accounts, authorization, server-side admin controls, real-time chat, push notifications, protected file upload/download, payments, or live tests. The upload queue uses browser `localStorage` and uploaded files are not sent to a server. Before public launch, add a secure backend and database, enforce seller/admin permissions server-side, scan and protect uploaded files, and integrate a payment provider using server-side credentials. Only distribute sample papers and other resources you have permission to publish.

Commission values implemented from the provided rules for Class 10: Mathematics ₹29, Chemistry ₹39, Biology ₹29, Physics ₹29, Hindi ₹19, English ₹19, and Social Science ₹25. Class 12 is treated as ₹10 higher for the same subject. Confirm/set commission for other grades and subjects in the production admin settings.
