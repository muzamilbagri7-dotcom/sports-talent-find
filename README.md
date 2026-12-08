# ATHLNK — Sports Talent Network (front-end prototype)

## Run
Open `index.html` in a modern browser. No build step or paid API is required.

## Included interactive demo
- Responsive dashboard layout
- Athlete directory with keyword, sport, position and level filters
- Athlete profile creation/editing with career stats and bio
- Saved athlete shortlist
- Demo messaging UI with messages persisted in browser localStorage
- Highlight video URL/local-file selection UI
- Sample athlete data for preview

## Free-tier architecture
This is a static client-side prototype. It uses vanilla HTML/CSS/JavaScript and browser localStorage. No paid API, AI model, server-side processing, or account service is used. It can be deployed to a free static hosting tier, subject to provider limits. Google Fonts are loaded from a CDN; the app otherwise has no runtime library dependency.

## Important production gaps
This is not yet a real multi-user networking service. Profiles, saved lists and demo messages are local to one browser and are not shared with scouts or teams. Real authentication, cloud database, file/video hosting, real-time messaging, moderation, reporting, verification, privacy controls and secure access rules require a backend. To remain within free tiers, consider a free tier of Supabase or Firebase only after checking current quotas and terms; do not store sensitive personal data in this demo. The "verified" labels and sample metrics are demonstration content, not verified claims. Replace all sample profiles and event listings before launch.
