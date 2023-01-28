##  Will you support Linux/MacOS/Android/iOS... ?
- Currently, I use only Windows so I don't have the motivation and time to support other platforms.
- Using MAUI, it is possible to support MacOS but you need to have a MacOS development environment (which I currently don't have).
- MAUI doesn't support Linux right now at all.
- Android version is technically possible, however, it is not a priority and it would need a substantial amount of work.

## Why did you make this instead of using [Miru](https://github.com/ThaUnknown/miru)?
- Miru looks great, but it doesn't do everything I want the way I want it to work. For example: MAL support.
- I searched a lot and there are not many alternatives, so I created one myself.

## How does the MAL integration work?
- MAL has API for developers, but its access is locked and under review. This application could break its Terms of Service.
- The way the integration works is basically emulating your browser.
- You log in normally using the in-app browser window (using any authentication scheme) and when the page redirects you back to MAL, the app will store your cookie and use it to send specific requests to MAL.
- This way, it is undetectable whether you are using a program or MAL directly as a human.
- Your account name and password are not stored, so stealing your credentials is impossible. The cookie has a specific lifetime and you can choose to delete it by disconnecting your account.

## Will you support other *-list service (e.g. AniList)?
- There are no plans to support other lists.

## What features are you planning to add?
See [Future work](https://github.com/dady8889/Aniwari/issues/2).