# smart-issue-board
 It's user-friendly and non-intrusive. It balances detection (not too strict) with usability. In a real app, I'd consider ML for better similarity, but this is simple and works for the scope.
 # Smart Issue Board

A simple issue-tracking app built for an internship assignment. Users can create, view, and manage issues with smart duplicate detection.

## Tech Stack
- Frontend: React with Next.js (App Router) – Chosen for its simplicity, SSR support, and seamless Vercel integration.
- Backend/Database: Firebase Firestore – As required; used for storing issues in a flat collection structure.
- Authentication: Firebase Auth (Email/Password) – As required; handles sign-up/login.
- Hosting: Vercel – As required; deployed with environment variables for Firebase config.
- Other: Tailwind CSS for styling, string-similarity for issue detection.

## Firestore Data Structure
- `issues` collection: Documents with fields like title, description, priority, status, assignedTo, createdTime, createdBy.
- `users` collection: Stores user emails for display.
- Queries are optimized for filtering/sorting.

## Similar Issue Handling
When creating an issue, the app checks for similarities using string-similarity (fuzzy title match >70%) and keyword overlap in descriptions. If found, a modal suggests similar issues with options to proceed, edit, or cancel.

## Challenges
Ambiguous similar issue requirements required practical decisions. Firestore's lack of built-in fuzzy search was worked around with a library.

## Improvements
Add real-time updates, user roles, pagination, and server-side functions for scalability.

## Setup
1. Clone the repo.
2. Run `npm install`.
3. Set up Firebase project, add config to `.env.local`.
4. Run `npm run dev` for local dev.
5. Deploy to Vercel via GitHub integration.
