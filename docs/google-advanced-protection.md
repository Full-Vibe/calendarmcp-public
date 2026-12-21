# Google Advanced Protection + CalendarMCP

Google Advanced Protection (GAP) **blocks sign-in to apps Google has not verified.** That breaks most "connect Claude to Google Calendar" tutorials. CalendarMCP is the only hosted calendar MCP that works with GAP: you share a calendar with our service account instead of signing in through Google.

## What GAP is

Google's strongest account security tier. Designed for journalists, activists, executives, IT admins, anyone who can be targeted. It requires a passkey or security key to sign in, and lets only Google's own apps and third-party apps Google has verified reach your data.

## Why OAuth breaks

When you authorize an unverified app through "Sign in with Google", Google checks your account. If GAP is on, it stops with `Error 400: policy_enforced`. There's no opt-in toggle for individual apps.

## The service-account flow

A **service account** is a Google identity that belongs to a Google Cloud project, not a person. You can share a Google Calendar with a service account just like you'd share it with a coworker. GAP does not block that. Sharing is a normal calendar feature.

You don't need a second Google account:

1. Open [calendarmcp.ai/setup/service-account](https://calendarmcp.ai/setup/service-account) and copy the service-account email it shows: `calendar-mcp@chromosome-474619.iam.gserviceaccount.com`.
2. In Google Calendar, open your calendar's **Settings and sharing → Share with specific people or groups** and add that email. Choose "Make changes to events" for read and write, or "See all event details" for read-only.
3. Back on the setup page, enter your calendar ID. For your main calendar, that's your Google email address.
4. Prove the calendar is yours: paste the one-time code (`cmcp-XXXX-XXXX`) into the calendar's description, or make it the title of an event on that calendar. You can delete it once CalendarMCP finds it.
5. Copy your API key. It's shown once, and it's also how you sign in to the dashboard, so keep it in a password manager.

Already have a CalendarMCP account? Choose **Add calendars → Share a calendar** on the dashboard, and the calendar joins your existing key.

Your API key now reads (and optionally writes) the GAP-protected calendar through the service account, no OAuth required.

## What it can do

| Tool | Works on SA-shared calendar? |
|------|------------------------------|
| `list_events` | ✅ |
| `get_event` | ✅ |
| `create_event` (no attendees) | ✅ |
| `create_event` with attendees | ❌ (Google blocks SA-driven invites) |
| `update_event` | ✅ |
| `update_event` attendees field | ❌ |
| `delete_event` | ✅ |
| `manage_attendees` | ❌ |
| `find_free_time` | ✅ |

If you need to send invites, connect a non-GAP Google account through Google sign-in and create those events there. Both connections sit on the same API key, so the agent can pick the right one based on whether attendees are involved.

## Why a service account is fine for GAP

GAP blocks third-party OAuth because OAuth can leak. A service account is different: there's no OAuth flow, no refresh token to phish, no user-visible "Grant access" button. You explicitly share specific calendars with a specific identity, and you can revoke any time from the calendar's share settings.

## Setup time

About 5 minutes. Most of it is clicking through Google's share dialog.
