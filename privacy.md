---
title: Privacy Policy
permalink: /privacy/
---

# Privacy Policy for Tilework

**Effective date:** 17 November 2026
**Last updated:** 25 December 2026

Tilework ("the app", "we", "us") is a Discord Activity of daily puzzles, made and
operated by c³d. This policy explains what the app stores, why, who sees it, how long
it is kept, and how you can get a copy of it or have it deleted.

**Contact for all privacy requests: me@noita.dev**

---

## 1. Summary

- When you open Tilework, Discord tells us **who you are** (your user ID, username,
  display name and avatar). We store that, your **puzzle plays** (progress, times,
  hints, mistakes), the **rewards** you earn and what you **buy with them** in the shop.
- Your **name, avatar, badges, times and hints are shown to other players** in the servers and
  channels where you play: on that server's leaderboard, to people in the same voice
  channel, and in result posts. That is how the game works. The leaderboard across all
  servers only shows you if you choose to be on it, and there other servers see a
  **made-up name** for you (like "Brisk Otter 12"), never your Discord name or avatar.
- If a server's managers choose to **compete in Server vs server**, other servers can see
  that server's weekly scores and how many members played, under a stand-in name (like
  "Server #4F2A"), never its real name or icon. **Your own name is never shown** on those boards.
- We **do not read or store your messages**, and we do not ask for your email address.
- We **do not sell your data**, use it for advertising, or use it to train machine
  learning or AI models.
- You can **get a copy of your data or have it deleted** at any time (section 8).

---

## 2. What we store

| Data | Why |
|---|---|
| Discord user ID, username, display name and avatar | To know who is playing, and to show your name on leaderboards and results. Refreshed each time you open the app. |
| Puzzle plays: which puzzle, your progress on the board, start and finish times, time taken, the score or level reached (in games ranked by score), hints used, mistakes and time penalties | To save your game, time it on our clock, check your answer, and rank daily puzzles. |
| Co-op plays (games a group plays on one board): who was in the group and in what order, the shared board, its time, hints and penalties, and the team it played as | To let the group play together, pay each member, and rank groups on the co-op boards. |
| Replays: each change you made to the board during a puzzle and when you made it (for a co-op board, which member made it), and where you used a hint; which replays you've chosen to keep, and when | To let you (and, for a co-op board, your group) watch a sped-up replay of the solve, and other players if you turn that on (section 4). |
| Exported replays, when you ask for one: the moving picture itself (it shows your name, the puzzle, your solve and your time, and for a co-op board how many others played, without naming them), which puzzle it's of, when you made it, and whether it was a free one or bought with Sparks | To make the picture, let you view and share it, and count your free export each week. |
| Teams: a team's name and server, who started it, who is on it and who added them, when people joined and left, and if it was disbanded, when and by whom | To show your team and its times in that server, and so its members and the server's managers can look after it. |
| The server and channel you played in | To show results to that channel, run that server's leaderboard, and pay that server's currency if it has one. |
| Rewards: Sparks and any server currency you earn, as a list of entries | To show your balances and apply the earning limits. |
| Shop purchases: what you bought with Sparks and when, the price paid (recorded as a reward entry taking the Sparks away), the board theme and card frame you have on, and for each streak freeze whether it has been used and on which day | To give you what you bought, keep your streak going on a day a freeze covers, and show your board theme and card frame. |
| An encrypted copy of the Discord access token you grant when signing in | To check, without our bot being in your server, whether you may change that server's Tilework settings. It is sealed with a key only the server holds and expires when Discord's token does. |
| Server settings, set by a server's managers (games on or off, hint limit, results channel, manager role, the server's own currency and its rules, whether it competes in Server vs server), and who last changed them | To run Tilework the way each server chose. |
| For a server that competes in Server vs server: its name and icon, read from Discord when a manager turns it on and refreshed when a manager opens Tilework | To show the server's real name to its own members on the server boards. Other servers only ever see its stand-in. |
| Each finished week's server standings: for each competing server, its place, score, how many members solved a daily there, and the name it was shown under | To keep the history of past weeks, such as a server's result last week. Worked out from plays; no player names or IDs. |
| The name of each server Tilework is opened in, read from Discord as someone opens it there | So the operator can see which servers use Tilework, how much, and help them. Only that one server's name, never the others you're in. It isn't shown to other servers. |
| The ID of the daily results message the app posts in a channel | To update that one message during the day instead of posting a new one. |
| Badges: which badges you and the servers you play in have earned (such as Alpha tester), and when, and which one you chose to show by your name | To show you your collection, and one badge by your name on leaderboards, live play, result cards and result posts; a server's show in its hub. They are worked out from your plays. |
| Your Tilework preferences: games you pinned, whether you show your times on the Everyone leaderboard, whether you let others watch your solves, and which announcements you have dismissed | To show the hub and leaderboards the way you set them. |
| Feedback you send (from Send feedback or `/feedback`): its type, your message, the game and server it came from, and the app version | To read it and fix or improve Tilework. A copy is posted to a private Discord channel that only the operator can see, so it is read quickly. |

When you sign in, Tilework asks Discord for four permissions: `identify` (who you
are), `guilds` (which servers you are in), `guilds.members.read` (your roles in a
server) and `rpc.activities.write` (your activity status). `guilds` and
`guilds.members.read` are only used to check whether you can manage Tilework's
settings in a server, and to read the name of the server you opened Tilework in (and its
icon, when a manager turns on Server vs server). We do not store your server list or your
roles.
`rpc.activities.write` lets Tilework set your Discord activity status while it is open,
for example "Playing Tilework · Sudoku · Expert daily". It can only write that status,
not read anyone's. If you decline it, Tilework works the same without the status.

---

## 3. What we do not store

- **Message content.** Tilework has no access to your messages and does not request
  the Message Content Intent.
- Email addresses, real names, phone numbers or payment information. Tilework has no
  paid features.
- Your IP address. Sign-in is rate limited by IP address in memory only; it is never
  written to our database.
- Voice data, presence, or server member lists. The app uses no privileged Gateway
  Intents. It sets your own activity status while you play (see above) but never reads
  or stores anyone's.

---

## 4. What other people can see

Tilework is a social game, so some of what we store is shown to others:

- **Server leaderboards** show your name, avatar, time and hints to people in the
  server where you played. The **Everyone** leaderboard, across all servers, only shows
  you if you turn it on (it starts off, and you can turn it off again at any time). On it,
  players in other servers see your time and hints under a made-up name worked out from
  your user ID, without your avatar or ID, and the badge you show (you can choose to show none); people in a server where you've played see your
  name, as they do on that server's board.
- **Replays of top solves**, only if you turn on "Let others watch my solves" (it starts off, and
  you can turn it off again at any time). When you finish a daily in the top 3 of a leaderboard,
  people who can see that leaderboard can watch the replay for one day, the day after, under the
  name they see for you there. A co-op replay needs everyone in the group to have it on.
- **People in the same voice channel** can see that you have a puzzle open and how far
  along you are, and once they have finished the same daily they can watch your board,
  shown in your board theme if you have one on.
- **Playing together:** the people in your group see your name and avatar and the
  board you share. While Tilework is open, people with it open in the same channel can
  see that you're there (so they can invite you to a group or a team); this is kept in
  memory only. A team's name and members are shown only to people in that server. On the
  co-op leaderboards a group shows under its team name in its own server, otherwise under
  its members' names (made-up names on the Everyone board, as for solo times).
- **Result posts** in a channel show the names, times and hints of people who finished
  that day's puzzles there.
- **Server vs server boards**, if your server's managers turn it on, show other
  servers a stand-in for your server (like "Server #4F2A"), never its name or icon, how
  many members solved a daily there that week, and its scores. Your plays count toward those scores, but your name, avatar and times are not
  shown. In a very small server, the numbers can reflect what one or two people played.
- **Server managers** can see that server's settings and who last changed them.
- **Your activity status**, while Tilework is open, shows which puzzle you're on to
  whoever can see your status under your Discord privacy settings.
- **When you share a result** (Post to channel, or Challenge a friend), you choose where
  it goes in Discord's share window. Tilework uploads your result image, in your card
  frame if you have one on, to Discord for it, using your Discord sign-in for that one
  request without storing it. Someone who
  opens your challenge link sees your name as the person who sent it.

- **When you share an exported replay** (Post to channel, or Open in browser), Tilework uploads
  the moving picture to Discord in the same way, and anyone with its link can open it. We make one
  only when you ask for it.

Result images don't show the answers to a daily puzzle while that day's puzzle can still be
played, only progress and times. Once the day is over, and for anytime puzzles, yours shows your
finished board, and a replay of a daily can be exported.

---

## 5. Who processes your data

We do not sell, rent or trade personal data. It is processed by:

| Provider | Role |
|---|---|
| Discord, Inc. | The platform Tilework runs on. Sign-in, avatars and messages the app posts are handled by Discord under [Discord's Privacy Policy](https://discord.com/privacy). |
| Railway Corporation | Hosts the app and its PostgreSQL database in the United States, under a Data Processing Addendum. Databases are encrypted at rest. |

We may also disclose data where the law requires it.

---

## 6. How long we keep it

| Data | Retention |
|---|---|
| Your profile, plays, rewards, purchases and badges | While Tilework operates, so your history, streaks, badges, items and leaderboard entries keep working. Badges are permanent and never reset by a season. Deleted on request (section 8). |
| Encrypted Discord access token | Until it expires, and replaced each time you sign in. |
| Replays | A replay nobody keeps is deleted at the next daily reset (midnight UTC) after the puzzle. You can keep up to 10, and a kept replay stays until you let it go; a co-op replay stays while any member of the group keeps it. If you let others watch your solves, a daily solve in a leaderboard's top 3 stays one more day; if you turn it off, nobody else can watch it from then on and that extra day ends within the hour. A recording left on a puzzle that was never finished is deleted after 14 days. |
| Exported replays | The picture is deleted from our database 3 days after it's made. A short record that you made one (no picture) is kept with your plays, to count exports. Copies you share are held by Discord. |
| Teams | While Tilework operates, so a team's past times keep their name. A disbanded team's name is no longer shown. Deleted on request, by a member or the server's managers. |
| Server settings | While the server uses Tilework, or until its managers ask us to remove them. |
| Server names | While Tilework operates, and updated when a server is renamed. Removed on a server manager's request. |
| Weekly server standings | While Tilework operates, as the history of past weeks. Removed on a server manager's request. |
| Feedback | Up to 2 years, so we can follow problems and ideas over time. Deleted on request. |
| Application logs | Short-lived; they rotate with the hosting provider. |

**About the alpha.** Tilework is currently in alpha. At full launch, balances, streaks
and leaderboards start fresh. The alpha's records are kept, not shown, so alpha badges
stay accurate and we can tune the game; they are covered by this policy and can be
deleted on request like everything else. Alpha badges are awarded as you play, and kept
after launch, and so is everything you buy in the shop.

Statistics we keep beyond these periods are aggregated and contain no user IDs.

---

## 7. Legal basis

Where the GDPR or UK GDPR applies, we process personal data because it is necessary to
provide the game you chose to play, and on the basis of our **legitimate interest** in
running fair leaderboards and a working service. We process the minimum needed for
that. You may object at any time using the contact above.

---

## 8. Your rights, and how to use them

You can ask us for a copy of your data, to correct it, to delete it, or to restrict how
we use it. Email **me@noita.dev** with your Discord user ID. We may ask you to confirm
the account is yours, for example by messaging us on Discord from that account.

We respond within 30 days. Repeated or excessive requests may be refused or rate
limited. If you are in the EU or UK, you can also complain to your local data
protection authority.

**What deletion removes:** your profile, your plays, your rewards, your purchases, your
exported replays, your feedback and your stored access token. You disappear from all leaderboards. Results already posted in Discord
channels are messages stored by Discord; the app edits them during the day they were
posted but does not keep them afterwards.

**What a copy contains:** your profile, your plays, your reward entries, your purchases
and your feedback, as a JSON file.

---

## 9. Children

Discord requires users to be at least 13, or older where local law sets a higher age.
Tilework is not directed at children under that age. If you believe a child's data has
been collected, contact us and we will delete it.

---

## 10. Security

Data is held in a private PostgreSQL database with access restricted to the operator.
Connections are encrypted in transit and the database is encrypted at rest by our
hosting provider. Discord access tokens are additionally encrypted with AES-256-GCM.
Credentials are kept in environment variables, never in source control. No system is
perfectly secure, but we take reasonable measures to protect what we hold.

---

## 11. International transfers

Tilework is hosted in the United States. If you use it from elsewhere, your data is
transferred to and processed there, under the safeguards in our hosting provider's
Data Processing Addendum.

---

## 12. Changes

We may update this policy as Tilework changes. The "Last updated" date will change,
and significant changes will be announced in the app.

---

## 13. Contact

**me@noita.dev**
