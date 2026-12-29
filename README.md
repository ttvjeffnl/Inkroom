# Inkroom

A private chat and voice app for you and your friends, hosted on your own PC.

The host runs one small program. Everyone else opens a web page. Messages, files, voice and screen shares are encrypted in the browser before they leave your device.

It's made for a small group of people who know each other, not for public communities. There's no company account, no ads, no tracking and nothing to pay for Inkroom itself.

If you've used Discord, you'll know your way around. Inkroom is a separate project with its own code and artwork, and isn't affiliated with Discord.

![A server in Inkroom](screenshot.png)

## Features

**Chat**

- Servers with text channels, voice channels, forums and threads
- Direct messages and group chats
- Replies, reactions, edits, pins, forwarding, polls and search
- File, picture and video sharing
- Formatting, coloured text, spoilers, custom emoji and GIFs
- Timestamps that show in each reader's own time zone
- Scheduled messages and disappearing history
- Slash commands and simple queues for taking turns

**People and servers**

- Friends list, profiles and online status
- Server folders, events, server tags and XP levels
- Roles with permissions per channel

**Appearance**

Light, Ash, Dark and Onyx, a set of colour themes, and an editor for making your own.

**Activities**

There are also some built-in activities and games, plus shared drawing, for when you want something to do while you talk.

## Voice and screen sharing

- Voice channels and calls, with push to talk and a volume slider for each person
- Noise suppression that runs on your own computer
- Screen sharing with sound, from 720p at 30 fps up to 1440p at 60 fps
- Optional stream previews, off by default
- Connection details with a ping graph

Voice and screen sharing need a Chromium-based browser, such as Chrome, Edge or Brave.

Everything goes through the host's server rather than directly between people, so nobody in a call sees anyone else's IP address. The downside is that the host's upload speed matters: each person watching a stream gets their own copy. Tailscale Funnel also has its own bandwidth limits, so high quality streams may not always hold up.

## Security

Encryption happens in the browser using the Web Crypto API. The server stores and passes on encrypted data and doesn't have the keys to read it.

| Used for | Method |
|---|---|
| Messages, files, voice and screen | AES-256-GCM |
| Keys from passwords | PBKDF2-SHA-256, 600,000 iterations |
| Direct message key exchange | ECDH P-256 |
| Separate keys for separate jobs | HKDF-SHA-256 |

**Keys**

- Every server has its own key, shared only with its members. When someone leaves, it's replaced.
- Private and age-restricted channels have separate keys.
- Direct messages use a key that only the two people can work out.
- Invite codes carry the keys a new member needs, locked with the code. The server never sees the code.
- Calls and screen shares use keys made for that call only, so they can't be opened later with a stolen account key.

**The page**

Only Inkroom's own scripts are allowed to run, and it won't load inside another site's frame.

**Accounts**

- Passwords are at least 12 characters, common ones are refused, and they're never sent to the server.
- Two-step sign-in with an authenticator app or passkey, plus recovery codes.
- You can see your signed-in devices and sign them out. Device names are encrypted.
- Too many wrong password attempts get blocked for a while.

**Files**

Location, camera, author and similar hidden details are removed from photos, videos, audio, Office documents and PDFs before upload. If a file can't be cleaned, you're asked first.

**Admin access**

The admin tools only work with the host account *and* from the server computer itself. If that account is ever lost, create an empty file called `new-host.txt` in the `data` folder, then sign in on the server computer with the account that should take over.

### Check who you're talking to

The server is what passes public keys between people, so a tampered server could slip in its own. To rule that out, click the lock at the top of a direct message and compare the security code with your friend by phone or in person. Inkroom warns you if it changes later.

## Limits

Worth knowing before you rely on it:

- It hasn't had an independent security audit.
- The server can see who signs in and when, who is in which server, and when things were sent and how big they are.
- Games aren't end-to-end encrypted, because the server runs them.
- There's no forward secrecy like Signal has. Someone with a key and the stored data can read what that key protects.
- You're trusting whoever controls the web page. Turn on two-step sign-in for the account that hosts it.
- Cleaning a file removes hidden details, not what's visible in it. Other file types, such as ZIP, are sent as they are, and file names are kept unless you turn on renaming.
- Nothing stops someone in the conversation from taking a screenshot.

Found a security problem? Please report it privately instead of opening a public issue.

## Hosting your own

You need a Windows PC, a free [Tailscale](https://tailscale.com) account and a place to put one HTML file, such as GitHub Pages.

1. Unzip Inkroom and run `InkroomServer.exe`. It isn't signed, so Windows may warn you. Your browser opens `http://localhost:8787`, and the first account you make is the host.
2. Install Tailscale and run this in an administrator command prompt. It prints your server address.

   ```
   tailscale funnel --bg 8787
   ```

3. Upload `site/index.html` to a repository and turn on GitHub Pages.
4. Make an invite code in the Admin panel and send it privately, along with this link:

   ```
   https://YOURNAME.github.io/Inkroom/#https://YOUR-SERVER-ADDRESS
   ```

Friends don't need to install anything. Keep the server window open while people are using it.

**Backups:** pick a folder in the Admin panel and Inkroom can back up daily.

**Updating:** close the server, replace `InkroomServer.exe` and `data\site\index.html`, upload the new page, and start it again. Leave the rest of the `data` folder alone.

## Building from source

Needs Go 1.22 or newer, Python 3, Node.js and Bash. From the `client` folder in the source:

```
bash mk.sh
```

Tests run with `go test .` in the folder with the Go files.

## Credits

Noise suppression uses [GTCRN](https://github.com/Xiaobin-Rong/gtcrn) (MIT) and [RNNoise](https://github.com/xiph/rnnoise) (BSD), packaged with [web-noise-suppressor](https://github.com/sapphi-red/web-noise-suppressor) (MIT).
