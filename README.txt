KERALA FOOTBALL LEAGUE - SUPABASE-CONNECTED PROTOTYPE

The matching database tables, fixtures and server-side action function are installed in the user's existing Supabase project. The season starts 2026-12-28 in Asia/Kolkata.

Run with Node.js 20 or later, supplying these server-only environment variables in your hosting dashboard:
SUPABASE_URL=https://vjwmedaoyzhaamknzdvx.supabase.co
SUPABASE_SECRET_KEY=<your server secret key>
PORT is supplied automatically by most hosts. Start command: node server.js

IMPORTANT: SUPABASE_SECRET_KEY must be kept on the server only. Do not put it in the HTML, a GitHub repository, chat, or public browser code. The host needs a persistent network connection to Supabase; scores live in Supabase, not in the server filesystem. The secret gives broad database access. Protect host configuration, monitor usage, and use backups.

Players enter a guest name and choose a district. Names are not verified; the same name and district combine in player rankings. Each completed guest match counts. A scheduled fixture with no goals on either side is currently considered a 0-0 draw. Daily standings update every 10 seconds. Team formation and animated player movements from the earlier local prototype are not included in this simplified online prototype.

Before wide public release: add rate limiting and anti-bot controls, data retention for unfinished matches, a privacy policy, monitoring, data backups and an admin interface. Without rate limiting, anonymous players can flood matches and influence the league. The server computes match actions and the database prevents direct anonymous writes, but this is not a guarantee against automation or denial of service.
