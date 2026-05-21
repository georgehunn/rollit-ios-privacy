# Rollit Privacy Policy

**Last updated: 2026-05-21**
**App version covered: 1.0.0**

This policy explains what data the Rollit iOS app collects, why, and your rights regarding that data. Rollit is a tilt-controlled marble game with optional online leaderboards and a community level creator.

## 1. Who we are

Rollit is an iOS app developed by George Hunn.

**Contact for any privacy question or data deletion request:**
georgehunn91@gmail.com

## 2. What we collect

When you use Rollit, the app sends the following information to our backend (hosted by Supabase Inc.):

**Device identifier**
- A random UUID stored in the iOS Keychain on first launch. It is generated on your device and persists if you reinstall the app on the same device.
- It is not your Apple ID, advertising ID (IDFA), email, phone number, name, or any identifier shared with other apps.

**Player name**
- The name you enter on first launch. It is visible to other players on leaderboards and as the author label on any community levels you submit.
- You can change it at any time in Settings.

**Gameplay events**
- `app_open` — when you start the app
- `level_started` — which level you began and when
- `level_complete` — which level you finished and your time
- `level_abandon` — when you leave a level without finishing
- `level_submitted` — when you publish a community level

These events include the device identifier, app version, OS version, and the level identifier. They do not include any personally identifying content.

**Community level submissions**
- If you use the level creator to submit a level, the level design (a JSON description of block positions and types) and the name you give it are stored on our backend and made publicly visible to other players.

**Best times for community levels**
- Your best completion time for each level is associated with your device identifier and player name. This is what makes online leaderboards possible.

## 3. What we do not collect

We do not collect or store any of the following:
- Real name, email address, phone number, or postal address
- Apple ID, Game Center ID, or any social-network identifier
- Location data (GPS, IP-derived location, region, or country beyond what is implicit in network routing)
- Contacts, calendars, reminders, or photos
- Microphone or camera input
- Health, fitness, or motion data outside what is required to detect device tilt for gameplay (motion data is read in real time and never transmitted or stored)
- Advertising identifier (IDFA) — Rollit does not show ads
- Web browsing or app usage outside Rollit
- Crash reports or diagnostics — Rollit does not integrate any crash-reporting SDK

Rollit contains no third-party advertising, no third-party analytics SDKs, and no third-party tracking of any kind.

## 4. Why we collect it

- **Device identifier and gameplay events** — to operate the app: save your best times to the backend, show you online leaderboards, and let us understand which levels are too easy or too hard so the game can be improved in future updates.
- **Player name** — to let other players recognize you on leaderboards and as the author of any community levels you submit.
- **Community level submissions and best times** — to power the social features of the game (browse and play levels made by other players, see where you rank).

We do not sell or share your data with anyone for marketing, advertising, or any other purpose.

## 5. Where the data is stored

Data is stored by Supabase Inc. on infrastructure they operate. Depending on the region your Supabase project is hosted in, data may be processed and stored in the United States or another country where Supabase operates. By using Rollit you consent to the transfer of this data to that location.

## 6. How long we keep it

- **Gameplay events**: retained for analytics purposes for the life of the project. We may aggregate or delete older events at our discretion.
- **Community level submissions and best times**: retained as long as the game is operational, so that other players can continue to discover and play them.
- **Device identifier and player name**: retained alongside the events and submissions above.

You can request deletion at any time (see section 8).

## 7. Public vs private

- **Public**: player names, community level submissions (including author label), and best times shown on leaderboards. Anyone using Rollit can see them.
- **Not public**: gameplay events (level starts, completions, abandons) and the device identifier itself. These are not surfaced anywhere in the app or backend to other users.

## 8. Your rights

You have the right to:
- **Request a copy** of the data we hold associated with your device identifier.
- **Request deletion** of that data. This will remove your player name, best times, gameplay events, and community level submissions from the backend.
- **Withdraw your data** by uninstalling the app — note that this stops new data from being collected, but does not automatically delete previously sent data; for that, use deletion above.

To exercise any of these rights, email georgehunn91@gmail.com and include any approximate dates or device details that can help locate your data. We will respond within 30 days.

## 9. Children

Rollit is rated 4+ on the App Store. We do not knowingly collect personal information from children. The data we do collect (device identifier and a user-entered player name) does not by itself identify a person and is not used for marketing or profiling.

If you are a parent or guardian and believe your child has submitted personally identifying content (for example, a player name or a level name containing real-world information) and you would like it removed, email georgehunn91@gmail.com.

## 10. Security

Data is transmitted to the backend over TLS (HTTPS). Server-side access is restricted: the public anonymous key used by the app can only perform the operations needed for gameplay, and direct table access is gated by row-level security policies. Privileged operations are performed by server-side code with a separate service-role key that is never embedded in the app.

## 11. Changes

If this policy changes in a way that materially affects the data we collect or how we use it, we will update the "Last updated" date at the top and, where appropriate, surface a notice in the app on next launch.

## 12. Contact

For any question, request, or concern about this policy or your data:

**georgehunn91@gmail.com**
