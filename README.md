# Moova Plugin for Claude

Connect Claude to your authorized Moova workspace to analyze customer conversations, booking requests, and channel trends, and optionally review and approve shop updates using interactive confirmation cards.

## What This Plugin Includes

- **Moova Remote Connection** (`https://chatbot.withmoova.com/mcp`): Authenticates via OAuth 2.1 with PKCE and connects to a single workspace chosen by an authorized shop owner or manager.
- **Business Analysis Skill**: Guides Claude through reviewing chat volume, customer questions, booking requests, and channel trends across WhatsApp, Instagram, and Messenger.
- **Shop Management Skill**: Guides Claude through checking your current shop setup and presenting clear Before/After confirmation cards before any change is saved.

## Authentication and Permissions

When you connect Moova, Claude redirects you to sign in to your Moova account (`https://chatbot.withmoova.com`), pick one workspace, and choose your access level:

- **Read-only analytics**: View aggregate shop numbers, browse and search customer chats (with Arabic and English normalization), and review booking requests.
- **Optional contact privacy**: Hide customer phone numbers and email addresses from the connection at sign-in or anytime in Moova settings.
- **Optional shop management**: When enabled on the sign-in screen, inspect your shop setup and stage updates to knowledge cards, assistant instructions, reply style, menu items, delivery areas, and offers. Every update appears on an interactive confirmation card and nothing changes until you confirm.

Test conversations marked in your inbox are excluded from analytics, and you can disconnect or change permissions at any time from Moova Settings.

## Links

- Website: https://withmoova.com
- Privacy Policy: https://withmoova.com/privacy
- Terms of Service: https://withmoova.com/terms
- Support: https://withmoova.com/support
