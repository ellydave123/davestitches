DAVESTITCHES WEBSITE + ADMIN STARTER

Files:
- index.html: public fashion website
- admin.html: local demo admin dashboard

Admin demo:
- Open admin.html
- Demo access code: 2468
- Add/edit/delete designs
- Manually record orders and bookings
- Export/import JSON backups

IMPORTANT LIMITATIONS:
This is a static starter, not a fully connected multi-user business system.
The dashboard stores records in the browser's localStorage on that device only.
The public website sends order enquiries to WhatsApp; it does not send them to the dashboard.
The demo code is NOT secure authentication. Do not publish private customer information or rely on it as a protected admin login.

Before using this for real customers, connect a backend such as Supabase or Firebase with:
- secure owner authentication
- database tables for products, orders and bookings
- access rules so only the owner can manage records
- public order submission endpoint
- optional image storage and payment provider

FREE HOSTING:
Upload index.html and admin.html together to Netlify Drop or publish them with GitHub Pages.
After publishing, the public site is / and the admin page is /admin.html.
