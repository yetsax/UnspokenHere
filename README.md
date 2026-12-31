<img src="brand/logo-mark.png?v=2" height="56" alt="">

# Unspoken Here

**Write anonymously.**

An anonymous, two-way contact channel for schools, workplaces and teams. It needs no app and no account, and the server cannot read what is written.

**Live:** [unspokenhere.com](https://unspokenhere.com) · [try the demo](https://unspokenhere.com/?lang=en&demo=school)

![An example inbox and someone writing on a phone](brand/cover.png?v=2)

A school counsellor, a works council or a student union opens a channel and hangs up a QR poster. Anyone who scans it can write without giving a name, an e-mail address or a phone number. They get a short code, and with it they can come back later, from any device, read the answer and keep talking. Messages, photos and voice messages are encrypted in the browser before they leave it. The server only ever stores ciphertext.

> This repository is the project page: what it does, how it is built, and its security model. The source code is private. All names, codes and messages in the pictures are made up.

## Highlights

- **End-to-end encrypted.** Messages, photos and voice messages are locked in the browser. The server stores and hands over ciphertext only.
- **The key's fingerprint travels in the link, after the `#`.** Browsers never send that part to a server, so not even the operator can swap the channel's key without the writer's browser noticing.
- **Verified, still anonymous.** One-time invitations become tickets the channel signs without seeing them (Chaum blind signatures): "one of ours", but not which one.
- **Media without hidden data.** Location, time and device data are stripped from photos before they leave the phone; voices are disguised.
- **Code fingerprint check.** `/check` hashes every file the browser runs. Anyone can compare that fingerprint with someone else's and with the one listed in [RELEASES.md](RELEASES.md), so a change in the served code gets noticed.
- **No account, no tracking.** No cookies, no analytics, no third-party requests, strict Content-Security-Policy.

## Why

Anonymous reporting tools tend to fall into two groups.

| | Easy to use | Two-way | Operator can't read it |
| --- | :---: | :---: | :---: |
| Feedback forms | ✓ | | |
| Whistleblowing systems for journalists | | ✓ | ✓ |
| **Unspoken Here** | ✓ | ✓ | ✓ |

Forms are easy but one-way, and whoever runs them reads everything. Systems built for journalists are strong but need Tor, servers and training. This project tries to be as easy as a form, as natural as a chat, and built so that the people running the server don't have to be trusted with what is written.

## What it does

### For the person who writes

| | |
| --- | --- |
| ![Writing on a phone](screenshots/04-writer-phone.png?v=2) | **No sign-up.** Scan, write, send. A code is shown; nothing else is asked.<br><br>**Come back anywhere.** The code opens the conversation on any device. Nobody, including the operator, can reset or recover it.<br><br>**Quick exit.** One tap blanks the page, forgets the conversation in that browser and puts another site in its place.<br><br>**Photos and voice.** Location, time and device data are stripped from photos before they leave the phone. Voice messages are played back lower and slower before sending. |
| ![A witness adding to a report](screenshots/17-witness-write.png?v=2) | **Witness link.** Let someone who saw it add their own account. The channel sees that the two reports belong together; the two writers can't read each other.<br><br>**Deliver later.** Hold a report for up to 90 days ("after I have left this school"). Until then the channel can't see that it exists.<br><br>**Status.** See whether the report was received, is being looked into, or is resolved. |

### Verified, still anonymous

![A ticket, ready](screenshots/15-ticket-ready.png?v=2)

Anonymous channels have one big weakness: anyone can write, including people who aren't part of the organisation. Here a channel can hand out one-time invitations. Each one turns into a ticket that the channel signs **without seeing it** (a Chaum blind signature). The writer then shows the ticket. The channel learns "this person is one of ours" and nothing about which one. The page warns while fewer than five tickets exist, because a small crowd is easy to guess from.

### For the channel

| | |
| --- | --- |
| ![Inbox with a witness report linked to the original](screenshots/18-witness-linked.png?v=2) | **Inbox** with status labels, close and block, and a link between a report and its witnesses.<br><br>**Set up in steps**, with a preview of what the writer will see. Templates for a school, a university, a workplace, a building, a club or a person bring questions that help people write. |
| ![Team](screenshots/12-team.png?v=2) | **Team access.** Every member has an own code. Removing someone kills their code and renews the channel's key, without reprinting the poster.<br><br>**Self-deleting messages** after 1, 7 or 30 days.<br><br>**Public numbers, optional.** How many wrote, how many got an answer, how fast. Numbers only, and nothing until five people have written. |
| ![Poster](screenshots/08-poster.png?v=2) | **Printable poster** with a QR code, in designs for a school, a workplace or a home, or plain. The QR code can also be saved as a file for your own poster. |

### For anyone who wants to check

| | |
| --- | --- |
| ![A tampered link is refused](screenshots/11-tampered-link.png?v=2) | **Tampered links are refused.** The QR code carries a fingerprint of the channel's key. If the server, or anyone in between, offers a different key, the page refuses before a single letter can be typed. |
| ![Code check](screenshots/10-check.png?v=2) | **Code fingerprint.** `/check` downloads every file of the site again and shows one fingerprint. Two people can compare that they got the same code, and anyone can compare it with the fingerprint listed in [RELEASES.md](RELEASES.md). |

Also: English, Turkish and German, light and dark, works on any phone browser.

## How it works

```mermaid
sequenceDiagram
    participant W as Writer's browser
    participant S as Server (sees only ciphertext)
    participant C as Channel's browser
    C->>S: identity key (public), encryption key + signature
    Note over C,S: the poster carries a fingerprint of the identity key
    W->>S: fetch channel
    S-->>W: keys and signature
    Note over W: checks fingerprint and signature,<br/>makes its own key pair and a code
    W->>S: sealed private key, sealed message
    C->>S: fetch messages
    S-->>C: ciphertext
    Note over C: ECDH + HKDF gives the same<br/>conversation key on both sides
    C->>S: sealed answer
    W->>S: (later, any device) code → token
    S-->>W: sealed key, ciphertext
```

| Piece | What it is |
| --- | --- |
| Code | 80 random bits for a writer, 120 for a team member. Turned by HKDF into a login token (the server stores only its hash) and a key that seals the private key. Never sent. |
| Identity key | ECDSA P-256 per channel. Its fingerprint is in the link. It signs, never encrypts. |
| Epoch key | The channel's ECDH P-256 encryption key. Replaceable; each one is signed by the identity key and sealed separately for each team member. |
| Conversation key | HKDF over ECDH(writer key, epoch key), per conversation and epoch. |
| Messages | Padded to 256-byte steps, AES-256-GCM. Conversation, direction, number and epoch are authenticated, so the server can't move, relabel or reorder them unnoticed. |
| Files | A random key per file, travelling inside the encrypted message, with a hash of the ciphertext. |
| Tickets | RSA-2048 blind signatures with a full-domain hash bound to the channel. |

Everything runs on the browser's own WebCrypto, apart from the blind-signature arithmetic, which WebCrypto doesn't offer.

## How it is tested

45 automated tests run on every change, against a real local server and real browsers:

- **The server is blind.** Known messages are sent through the system, then every file the database wrote to disk is read back and searched for the messages, codes, tokens, private keys and team names, in five encodings. The public channel name must be found, so the search is known to work. Nothing secret may be.
- **End to end in real browsers.** Owner, colleague, writer, witness and invited person, from opening a channel to removing a team member, including a photo that carries hidden location data and a recorded voice message.
- **Attacks.** Swapped keys, forged signatures, a private key that doesn't match its public key, reused tickets, messages moved between conversations, one changed byte in the served code.
- **Access control**, rate limits, deletion, self-deleting messages, delayed delivery, translations.

## Built with

Plain HTML, CSS and JavaScript modules with no build step and no framework; the browser's WebCrypto; Cloudflare Workers and D1; Node's test runner and Playwright. No cookies, no analytics, no third-party requests, strict Content-Security-Policy.

## Honest limits

The full list is in [SECURITY.md](SECURITY.md). The most important ones:

- Like every web app, the code comes from the server on every visit. A server that turned malicious could ship different code to chosen visitors.
- A code opens what it was made for, including the past, because coming back from any device needs that. Self-deleting messages and key renewal limit the damage.
- The server sees when messages arrive, roughly how large they are, and the status label.
- Encryption doesn't hide someone who gives themselves away in what they write.

## Status

Live since November 2026, with 45 automated tests. Not independently audited. If you run a counselling office, a student union or a works council and would like to try it, open an issue.

## More screenshots

| | | |
| --- | --- | --- |
| ![Home](screenshots/01-home.png?v=2) | ![A new channel with a preview](screenshots/02-new-channel.png?v=2) | ![Channel created](screenshots/03-channel-open.png?v=2) |
| ![Sent](screenshots/05-writer-sent.png?v=2) | ![Answer arrived](screenshots/07-writer-answer.png?v=2) | ![Photo attached](screenshots/19-photo-attached.png?v=2) |
| ![Invitations](screenshots/13-invitations.png?v=2) | ![How a ticket works](screenshots/14-ticket-how.png?v=2) | ![Writing as verified](screenshots/16-verified-write.png?v=2) |
| ![Turkish](screenshots/20-home-turkish.png?v=2) | ![Opening a channel, dark mode](screenshots/21-dark.png?v=2) | ![German](screenshots/24-home-german-phone.png?v=2) |
| ![How it works, dark](screenshots/22-how-it-works.png?v=2) | ![Inbox](screenshots/06-inbox.png?v=2) | ![Poster](screenshots/08-poster.png?v=2) |

## Two addresses, one service

[unspokenhere.com](https://unspokenhere.com) explains the service and has a demo to try: it encrypts for real in your browser, and nothing is sent or saved. The channels themselves run on [kanal.unspokenhere.com](https://kanal.unspokenhere.com) ("Kanal" is Turkish and German for "channel"), which opens in the language chosen on the front page.

The random one-to-one chat that used to be on unspokenhere.com was closed on 31 December 2026.

![unspokenhere.com](screenshots/23-unspokenhere-home.png?v=2)

---

**Source code is private; available to employers on request.**

[Türkçe özet](README.tr.md)
