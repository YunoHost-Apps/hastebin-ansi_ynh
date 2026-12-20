Hastebin ANSI is a minimal, no-account pastebin: open the page, paste, share a short link. No database is required — pastes live as files under the app data directory.

This is the Armbian fork of the classic Hastebin, rewritten in Go, which adds true ANSI color support: paste terminal output containing color or style escape sequences and it renders colored in the browser instead of as gibberish.

It ships the classic Hastebin HTTP API, so `cat something | curl -T - https://your.domain` style workflows keep working, and supports a "burn after reading" delete-after mode.
