# Security notes

This file says what Unspoken Here protects (the channels on kanal.unspokenhere.com), what it does not, and why. It has not been audited by anyone outside the project. Do not rely on it where a mistake could put someone in danger.

## Who it is meant to protect

The **writer**: someone who wants to tell an organisation something without being identified, and who wants an answer.

## What we assume about attackers

| Attacker | Can do | Protected? |
| --- | --- | --- |
| Someone who steals or subpoenas the database | Read every row | Yes for content: only ciphertext, sealed keys and token hashes are stored. No names, e-mails or addresses exist to hand over. |
| A curious server operator (reads, does not change code) | Read the database and logs | Yes for content. Sees times, counts, rough sizes and status labels. |
| The server swapping the channel's key for its own | Answer with a different key | Yes, if the writer used the original link or QR: the identity key's fingerprint after `#` is checked in the browser, and every encryption key must carry that identity key's signature. |
| The server giving a team member a private key it knows | Seal its own key next to a validly signed public key | Yes: the member's browser checks that each delivered private key matches its signed public key. |
| The server editing, moving or reordering stored messages or files | Change rows | Detected: each message authenticates its conversation, direction, number and epoch; each file is tied to its message by a hash. |
| A team member who was removed | Keeps whatever keys they had | New messages: yes, the keys are renewed and the server accepts only the current one. Old messages: only as long as the server refuses them the ciphertext. |
| The channel trying to learn which invited person wrote | Compare tickets with invitations | Yes: the ticket was signed blindly. Limited by the size of the crowd, see below. |
| Someone on the same network as the writer | See that the site was visited | Content yes (TLS). The visit itself no. |
| The channel | Read what was written to them | They cannot learn who wrote it from this system. They can from the content, if the writer gives themselves away. |
| A server operator who changes the JavaScript | Ship code that leaks keys | **No.** See below. |
| Someone with access to the writer's device | Read browser history, see the page | **Mostly no.** Quick exit forgets the conversation in that browser and replaces the page, but can't clean the history. |

## What the server stores

In short:

- Readable: channel name, description, guiding questions and reply hint (public anyway), public keys and signatures, timestamps, message counters, conversation status and label, the running totals for the numbers page, used tickets, file sizes rounded up.
- Not readable: message text, photos, voice messages, private keys, team members' names.
- Never stored: IP addresses, user agents, e-mail addresses, the codes themselves, the login tokens (only their SHA-256), the time a ticket was used.

An automated test checks this on every run by searching the raw database files for known messages, codes, tokens, private keys and names.

## Construction

- **Codes**: random, Crockford base32. Writer 80 bits, team member 120 bits. Because they are random and long, a fast derivation (HKDF-SHA-256) is enough; there is no human-chosen password to stretch. `HKDF(code, "auth")` is the login token, `HKDF(code, "wrap")` an AES-256-GCM key that seals private keys.
- **Identity key**: ECDSA P-256 with SHA-256. Signs three kinds of sentences, each starting with its kind so one can't be passed off as another: "this is epoch key number N", "this key belongs to a team member", "this is our ticket key".
- **Key agreement**: ECDH P-256 between the writer's per-conversation key and the channel's epoch key, then HKDF-SHA-256 with both public keys, the conversation id and the epoch number.
- **Sealing to a member**: a one-time ECDH key, HKDF, AES-256-GCM.
- **Messages**: UTF-8 JSON, length-prefixed, padded to a multiple of 256 bytes, AES-256-GCM with a random 96-bit nonce. Associated data: version, conversation id, direction, sequence number, epoch.
- **Files**: random AES-256-GCM key per file, padded to a multiple of 32 KB. Key and SHA-256 of the ciphertext travel inside the message.
- **Tickets**: Chaum's blind signature over RSA-2048 with a full-domain hash (SHA-256 stretched by MGF1) bound to the channel id. Implemented with BigInt; not constant-time.
- **Witness links**: the writer sends the channel, encrypted, the hash of a random secret and gives the secret to the witness. The witness's first message, encrypted, names the first conversation and shows the secret. The channel's browser confirms the link by finding the hash. The server sees none of it.
- **Deliver later**: enforced by the server, which holds only ciphertext. The channel is later shown the release time in place of the writing time.

## Known limits

1. **Web-delivered code.** The browser loads the code from the server on every visit. A compromised or coerced server can ship code that leaks keys to chosen visitors. This is the main weakness of every browser-based encrypted tool. What is done about it: no build step, a published hash of every file, an outside check that runs on a schedule. Because the source is not public, visitors can compare fingerprints with each other but can't rebuild the site themselves; publishing the source would make the check stronger. What that achieves: changing the code for everyone gets noticed. What it does not: changing it for one targeted visitor. Only an installed client or a browser extension that pins the hashes closes that gap.
2. **A code opens what it was made for, including the past.** Coming back from any device with nothing but a code means the code must be able to open the stored history. So there is no forward secrecy against a stolen code. What limits the damage: messages can delete themselves, closed conversations are deleted, a member's code can be removed and the keys renewed, a member can change their own code.
3. **Key renewal has edges.** A removed member keeps the old key. They can't fetch anything any more, but if they also get hold of the database they can read what was written before the renewal. The server could also hide a renewal from a writer; then that writer's messages are refused, not misdirected. And the server could show the admin a removed member as still present; the admin sees the list of names before each renewal.
4. **The admin's code is the root.** It unlocks the identity key. If it leaks, open a new channel and print a new poster.
5. **Tickets hide you in a crowd, and the crowd can be small.** If three tickets exist and a verified report arrives, there are three candidates. The page says so while fewer than five exist. The network address at the moment of asking for a ticket and at the moment of writing is not stored, but the network in front of the server sees both. A ticket lives in one browser and can't be moved.
6. **Metadata.** The server sees when a conversation starts, when each message arrives, which side sent it, its padded size and whether a file came with it. Cloudflare, as the network in front, sees IP addresses even though the application does not store them. A writer who needs to hide the visit itself should use Tor Browser (not yet tested with this site).
7. **Voice change is light.** Lower and slower makes a voice harder to recognise by ear. It will not stop someone who analyses the recording. Background sounds and way of speaking stay.
8. **Photos show what they show.** The hidden data is removed; faces, rooms and screens in the picture are not.
9. **Dropped last messages.** Sequence numbers reveal gaps and reordering, but if the server silently withholds the newest messages, the reader can't tell.
10. **Quick exit is not a clean-up.** It can't remove earlier entries from the browser's history. A private window is safer on a watched device.
11. **Lost code means lost access.** There is no recovery, by design.
12. **Abuse.** Because nobody can read messages, moderation happens at the edges: rate limits per network per day, and the channel can close or block a conversation.
13. **P-256, RSA-2048, no post-quantum protection.** Chosen because browsers support them everywhere. Ciphertext recorded today could be read by someone with a large quantum computer later.

## Reporting a problem

Open an issue here for general questions. For a security problem, please ask for a private contact in an issue first and don't post details publicly. Please don't post details of an unfixed problem in public.
