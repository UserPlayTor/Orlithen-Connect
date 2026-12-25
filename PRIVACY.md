# Privacy

Orlithen Connect has no accounts, analytics, ads or Orlithen-run servers. Orlithen-Labs receives nothing from the app. Peer-to-peer isn't the same as anonymous, though, so here is who can see what.

| Who | Can see | Can't see |
| --- | --- | --- |
| Your contact | Your messages, the files you send, name, Orlithen ID, when you're online, and usually your IP address | Your other contacts |
| Anyone who has your ID | When you're online, and possibly your IP address. They can send a request. | Your name or messages, until you accept |
| n0's lookup service and relays | Your ID, IP address, when you're online, and for relayed links, which IDs talk and how much | Message content and names |
| People in a group with you | Your name, Orlithen ID, when you're online, usually your IP address, and what you write in the group | Your private chats and other contacts |
| A helper you chose | Who you wrote to through them, when, and roughly how much | What you wrote |
| GitHub | Your IP address, when the app checks for updates (you can turn this off in Settings). The Microsoft Store version never does this | Your ID, contacts, messages and files |
| Google and Orlithen-Labs, only if you send a report | What you put in the report form, and Google sees your IP address and may ask you to sign in | Anything you don't put in it |
| Others on your local network | That your ID is on this network | Message content and names |
| Orlithen-Labs | Nothing, unless you send a report | |

## In transit

Every connection is end-to-end encrypted and both sides prove their identity, using QUIC with TLS 1.3 as implemented by [iroh](https://iroh.computer). Your Orlithen ID is your public key, so whoever answers on it holds the matching secret key. Relays pass along traffic they can't decrypt.

Compare IDs over a call or in person before trusting a contact with anything sensitive. Encryption doesn't help if someone gave you the wrong ID.

## On your computer

Message text, names and nicknames are encrypted (XChaCha20-Poly1305) in the local database. The keys sit in Windows Credential Manager, or your system keyring on Linux.

This protects a copied database file. It doesn't protect against someone using your unlocked Windows account, or malware running in it. Contact IDs, times, message counts and delivery states aren't encrypted. Use BitLocker or device encryption for full protection of a lost laptop.

Uninstalling the Microsoft Store version deletes its database and settings from this computer. Files you saved to Downloads stay.

## Messages after they're sent

Editing and deleting for everyone ask the other person's app to do the same, once it's connected. They may have read, copied or exported the message before that, and a modified app could ignore the request.

Read receipts and typing are on by default. Switching one off in Settings works both ways. Your profile picture goes only to contacts you've accepted; it's shrunk to a small image first, which removes hidden details such as where a photo was taken.

A chat exported without a password can be read by anyone who gets the file. Notifications show message text unless you change that in Settings, so it can appear on a screen others can see.

## Files, previews and the cache

Automatic downloads are off until you turn them on, and then only fetch media from contacts you've accepted. Those files go into the app's own cache folder, unencrypted like files in Downloads. Thumbnails are encrypted there, in the same way as messages in the database. You can clear both under Storage & Performance.

Storage figures, memory use and activity are measured on your computer when you open that page. They aren't stored or sent anywhere. The app reads the clipboard only when you choose Paste.

Pinning, muting and marking as unread stay on the device where you do it.

## Several devices

A device you link gets your whole history and can read and write as you, so only link devices that are yours. The link code is random, works once and expires after ten minutes. Your devices sync over the same end-to-end encrypted connections as your chats, with no server storing anything.

Your main device holds your identity. Linked devices have keys of their own, on a list your main device signs. Your contacts receive that list, so they can tell how many devices you have, but not their names. While several are on, a contact's app connects to each, so it can learn the IP address of each.

Removing a device stops it from syncing, and contacts turn it away once they've received the new list. It can't erase what the device already has. If a device is stolen, remove it as soon as you can.

## Groups

Whoever makes a group is in charge of it: they alone invite, remove and rename. Everyone who joins learns the others' names and IDs and connects to them directly. An invitation shows only the group's name and size. Someone who is removed keeps what they already received.

## Helpers

A message held by a helper is signed with your identity and then encrypted with `age` (hybrid post-quantum) to a key only the recipient has. The helper deletes it once it's collected, or after 14 days. You choose who may help you, a helper has to turn helping on, and it only works between two people the helper has as contacts.

Unlike live connections, held messages don't have forward secrecy: someone who later stole the recipient's keys **and** had copied the sealed message could read it.

## Calls

Calls travel over the same encrypted connection and are never recorded by the app. The time and length of each call are saved in the conversation on both computers. The microphone is opened only while you're calling, in a call, or testing it in Settings. The camera and screen are off until you turn them on in a call, and answering a video call doesn't turn on your camera. When you share a screen or window, the other person sees everything on it, notifications included.

## Files

Files travel over the same encrypted connection and are never uploaded to a server. Nothing downloads until you click it. Received files go to your Downloads folder unencrypted, like any other download, and Windows marks them as coming from someone else. Treat them with the same care: encryption proves who sent a file, not that it's safe.

## Limits worth knowing

- **Recipients keep what you send.** They can copy, screenshot or share it. Removing a contact deletes only your copy.
- **Direct links reveal IP addresses** to each other. A trustworthy VPN hides yours.
- **Nobody can recover your identity.** Without a backup, losing the computer loses the ID and contacts.
- **Backups are as strong as their password.** They contain your secret keys.
- **This version hasn't had an independent security audit.** Don't rely on it where your safety depends on it.
