# ConnectHub

ConnectHub is a Twitter (X) clone for mobile, built with React Native, Expo Router, Supabase and Redux Toolkit. It has a home timeline, tweet threads with replies, images and video in tweets, likes, retweets and bookmarks, profiles, and screens for lists, messages, notifications, search and settings. All server data flows through RTK Query endpoints backed by a custom Supabase base query.

> Status: work in progress. Auth, the home timeline, tweet detail with replies, likes, retweets, bookmarks, composing tweets and profile editing are connected to Supabase. Lists, messages and notifications have their UI, data helpers and RTK Query endpoints written but are not yet wired into their screens. Push notifications (OneSignal) are planned.

## Highlights

- **Full data layer in Redux Toolkit Query.** About 40 typed queries and mutations across auth, tweets, profiles, lists, messages and notifications, all running through one custom `baseQuerySupabase` so screens never call Supabase directly for feed data.
- **Batched interaction state.** The timeline loads tweets, then fetches reply counts and the viewer's likes, retweets and bookmarks for all visible tweet ids in a few batched queries instead of one request per tweet.
- **Relational schema for a real social app.** 19 Postgres tables in Supabase: profiles, follows, tweets, tweet media, hashtags, mentions, likes, retweets, bookmarks, lists with members and subscribers, conversations with participants, messages, message media, read receipts, notifications and user settings.
- **Media support.** Tweets render images and videos, with a full screen video player built on `expo-video`. Avatars and banners are picked with `expo-image-picker` and uploaded to Supabase Storage.

## Features

**Working with Supabase**
- Email and password sign up and login, with a profile row created on sign up
- Home timeline of tweets with author, time and media
- Like, retweet and bookmark (and undo), with reply counts
- Tweet detail screen with the reply thread
- Compose a new tweet
- Profile screen and edit profile (name, bio, avatar, banner)

**UI built, data layer ready**
- Lists (owned, subscribed, member of), create, edit, members and subscribers
- Direct and group messages
- Notifications with mark read and mark all read
- Search, settings and privacy screens, side drawer

## Tech stack

| Area | Tools |
| --- | --- |
| App | React Native 0.81, Expo SDK 54, Expo Router 6, TypeScript |
| State and data | Redux Toolkit, RTK Query, react-redux |
| Backend | Supabase (Auth, Postgres, Storage) |
| Styling | NativeWind 4 (Tailwind CSS 3), Inter font, lucide-react-native |
| Media | expo-image, expo-image-picker, expo-video, expo-video-thumbnails, expo-av |
| Navigation | Expo Router groups, React Navigation bottom tabs, custom drawer |

## Project structure

```
app/
  (auth)/          login, signup
  (app)/           home, search, lists, messages, notifications, profile, tweet detail
  (New)/           compose tweet, new message
  (settings)/      edit profile, privacy, notifications, messages, search settings
  (media)/         full screen video player
src/
  store/           Redux store, auth slice, RTK Query services (auth, tweets, profiles, messages, notifications, lists)
  lib/             Supabase client and data helpers (auth, tweets, profiles, lists, messages, notifications, storage, time)
  components/      primitives, cards (tweet, message, notification), screens, settings rows, drawer
  hooks/           typed Redux hooks
  types/types.tsx  all shared TypeScript types
db_code.txt        SQL for the Supabase schema
database.md        schema documentation
```

## Getting started

### Prerequisites

- Node.js 18 or newer
- Expo Go on a phone, or an Android or iOS emulator
- A Supabase project with the schema from `db_code.txt` applied and a public storage bucket named `media`

### Setup

```bash
git clone https://github.com/Junaid7200/ConnectHub.git
cd ConnectHub
npm install
```

Create a `.env` file in the project root:

```
EXPO_PUBLIC_SUPABASE_URL=
EXPO_PUBLIC_SUPABASE_ANON_KEY=
```

Start the app:

```bash
npx expo start
```

## Scripts

| Command | What it does |
| --- | --- |
| `npm start` | Start the Expo dev server |
| `npm run android` | Open on Android |
| `npm run ios` | Open on iOS |
| `npm run web` | Open in the browser |
| `npm run lint` | Run ESLint |

## Author

Syed Junaid Jaffery ([@Junaid7200](https://github.com/Junaid7200))
