# Privacy Policy — Ceeps

**Last updated: August 29, 2026**

This Privacy Policy explains what information Ceeps ("the App", "we", "us") collects, how it is used, and the choices you have. Ceeps is developed by Oleg (solo developer).

## 1. Information We Collect

**Account information.** When you create an account, we collect your email address and a securely hashed password (via Supabase Auth).

**Content you provide.** Video/audio links you save, playlist and folder names, group names, invite codes, reactions, tags, and any other content you add to the app.

**Device and push notification data.** A device token used to deliver push notifications via Firebase Cloud Messaging (FCM). This token is tied to your account and rotates periodically.

**Usage analytics.** We collect event data (e.g. app opened, link saved, group created, group joined, invite sent, reaction added, video opened) to understand how the app is used and improve it. Each event is tied to your user ID. See Section 4 for details.

**Automatically processed content metadata.** When you save a link, we fetch public metadata (title, thumbnail, author) from the source platform (YouTube, TikTok, Instagram, Twitch) via their official embed/oEmbed APIs. For AI auto-tagging, saved content titles/metadata are sent to our AI provider (Anthropic, via Claude) through our own backend proxy — never directly from your device — to generate topic tags.

## 2. How We Use Information

We use the information above to:
- Provide core app functionality (saving, organizing, and sharing links; groups; playlists)
- Sync your data across your devices
- Send you push notifications about activity relevant to you (reactions, matches, group activity)
- Generate AI-suggested tags for saved content
- Understand usage patterns and improve the app (analytics)
- Maintain security and prevent abuse

We do not sell your personal information to third parties, and we do not use your content for advertising.

## 3. Sharing of Information

**Within your groups.** Content you save into a shared group, and your activity within that group (reactions, "want to watch" status, watched-together marks), is visible to other members of that group.

**Service providers.** We share limited data with the following third parties strictly to operate the app:
- **Supabase** (database, authentication, and backend hosting) — EU-West, Ireland
- **Google Firebase** (push notification delivery via FCM)
- **Cloudflare** (edge functions / API proxying)
- **Anthropic** (AI-based tagging of saved content, via our backend proxy)
- **YouTube / TikTok / Instagram / Twitch** (public embed/oEmbed APIs to fetch metadata for links you save — these platforms may independently log requests per their own privacy policies)

We do not share your data with advertisers or data brokers.

## 4. Analytics

We collect app-usage events (see Section 1) in a dedicated analytics table. Each user can only ever read their own event rows — we do not expose individual analytics data to other users. Aggregated, non-identifying statistics may be used internally to understand overall app usage.

## 5. Data Retention

We retain your account and content data for as long as your account is active. You can permanently delete your account and all associated data at any time from within the app (Settings → Delete account). Deletion is immediate and irreversible — all your saved content, group memberships, reactions, and personal data are permanently removed, except where retention is required by law.

## 6. Your Rights

Depending on your location, you may have the right to:
- Access the personal data we hold about you
- Request correction or deletion of your data
- Export your data
- Withdraw consent for optional processing (e.g. analytics, push notifications)

To exercise these rights, contact us at oleo871@gmail.com.

## 7. Children's Privacy

Ceeps is not directed at children under 13 (or the relevant minimum age in your jurisdiction), and we do not knowingly collect personal information from children.

## 8. Security

We use industry-standard measures (encrypted connections, Row Level Security on our database, hashed passwords) to protect your data. No method of transmission or storage is 100% secure.

## 9. Changes to This Policy

We may update this Privacy Policy from time to time. We will notify you of material changes via the app or by email.

## 10. Contact Us

Questions about this Privacy Policy? Contact us at oleo871@gmail.com.
