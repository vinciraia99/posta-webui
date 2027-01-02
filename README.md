<div align="center">

<img src="webui/web/public/icons/icon-192.png" width="96" alt="">

# Posta WebUI

**All your mailboxes in one fast, private webmail that runs on your own server.**

[![Build](https://github.com/vinciraia99/posta-webui/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/vinciraia99/posta-webui/actions/workflows/build.yml)
[![License: AGPL v3](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)
![Rust](https://img.shields.io/badge/server-Rust-orange.svg)
![React](https://img.shields.io/badge/web-React-61dafb.svg)
![Languages](https://img.shields.io/badge/languages-EN%20%C2%B7%20IT%20%C2%B7%20DE-green.svg)

**English** · [Italiano](#posta-webui-in-italiano)

<img src="docs/desktop.png" width="840" alt="All mailboxes, categories and an open message">

<img src="docs/dark.png" width="600" alt="The dark look"> <img src="docs/phone.png" width="173" alt="On a phone">

<sub>The mail in the pictures is invented.</sub>

</div>

> [!IMPORTANT]
> **Development continues at [andrea1999-wq/posta-webui](https://github.com/andrea1999-wq/posta-webui).** I work on Posta there now: new versions, fixes and issues are in that repository. This one stays as it is, at version 1.28.0, and gets no more updates.

Personal email for desktop and phone, in the browser or installed as an app. It works with any IMAP/SMTP mailbox: Gmail, Outlook,
iCloud, Yahoo, your own domain. Your mail stays where it is; Posta reads it, sorts it and shows it.

| | |
|---|---|
| 📥 **One place for everything** | all mailboxes, sent mail, drafts and stars together, with conversations |
| 🗂️ **Sorted by itself** | orders, bank, bills, travel… it learns from you, and nothing leaves the server |
| 🔎 **Search that answers at once** | filters by button or typed, and latest searches on every device |
| 🛡️ **Private** | tracking pixels stay out, remote images are up to you, fraud and viruses are checked |
| 📅 **Calendars** | Google, iCloud, Nextcloud and others, to read and edit |
| 🪶 **Light** | a single Rust program: 384 MB of memory are enough |

**Try it**, with Docker ([full guide](#installation)):

    git clone https://github.com/vinciraia99/posta-webui posta && cd posta

[Installation](#installation) · [Security](#security) · [Apps](#windows-linux-and-android-apps) · [Development](#development) · [License](#license)

## Where it comes from

This is a modified version of [posta-api](https://github.com/andrea1999-wq/posta-api) and [posta-webui](https://github.com/andrea1999-wq/posta-webui) by
andrea1999-wq, in turn derived from [Ratatoskr](https://github.com/magnuspihl/Ratatoskr) by Magnus Pihl. Server and web page are together here, and the look, search,
categories, small cache and much else have changed. The apps that go with it are [posta-windows](https://github.com/vinciraia99/posta-windows), for Windows and Linux,
and [posta-android](https://github.com/vinciraia99/posta-android).

It speaks English, German and Italian and follows the language of the device. Code comments are in English; log messages and command line are in Italian only.

## Everything it does

- **One-time codes** in a message can be copied with one tap.
- **Smart inbox**: people, notifications and newsletters are kept apart; you can correct the group of any sender.
- One view for all mailboxes, for starred messages, sent mail, drafts, spam and trash too, menu and list as wide as you drag them, two or three columns, preview lines as you like, conversations, search, touch gestures, light and dark look in the style of iOS and One UI.
- **Search**: latest searches, the same on every device, and contacts while you type. Filters as buttons or typed: `from:anna@example.com mailbox:work subject:hello has:attachment is:unread after:1/12/2026`, in English, Italian and German together
- **Categories**: work, orders, bank, bills, payslips, travel and more, in the menu. The server sorts the mail by itself, learning from what you receive
  and from your corrections; add your own with exact rules, delete the ones you don't need or turn it all off (Settings → Filters).
- **Starred by themselves**: words in the subject, in the text or in the sender, alone or combined, star arriving mail (Settings → Filters).
  Unread starred messages are counted in the menu and, on a phone, at the top. Rules work while a page is open or notifications are on;
  otherwise they catch up, on the latest 500 messages of each mailbox, the next time you open Posta.
- **Undo send**: messages wait before leaving, up to 10 minutes as you choose (10 seconds by default, or not at all), with a countdown to stop them. **Scheduled send**, snooze, drafts, text saved while you write, attachments, one signature for all mailboxes or one each.
- **Attachment size checked** as you add files, against the limit of the mailbox you send from
- **Files too big for a message** go to your own Google Drive or OneDrive, and the message carries a read-only link. Posta says so and asks before uploading
- **Suggested addresses** while you write, learnt from the mail you receive and send
- **Electronic invoices** read as a page, not as code: FatturaPA (also signed, `.p7m`), Peppol and XRechnung (UBL), Factur-X and ZUGFeRD (CII, also inside a PDF), Facturae, KSeF, ebInterface, Finvoice, ISDOC, NAV and e-arve. The server only shows what is written: it doesn't verify the signature
- **Download all** the attachments as a `.zip`, in a folder named after the message; PDFs can open as soon as they are downloaded
- **Attachments to read here**: attached messages (`.eml`), even one inside another, and PDFs on computers. **Print** or download as a PDF a message, or its whole conversation, from "More"
- **Know if a message was opened**, if you ask for it: for a single message (the eye next to "Attach files") or always, in the settings.
  Off by default. It is a hint, not proof: see [how it works](#knowing-whether-a-message-was-opened).
- **Unsubscribe** from newsletters that allow it, after asking you. The **Subscriptions** page lists who sends them to any of
  your mailboxes and how many, and moves everything a sender sent to the bin. Senders silent for a year aren't listed. The
  list is prepared in the background every half hour, so it's ready when you open it.
- Encrypted push notifications; by default they don't say who wrote or what, optionally they show sender, subject and the first lines.
- **Continue with Google** and **Continue with Microsoft**: you sign in on their site, with no app passwords.
- Adding a mailbox is easy: the address is enough. Common providers are built in (Gmail, Outlook, Microsoft 365, iCloud, Yahoo,
  Libero, Aruba, GMX…), for other domains the servers are found automatically; you can also type them in.
- **Calendars**: Google with the same button, CalDAV (iCloud, Yahoo, Infomaniak, Nextcloud, GMX…), both to read and edit; iCal addresses
  (Outlook and others) read-only. Invitations to send and to answer, reminders with their own settings, dragging, search, events made
  out of a mail, online meetings. Places are searched on OpenStreetMap and opened in Google Maps.
- **Signatures**: as many as needed, each with a name, for all the mailboxes or a single one, and a different one for replies. With pictures, ready-made layouts, one’s own
  templates and social icons. Pictures are resized and dragged, in messages too.
- **Certified mail (PEC)**: the original message takes the place of the provider's envelope, and receipts say in words what happened. The provider's signature isn't verified.
- **Export and import**: a whole mailbox, or one folder, in a ZIP of MBOX files that other programs read too, also with a password. Importing doesn't repeat what is
  already there, doesn't send alerts and keeps old mail below today's. While it imports, and only then, the file is on the server's disk.
- **Without the server**: a browser can keep the last days of mail (90 unless changed), with the attachments already opened, to read and search them when
  the server can't be reached. Each device turns it on by itself and sets days and space. The copy isn't encrypted and goes away on signing out.
- **Assistants**: Claude and others can use mail and calendars through MCP, each with its own key and permissions.
- **Check**: every message is checked by itself, once, when you open it: viruses (an antivirus is built in, and it can use your own ClamAV too) and signs of fraud.
  When the shield is orange or red the warning opens by itself, with the reasons; when it is green, touch it for the details.
- **Fingerprint or face**: passkeys in the browser, app lock on Android, Windows Hello on Windows.
- Windows, Linux and Android apps, with notifications taken directly from your own server.
- The same settings everywhere: they live on the server. Your mail stays in its original mailbox.

## Security

- **Sign-in**: password (scrypt, the obvious ones are refused), two-step verification with recovery codes, limits on
  attempts counted before the check. Whoever insists is blocked for longer and longer, from 15 minutes to a day, and you get an alert ([details](server/README.md#password-guessing)). A device is signed out after 30 days without use, and after 90 days in any case.
- **Recent activity**: every sign-in, failed attempt and change to security is listed with device and address. Your devices
  are notified of new sign-ins, changed passwords and of anyone who has the right password but not the code.
- **Passkeys** (WebAuthn): valid for this address only, so a look-alike site can't use them. The device has to verify who is
  using it, so they also replace the two steps; creating one takes password and code.
- **App lock**: after one minute (Android) or five (Windows) without use; not available on Linux. It stops someone who picks up an unlocked device,
  not someone who controls its system.
- **Message check**: nothing is sent to external services and no link is opened. It recognises known viruses and common
  tricks: a good result is no guarantee. Whether the sender is genuine is reported by the mailbox; if the mailbox doesn't do
  that check, a sender can try to write the result themselves, and this can't always be detected. The outcome is kept, encrypted,
  for each message and not for each sender: an address that was fine yesterday can be stolen or forged today.
- **Data**: mailbox passwords, the 2FA secret and outgoing mail are encrypted (AES-256-GCM). The mail itself stays in your mailboxes. For the categories the server keeps one small row
  per message (about 100 bytes: where it is, when it arrived, whether it was read, and keyed fingerprints of category and sender), never subject or text. It reads sender,
  subject and preview once, when a message arrives or, for older mail, while nobody is using Posta and the machine has little to do. What it learned is kept encrypted. Senders' pictures, if turned on, are kept encrypted in
  `icone.db` for a month, outside the backups too. Also encrypted: names and addresses of whom you
  exchange mail with, to suggest them while you write, and the check outcome, which may mention attachment names and sites. Anyone who has both
  the data folder and the key can read everything: keep them apart.
- **Messages**: every mail is treated as hostile. HTML is cleaned in a separate process, without keys and with time and
  memory limits; that process can't open files, use the network or start programs (seccomp). The result is shown in an
  isolated frame without scripts and without network.
- **Remote images** are blocked; Settings → Reading can show them always, except in spam, in the trash and when the sender looks forged. If you want them, the server downloads them: the sender doesn't see your address or your
  device, but can still tell that the message was opened, because an image can be made for a single recipient.
- **Ready before the click**: Posta learns which messages you usually open (sender, subject and preview, like the spam warning) and downloads the most likely new ones ahead,
  up to 15 at a time and 24 MB in all. Nothing is marked as read and no image is requested. What it learned is kept on disk as keyed fingerprints, separately for each user.
- **Spam warning**: a message in the inbox that looks like spam says so, with the reason; it is never moved. Posta looks at failed sender
  checks and disguised senders, and learns from what you mark as "It's spam" and "Not spam" (what you archive counts as good mail). It works
  on sender, subject and preview only, separately for each user, and nothing leaves the server. What it learned is kept on disk as keyed
  fingerprints, not words: whoever has both data and key could still check whether a given word is there. What assistants move doesn't teach
  it anything. It can be turned off or made to forget in Settings → Filters.
- **Tracking pixels** (Amazon, Google, Meta, Mailchimp, SendGrid and others, plus images that are clearly invisible) are not downloaded, not even when you
  show images, and the open message says who was behind them. On by default; it can be turned off in Settings → Reading. If you show images, one that doesn't
  state its size can only be recognised after loading it: then Posta warns you that it got through. A visible image from an unknown
  service can't be told apart from a photo, and links that pass through a tracking address still work as they are.
- **Opened messages**: only for the messages you choose, Posta keeps when and how many times they were opened, never by whom or
  from where. See [how it works](#knowing-whether-a-message-was-opened).
- **Calendars**: events are not written to disk; passwords and secret addresses are encrypted, and credentials only go to
  the service they were given for.
- **Assistants**: creating a key takes your password; keys are stored only as hashes and can be revoked one by one (or all at
  once by changing the password). Sending is a separate permission: your devices are notified and you have one minute to stop it. They can't
  delete messages permanently; with the permission to edit calendars they can delete events. Settings list what each assistant did, without subjects or texts. Whatever an assistant reads reaches whoever runs it, and a hostile mail can try to give it orders.
- **Network**: TLS with valid certificates only, no internal addresses, strict CSP, CSRF protection, requests started by
  other sites refused.

Found a problem? See [SECURITY.md](SECURITY.md).

Known limits: this is a personal project without an external audit; newsletters lose overlapping elements (`position`).
iCloud, Yahoo and others require an "app password". The Google and Microsoft buttons appear once whoever runs the server has
[turned them on](#google-and-microsoft-sign-in-optional); a company may not allow them. Google's app stays "unverified":
it warns you once per mailbox and once for calendars, and allows up to 100 accounts. For Gmail an app password works too. Calendar
reminders reach browsers, not the Android and PC apps yet; rules more complex than "every day, week, month or year" can be kept or replaced, not edited.

## Installation

**New here? [SETUP.md](SETUP.md) goes step by step**, from an empty server to the first mailbox. Below, the same in short and the rest.

You need a Linux server (x86_64 or ARM), your own address (for example `posta.example.com`) pointing to it, and an
HTTPS proxy. Your mailbox stays where it is: Posta reads it over IMAP and sends over SMTP, it is not a mail server.

### With Docker

    git clone https://github.com/vinciraia99/posta-webui posta && cd posta
    cp .env.example .env   # then write your own address in POSTA_INDIRIZZO
    mkdir -p dati segreti
    head -c 48 /dev/urandom | base64 > segreti/chiave
    sudo chown -R 10001:10001 dati segreti
    sudo chmod 700 dati segreti && sudo chmod 400 segreti/chiave
    sudo docker compose up -d

384 MB of RAM are enough. The image comes ready-made from `ghcr.io/vinciraia99/posta-webui` (`latest`, or a precise version such as `1.21.0`),
published only when all the tests pass. To update: `sudo docker compose pull`, then `sudo docker compose up -d`; whoever manages the server is told
in the settings, under Sign-in, when a new version is out. To build it from this code instead, a few minutes and a few GB of RAM: `sudo docker compose up -d --build`.

1. **Proxy**: Posta only listens on `127.0.0.1:8090`. In front of it goes a proxy on the same machine that handles HTTPS,
   forwards WebSockets, keeps `Host` and sets `X-Forwarded-For`. With Caddy this is all it takes:

       posta.example.com {
           reverse_proxy 127.0.0.1:8090
       }

   A fuller example is in `deploy/proxy/`, with a CrowdSec scenario. There must be exactly one proxy.
2. **First user**: open the address and register with the code printed in the log. After that, registration closes: other people join with an invitation from Settings, Users.

       sudo docker compose logs posta | grep 'codice di avvio'

3. **Mailboxes**: add them from the interface. Gmail, iCloud, Yahoo and others require an "app password".
4. **Sign-in**: turn on two-step verification or a passkey right away in the settings.

**Backups**: you need the database and `segreti/chiave`, kept in two different places. Without the key the mailbox passwords
can't be opened any more; anyone who has both can read everything. This makes a complete copy while Posta is running (the file
must not exist yet) and checks that it really opens with the current key:

    sudo docker compose exec posta /posta copia /dati/copia.db
    sudo docker compose exec posta /posta verifica /dati/copia.db

To restore it, with Posta stopped (the previous data stay next to it, as `posta.db.prima-…`). Messages that were waiting to be
sent may have left after the copy was made, so they don't leave again on their own: you find them in the outbox.

    sudo docker compose stop
    sudo docker compose run --rm posta ripristina /dati/copia.db
    sudo docker compose up -d

**Updating**: after making a backup, `git pull` and `sudo docker compose up -d --build`, or load the new image and `sudo docker compose up -d`.

To try it on your own PC without a proxy, set `POSTA_INDIRIZZO=http://localhost:8090`.

### On Proxmox, without Docker

Unpack `posta-server.tgz` from the [latest release](https://github.com/andrea1999-wq/posta-api/releases/latest) into an empty folder on the host and run
`create.sh` there (usage is at the top of the file). To update, copy the new `posta-server.tgz` into the container as `/root/posta-nuova.tgz` and run
`update.sh <version>`, from the same package, there: if the new version doesn't answer, the previous one comes back with its data. `create.sh` creates a Debian container with Posta as a restricted service, nginx for HTTPS and a firewall that isolates it
from the rest of the network: only the proxy can reach it. `test.sh`, run inside the container, checks it with fake data.

### Antivirus (optional)

In the Proxmox container, or on any Debian with the same service, `antivirus.sh` adds ClamAV without network or privileges:
it needs about 2.5 GB of RAM (`pct set <id> --memory 2560`). With Docker, mount the socket of your own `clamd` and set
`POSTA_ANTIVIRUS`.

None of this is required: a small antivirus is built in. It downloads the [YARA Forge](https://yarahq.github.io/) rules once a day and looks inside
archives, at macros that start by themselves and at scripts in PDFs. Files are read by a separate process without files or network, which takes about
50 MB while it works (170 MB for a few seconds a day, to prepare the rules), and nothing about your mail leaves the server. It knows fewer viruses than ClamAV,
which can work next to it. An attachment with a virus opens only after a confirmation.

### Google and Microsoft sign-in (optional)

Whoever runs the server does this once, with their own Google or Microsoft account; it's free. Users then only see the
"Continue with Google" and "Continue with Microsoft" buttons. In the steps, replace `posta.example.com` with your address.

**Google**

1. Open [Google Auth Platform](https://console.cloud.google.com/auth/overview) with your Google account, create a project (any
   name) and press "Get started".
2. App name: for example `Posta`. User support email and contact information: **your own address**. Google shows the support one to
   whoever signs in, so pick one you don't mind showing. It goes only there, never into Posta's files. Audience: **External**.
3. **Branding**: leave the logo empty (it would require verification) and fill in
   - home page `https://posta.example.com/informazioni`
   - privacy policy `https://posta.example.com/privacy`
   - terms of service `https://posta.example.com/condizioni`
   - authorized domain `example.com`, without the part before it

   Posta already serves the three pages.
4. **Audience**: press "Publish app" and confirm. While it stays in testing, Google disconnects the mailboxes every 7 days.
   You don't need verification for yourself and a few people you know, up to 100 accounts.
5. **Clients**: "Create client", type **Web application**, authorized redirect URI
   `https://posta.example.com/auth/google/ritorno`. Create it and download the JSON file right away: Google shows the secret only once.
   Keep it like a password.
6. For calendars, turn on two APIs in the same project: [Google Calendar API](https://console.cloud.google.com/apis/library/calendar-json.googleapis.com)
   and [CalDAV API](https://console.cloud.google.com/apis/library/caldav.googleapis.com). Mail doesn't need them.
7. To send big files as links, also turn on [Google Drive API](https://console.cloud.google.com/apis/library/drive.googleapis.com).
   Posta asks for `drive.file`: it only sees the files it creates. Then each user connects from Settings, Writing.

**Microsoft** (not tried with a real account yet)

1. Open [Entra, App registrations](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade) and press
   "New registration". You need a work account that may do this, or a personal one with Azure turned on.
2. Fill in the form like this and press "Register":

   | Field | What to put |
   |---|---|
   | Name | `Posta` |
   | Supported account types | **Any Entra ID Tenant + Personal Microsoft accounts** |
   | Redirect URI, the drop-down | **Public client/native (mobile & desktop)**, not "Web" |
   | Redirect URI, the address | `https://posta.example.com/auth/microsoft/ritorno` |

3. On the page that opens copy the application (client) ID. There is no secret.

Already registered without the address? Open the app, then "Manage", "Authentication", "Add Redirect URI",
"Mobile and desktop applications". Posta asks for its permissions at sign-in. If an organization wants them listed beforehand:
"API permissions", tab "Microsoft APIs", Microsoft Graph, "Delegated permissions", `IMAP.AccessAsUser.All`, `SMTP.Send` and `offline_access`.
For big files on OneDrive the permission is `Files.ReadWrite`, asked only when a user connects it: nothing to change in the registration.

**Turn them on, with Docker**

1. Put Google's file next to the key:

       sudo install -o 10001 -g 10001 -m 400 client_secret_*.json segreti/google.json

2. Next to `compose.yml` create this file, leaving out what you don't use:

   ```yaml
   # compose.override.yml
   services:
     posta:
       environment:
         POSTA_GOOGLE_FILE: /run/secrets/posta_google
         POSTA_MICROSOFT_ID: 00000000-0000-0000-0000-000000000000
       volumes:
         - ./segreti/google.json:/run/secrets/posta_google:ro
   ```

3. `sudo docker compose up -d`

**Turn them on, in the Proxmox container**

1. From the host: `pct push <id> client_secret_….json /etc/posta/google.json --perms 400`. The Microsoft ID goes in
   `/etc/posta/ambiente`, as `POSTA_MICROSOFT_ID=…`.
2. In the container, `systemctl edit posta` and add:

   ```ini
   [Service]
   LoadCredential=google:/etc/posta/google.json
   Environment=POSTA_GOOGLE_FILE=%d/google
   ```

3. `systemctl restart posta`

Then delete the file you downloaded.

**Signing in**: Mailboxes, "Add mailbox", "Continue with Google". Google warns that the app isn't verified, because it's yours: "Advanced",
then "Go to Posta". Leave every box ticked. It happens once per mailbox, and again if you change your Google password.

**Calendars**: Calendar, "Connect a calendar", Google, "Continue with Google". It's a separate permission, so it's asked separately
even if the mailbox is already connected. Calendars Google doesn't offer over CalDAV, such as some holidays, are left out.

**If Posta says it isn't set up properly**, or Google or Microsoft stop you:

| Code | What to fix |
|---|---|
| `redirect_uri_mismatch`, `AADSTS50011` | the redirect URI is missing or isn't identical |
| `AADSTS7000218` | the redirect URI is under "Web" instead of "Mobile and desktop applications" |
| `invalid_client`, `AADSTS700016` | wrong ID or secret, or the app doesn't accept every kind of account |
| `accessNotConfigured` | one of the two calendar APIs is off, and the message says which: Settings, Sign-in has the steps and opens the right project; once turned on, they can take a few minutes |

### Settings

| Variable | Meaning | Default |
|---|---|---|
| `POSTA_INDIRIZZO` | public address, `https://…` | `http://localhost:port` |
| `POSTA_CHIAVE_FILE` / `POSTA_CHIAVE` | master key, at least 32 random characters | required |
| `POSTA_ASCOLTO` | listening address and port | `127.0.0.1:8080` |
| `POSTA_DATI`, `POSTA_WEB` | data folder, interface folder | `./dati`, `./dist/web` |
| `POSTA_REGISTRAZIONE` | `chiusa` (closed), `primo` (first user only, with a code), `aperta` (open) | `chiusa` |
| `POSTA_PROXY` | `1` if there is exactly one trusted proxy in front | no |
| `POSTA_HOST_INTERNI` | `1` to allow mail servers on the internal network | no |
| `POSTA_VIRUS` | the built-in antivirus; 0 turns it off | 1 |
| `POSTA_ABUSE_CHIAVE` | free key of [abuse.ch](https://auth.abuse.ch/): fingerprints of known viruses (MalwareBazaar) and sites that spread them (URLhaus) | none |
| `POSTA_ANTIVIRUS` | `clamd` socket, to use ClamAV as well | none |
| `POSTA_GOOGLE_FILE`, `POSTA_MICROSOFT_ID` | turn on [sign-in with Google and Microsoft](#google-and-microsoft-sign-in-optional) | off |
| `POSTA_MAX_MESSAGGIO_MB`, `POSTA_MAX_ALLEGATI_MB` | maximum sizes of messages and attachments | 50, 25 |
| `POSTA_CACHE_MB` | room for the small cache (`cache.db`): messages opened or arrived in the last day, their pictures, the rows of the lists and repeated searches, encrypted; when full, what is used least goes; 0 turns it off and deletes it | 150 |
| `POSTA_LUOGHI` | the service that finds places and addresses while writing an event, compatible with Photon, `https://…`; 0 turns it off | `https://photon.komoot.io/api/` |
| `POSTA_PUSH_CONTATTO` | contact given to the browsers' push services, `https://…` or `mailto:…` | the public address |
| `POSTA_DIARIO` | `debug` for a more detailed log | normal |

`posta reimposta <user>` creates a new password and removes the second factor and passkeys for someone who is locked out;
`posta copia <file>` copies the database, `posta verifica <file>` checks a copy, `posta ripristina <file>` puts it back.

## Knowing whether a message was opened

Posta asks at every send: no, yes but hidden, or yes with a line at the end of the message that tells the recipient. If you turn the question off in Settings, Writing, messages leave without it, and the eye at the bottom of the composer adds it to that message only. In Sent, an
open eye means that the message was opened and a crossed-out one that no opening is known; inside the message you find when and how many times. **Read pixels**, in the menu, lists all the messages sent this way.

**How it works.** The message carries an invisible 1×1 image (a "tracking pixel") with a random address of its own on your server,
`https://posta.example.com/i/….gif`. When the recipient's program shows the images it asks your server for it, and Posta notes the time.
It keeps only when and how many times, for a year at most, next to the subject and recipients of your message, encrypted: no network address and no program. Your proxy may still write them in its own log.

**Ask first.** In the European Union you normally need the recipient's consent *before* sending them such an image; telling them is not
enough. The [European guidelines](https://www.edpb.europa.eu/system/files/2024-10/edpb_guidelines_202302_technical_scope_art_53_eprivacydirective_v2_en_0.pdf)
name tracking pixels in emails explicitly, and so does the [Italian authority](https://www.garanteprivacy.it/temi/tracking-pixel); in Germany the rule is
[§ 25 TDDDG](https://www.gesetze-im-internet.de/ttdsg/__25.html). We found no clear exception for private individuals. This is not legal advice:
whoever uses the feature is responsible for it.

**What it can't tell you.** It is a hint, not proof:

- people who block images don't show up, even if they read the message;
- programs download images too: Apple Mail as soon as the message arrives, and the filters that check mail for viruses. What comes in the first
  two minutes (20 seconds for Gmail), from data centres and mail filters (`server/src/mail/networks.txt`), or from something that also follows a link
  nobody can press, doesn't count: Posta says "Downloaded automatically, maybe not read". Otherwise it says "Probably read", never more;
- there is one image per message: with several recipients you know that somebody opened it, not who;
- reading your own copy in Posta doesn't count, but in another program (Gmail, Spark…) it does;
- Posta blocks these images for its own users: a message read in a mailbox on the same server never shows as opened.

**The proxy.** `/i/*` must be reachable from anywhere. If your proxy only lets some countries in, make an exception for that path: Gmail and
others download images from their own servers, which are often elsewhere. Nothing else is served there, and a made-up address gets the same
empty image. In Caddy, inside the matcher that shuts the others out:

    not path_regexp ^/i/[A-Za-z0-9_-]{22}\.(gif|htm)$

**Be fair.** The recipient doesn't see the image but can find it. For business mail, the law may require you to tell them or to have
their consent first (in the EU, for example): in doubt, leave it off.

## Assistants (MCP)

The address is `https://…/mcp`; create the key in Settings, Assistants, and send it as `Authorization: Bearer posta_…`.
To use it from claude.ai the proxy must let in [Anthropic's addresses](https://platform.claude.com/docs/en/api/ip-addresses),
on that path only. From Claude Code:

    claude mcp add --transport http posta https://…/mcp --header "Authorization: Bearer posta_…"

## Windows, Linux and Android apps

They keep a connection open for notifications: no Google or Microsoft in between. Both are native, in Rust with Slint for Windows and Linux
and in Kotlin for Android: they have their own screens and only get the data from the server. A self-made certificate is accepted only after comparing its fingerprint.

- **Linux**: [download the AppImage](https://github.com/vinciraia99/posta-windows/releases/latest), make it executable and open it (Ubuntu 22.04, Debian 12 or newer).
- **Windows**: [download the installer](https://github.com/vinciraia99/posta-windows/releases/latest). It isn't signed with a paid certificate, so SmartScreen warns on first start.
- **Android**: [download the APK](https://github.com/vinciraia99/posta-android/releases/latest) and allow your browser to install apps.

On first start they ask for the address of your server: they contain no address, no account and no key. They then update themselves from
those pages, and only install what is signed with this project's key.

Without the apps you can still install Posta from the browser ("Add to Home Screen"), notifications included.

## Development

| Folder | What it is |
|---|---|
| [`server/`](server/README.md) | the server in Rust |
| [`server/tests/`](server/tests/README.md) | tests of the whole program |
| [`webui/`](webui/README.md) | the web interface in React |
| [`deploy/`](deploy/README.md) | proxy examples, installation without Docker, updates |
| [`docs/api/`](docs/api/README.md) | the server's API, call by call |

`cargo test` tests the parts of the server, `npm run test:e2e` the whole program against a fake mail server
(variables `POSTA_BIN`, `JAVA`, `GREENMAIL_JAR`; `RADICALE` for calendars), attacks included (`attacks.test.ts`).

The texts in the code are in Italian and are the keys of their translations, in `server/src/base/i18n.json`
and in the other repositories; the tests fail if one is missing.

## License

AGPL-3.0: you may use, change and redistribute it, also commercially, under the same license. Whoever offers a modified version
to others, even just over a network, must also offer its source code.

Derived from [Ratatoskr](https://github.com/magnuspihl/Ratatoskr): the interface is an adaptation of it, the server was rewritten.

---

# Posta WebUI, in italiano

[English](#posta-webui) · **Italiano**

> [!IMPORTANT]
> **Lo sviluppo continua su [andrea1999-wq/posta-webui](https://github.com/andrea1999-wq/posta-webui).** Ora lavoro a Posta lì: versioni nuove, correzioni e segnalazioni stanno in quella repo. Questa resta com'è, alla versione 1.28.0, e non riceve più aggiornamenti.

**Tutte le tue caselle in una webmail veloce e privata, che gira sul tuo server.**

Posta elettronica personale per PC e telefono, nel browser o installata come app. Funziona con qualsiasi casella IMAP/SMTP: Gmail,
Outlook, iCloud, Yahoo, il tuo dominio. Le mail restano dove sono; Posta le legge, le ordina e le mostra.

| | |
|---|---|
| 📥 **Tutto in un posto** | tutte le caselle, inviati, bozze e contrassegnate insieme, con le conversazioni |
| 🗂️ **Si ordina da sola** | acquisti, banca, bollette, viaggi… impara da te, e niente esce dal server |
| 🔎 **Ricerca immediata** | filtri con i pulsanti o scritti, e le ultime ricerche su ogni dispositivo |
| 🛡️ **Privata** | i pixel di tracciamento restano fuori, le immagini esterne le decidi tu, truffe e virus si controllano |
| 📅 **Calendari** | Google, iCloud, Nextcloud e altri, da leggere e modificare |
| 🪶 **Leggera** | un solo programma in Rust: bastano 384 MB di memoria |

**Per provarla**, con Docker ([guida completa](#installazione)):

    git clone https://github.com/vinciraia99/posta-webui posta && cd posta

[Installazione](#installazione) · [Sicurezza](#sicurezza) · [App](#app-per-windows-linux-e-android) · [Sviluppo](#sviluppo) · [Licenza](#licenza)

## Da dove viene

È una versione modificata di [posta-api](https://github.com/andrea1999-wq/posta-api) e [posta-webui](https://github.com/andrea1999-wq/posta-webui) di
andrea1999-wq, a loro volta derivate da [Ratatoskr](https://github.com/magnuspihl/Ratatoskr) di Magnus Pihl. Qui server e pagina web stanno insieme, e sono cambiati
aspetto, ricerca, categorie, cache e molto altro. Le app che la accompagnano sono [posta-windows](https://github.com/vinciraia99/posta-windows), per Windows e Linux,
e [posta-android](https://github.com/vinciraia99/posta-android).

Parla italiano, inglese e tedesco e segue la lingua del dispositivo. I commenti del codice sono in inglese; registro e riga di comando solo in italiano.

## Tutto quello che fa

- **Codici monouso**: quelli scritti in un messaggio si copiano con un tocco.
- **Posta smart**: persone, notifiche e newsletter separate; si può correggere il gruppo di un mittente.
- Vista unica di tutte le caselle, anche per contrassegnate, inviati, bozze, spam e cestino, larghezza di menu ed elenco da trascinare, due o tre colonne, righe di anteprima a scelta, conversazioni, ricerca, gesti sul telefono, aspetto chiaro e scuro in stile iOS e One UI.
- **Ricerca**: le ultime ricerche, uguali su tutti i dispositivi, e i contatti mentre scrivi. Filtri con i tasti o scritti: `da:anna@example.com casella:lavoro oggetto:ciao ha:allegato è:nonletto dopo:1/12/2026`, in italiano, inglese e tedesco insieme
- **Categorie**: lavoro, acquisti, banca, bollette, busta paga, viaggi e altre, nel menu. Il server divide le mail da solo, imparando da quelle che ricevi
  e dalle tue correzioni; se ne aggiungono altre con regole precise, si eliminano quelle che non servono o si spegne tutto (Impostazioni, Filtri).
- **Contrassegnate da sole**: parole nell'oggetto, nel testo o nel mittente, da sole o combinate, contrassegnano le mail in arrivo
  (Impostazioni → Filtri). Quante sono da leggere si vede nel menu e, sul telefono, in alto. Le regole lavorano mentre una pagina è aperta
  o le notifiche sono accese; altrimenti recuperano alla prossima apertura, sulle ultime 500 mail di ogni casella.
- **Annulla invio**: i messaggi aspettano prima di partire, fino a 10 minuti a scelta (di serie 10 secondi, oppure niente attesa), con un conto alla rovescia per fermarli. **Invio programmato**, posticipo dei messaggi, bozze, testo salvato mentre si scrive, allegati, una firma per tutte le caselle o una per ognuna.
- **Peso degli allegati controllato** mentre li aggiungi, secondo il limite della casella da cui spedisci
- **File troppo grandi per una mail**: vanno nel tuo Google Drive o OneDrive e nella mail resta un link di sola lettura. Posta lo spiega e lo chiede prima di caricare
- **Indirizzi suggeriti** mentre scrivi, presi dalla posta che ricevi e che mandi
- **Fatture elettroniche** da leggere come una pagina, non come codice: FatturaPA (anche firmata, `.p7m`), Peppol e XRechnung (UBL), Factur-X e ZUGFeRD (CII, anche dentro un PDF), Facturae, KSeF, ebInterface, Finvoice, ISDOC, NAV ed e-arve. Il server mostra solo ciò che c'è scritto: non controlla la firma
- **Scarica tutti** gli allegati in un `.zip`, in una cartella con l'oggetto della mail; i PDF possono aprirsi appena scaricati
- **Allegati da leggere qui**: messaggi allegati (`.eml`), anche uno dentro l'altro, e PDF sui computer. **Stampa** o scarica in PDF un messaggio, o tutta la conversazione, da "Altro"
- **Sapere se un messaggio è stato aperto**, se lo si chiede: per un solo messaggio (l'occhio accanto a "Allega file") o sempre, nelle
  impostazioni. Di serie è spento. È un indizio, non una prova: vedi [come funziona](#sapere-se-un-messaggio-è-stato-aperto).
- **Disiscrizione** dalle newsletter che la permettono, dopo averlo chiesto. La pagina **Iscrizioni** elenca chi ne manda in tutte le
  caselle, quante e da quando, e sposta nel cestino tutto ciò che ha mandato un mittente. Chi non scrive da un anno non compare.
  L'elenco si prepara da solo ogni mezz'ora, così è già pronto quando lo apri.
- Notifiche push cifrate; di serie non dicono chi ha scritto né che cosa, a scelta mostrano mittente, oggetto e inizio del messaggio.
- **Continua con Google** e **Continua con Microsoft**: si entra dal loro sito, senza password per le app.
- Aggiungere una casella è facile: basta l'indirizzo. I servizi più usati sono già pronti (Gmail, Outlook, Microsoft 365,
  iCloud, Yahoo, Libero, Aruba, GMX…), per gli altri domini trova da sola i server; si possono anche scrivere a mano.
- **Calendari**: Google con lo stesso pulsante e CalDAV (iCloud, Yahoo, Infomaniak, Nextcloud, GMX…), da leggere e modificare; indirizzi
  iCal (Outlook e altri) in sola lettura. Inviti da mandare e a cui rispondere, promemoria con le loro impostazioni, trascinamento,
  ricerca, eventi ricavati da una mail, riunioni online. I luoghi si cercano su OpenStreetMap e si aprono in Google Maps.
- **Firme**: quante ne servono, ognuna con un nome, per tutte le caselle o per una sola, e una diversa per le risposte. Con foto, disposizioni pronte, modelli propri
  e icone dei social. Le foto si ridimensionano e si trascinano, anche nei messaggi.
- **PEC**: il messaggio originale prende il posto della busta del gestore, e le ricevute dicono a parole che cosa è successo. La firma del gestore non è verificata.
- **Esportare e importare**: una casella intera, o una cartella, in uno ZIP di file MBOX che leggono anche altri programmi, volendo con una password. Importando, ciò
  che c'è già non si ripete, non arrivano avvisi e la posta vecchia resta sotto quella di oggi. Finché importa, e solo allora, il file sta sul disco del server.
- **Senza server**: un browser può tenere la posta degli ultimi giorni (90 se non li cambi), con gli allegati già aperti, per leggerla e cercarla quando il
  server non si raggiunge. Si accende su ogni dispositivo, che sceglie giorni e spazio. La copia non è cifrata e si cancella quando esci.
- **Assistenti**: Claude e altri possono usare posta e calendari via MCP, ognuno con la sua chiave e i suoi permessi.
- **Controlla**: ogni messaggio si controlla da solo, una volta, quando lo apri: virus (un antivirus è integrato, e può usare anche un ClamAV proprio) e segni di truffa.
  Se lo scudo è arancione o rosso l'avviso si apre da solo, con i motivi; se è verde i dettagli si vedono toccandolo.
- **Impronta o volto**: passkey nel browser, blocco dell'app su Android, Windows Hello su Windows.
- App per Windows, Linux e Android, con avvisi presi direttamente dal proprio server.
- Le stesse impostazioni ovunque: stanno sul server. La posta resta nella casella di origine.

## Sicurezza

- **Accesso**: password (scrypt, quelle ovvie sono rifiutate), verifica in due passaggi con codici di recupero, limiti ai
  tentativi contati prima della verifica. Chi insiste resta bloccato sempre più a lungo, da 15 minuti a un giorno, e arriva un avviso ([dettagli](server/README.md#chi-prova-a-indovinare-la-password)). Un dispositivo esce da solo dopo 30 giorni senza uso, e comunque dopo 90.
- **Attività recente**: ogni accesso, tentativo fallito e modifica alla sicurezza è in elenco, con dispositivo e indirizzo. I
  propri dispositivi ricevono un avviso per accessi nuovi, password cambiate e per chi ha la password giusta ma non il codice.
- **Passkey** (WebAuthn): valgono solo per questo indirizzo, quindi un sito che lo imita non le può usare. Il dispositivo
  deve verificare chi lo usa, perciò sostituiscono anche i due passaggi; per crearle servono password e codice.
- **Blocco delle app**: dopo un minuto (Android) o cinque (Windows) senza usarle; su Linux non c'è. Ferma chi prende in mano un dispositivo già
  sbloccato, non chi ne controlla il sistema.
- **Controllo dei messaggi**: niente va a servizi esterni e nessun collegamento viene aperto. Riconosce virus noti e trucchi
  comuni: un esito buono non è una garanzia. Che il mittente sia vero lo dice la casella; se la casella non fa questo
  controllo, chi spedisce può provare a scriverlo da sé, e non sempre lo si riconosce. L'esito resta salvato, cifrato, per ogni
  messaggio e non per mittente: un indirizzo a posto ieri può essere rubato o falsificato oggi.
- **Dati**: password delle caselle, segreto 2FA e posta in uscita sono cifrati (AES-256-GCM). Le mail restano nelle tue caselle. Per le categorie il server tiene una piccola riga
  per messaggio (circa 100 byte: dove si trova, quando è arrivato, se è letto e le impronte con chiave di categoria e mittente), mai oggetto o testo. Legge mittente,
  oggetto e anteprima una volta sola, quando il messaggio arriva o, per la posta vecchia, mentre nessuno usa Posta e la macchina ha poco da fare. Quello che ha imparato resta cifrato. Le foto dei mittenti, se accese,
  restano cifrate per un mese in `icone.db`, anche loro fuori dalle copie. Cifrati anche nomi e indirizzi delle
  persone con cui ti scrivi, per suggerirli mentre scrivi, e l'esito del controllo, che può citare nomi di allegati e siti. Chi ha sia la cartella dei dati sia la chiave può leggere tutto:
  vanno conservate separate.
- **Messaggi**: ogni mail è considerata ostile. L'HTML viene ripulito in un processo a parte, senza chiavi e con
  limiti di tempo e memoria; quel processo non può aprire file, usare la rete o avviare programmi (seccomp). Il risultato
  si vede in un riquadro isolato senza programmi e senza rete.
- **Immagini remote** bloccate; da Impostazioni → Lettura si possono mostrare sempre, tranne nello spam, nel cestino e quando il mittente sembra falso. Se le si vuole, le scarica il server: il mittente non vede indirizzo né dispositivo, ma può
  capire lo stesso che il messaggio è stato aperto, perché un'immagine può essere fatta apposta per un solo destinatario.
- **Pronte prima del clic**: Posta impara quali messaggi apri di solito (mittente, oggetto e anteprima, come l'avviso di spam) e scarica prima i nuovi più probabili,
  al massimo 15 per volta e 24 MB in tutto. Niente viene segnato come letto e nessuna immagine viene chiesta. Quello che ha imparato resta su disco come impronte con chiave, separate per ogni utente.
- **Avviso di spam**: un messaggio in arrivo che sembra spam lo dice, con il motivo; non viene mai spostato. Posta guarda i controlli del
  mittente falliti e i mittenti travestiti, e impara da ciò che segni con "È spam" e "Non è spam" (quello che archivi vale come posta buona).
  Usa solo mittente, oggetto e anteprima, separatamente per ogni utente, e niente esce dal server. Quello che ha imparato resta su disco come
  impronte con chiave, non come parole: chi ha sia i dati sia la chiave potrebbe comunque controllare se una certa parola c'è. Ciò che spostano
  gli assistenti non gli insegna niente. Si spegne o si azzera da Impostazioni → Filtri.
- **Pixel di tracciamento** (Amazon, Google, Meta, Mailchimp, SendGrid e altri, più le immagini chiaramente invisibili): non si scaricano, nemmeno
  mostrando le immagini, e il messaggio aperto dice chi c'era dietro. Acceso di serie, si spegne in Impostazioni → Lettura. Se si mostrano le immagini, una che
  non dichiara la misura si riconosce solo dopo averla caricata: allora Posta avvisa che è passata. Un'immagine visibile di un
  servizio sconosciuto non si distingue da una foto, e i link che passano da un indirizzo di tracciamento restano come sono.
- **Messaggi aperti**: solo per i messaggi che si scelgono, Posta conserva quando e quante volte sono stati aperti, mai da chi né da
  dove. Vedi [come funziona](#sapere-se-un-messaggio-è-stato-aperto).
- **Calendari**: gli eventi non vengono scritti su disco; password e indirizzi segreti sono cifrati e le credenziali vanno
  solo al servizio per cui sono state date.
- **Assistenti**: le chiavi si creano con la password, sono salvate solo come impronta e si revocano una per una (tutte,
  cambiando password). Spedire è un permesso a parte: i propri dispositivi ricevono un avviso e c'è un minuto per fermarlo.
  Non possono eliminare messaggi per sempre; con il permesso di modificare i calendari possono eliminare eventi. Nelle impostazioni c'è che cosa ha fatto ogni assistente, senza oggetti né testi. Ciò che un assistente legge arriva a chi lo gestisce, e una mail ostile può provare a dargli ordini.
- **Rete**: solo TLS con certificati validi, niente indirizzi interni, CSP severa, difese CSRF, rifiutate le richieste che
  partono da altri siti.

Trovato un problema? Vedi [SECURITY.md](SECURITY.md).

Limiti noti: è un progetto personale, senza una revisione esterna; le newsletter perdono gli elementi sovrapposti
(`position`). iCloud, Yahoo e altri vogliono una "password per le app". I pulsanti di Google e Microsoft compaiono quando chi
gestisce il server [li accende](#accesso-con-google-e-microsoft-facoltativo); un'azienda può non permetterli. L'app di Google resta
"non verificata": avvisa una volta per casella e una per i calendari, e vale fino a 100 account. Con Gmail va bene anche la password per le app.
I promemoria del calendario arrivano ai browser, non ancora alle app per Android e PC; le regole più complesse di "ogni giorno, settimana, mese o anno" si possono tenere o
sostituire, non modificare.

## Installazione

**È la prima volta? [SETUP.md](SETUP.md#installare-posta-passo-per-passo) va passo per passo**, da un server vuoto alla prima casella. Qui sotto lo stesso in breve, e il resto.

Servono un server Linux (x86_64 o ARM), un indirizzo proprio (per esempio `posta.example.com`) che punta lì e un proxy
HTTPS. La casella resta dov'è: Posta la legge via IMAP e spedisce via SMTP, non è un server di posta.

### Con Docker

    git clone https://github.com/vinciraia99/posta-webui posta && cd posta
    cp .env.example .env   # e si scrive il proprio indirizzo in POSTA_INDIRIZZO
    mkdir -p dati segreti
    head -c 48 /dev/urandom | base64 > segreti/chiave
    sudo chown -R 10001:10001 dati segreti
    sudo chmod 700 dati segreti && sudo chmod 400 segreti/chiave
    sudo docker compose up -d

Bastano 384 MB di RAM. L'immagine arriva già pronta da `ghcr.io/vinciraia99/posta-webui` (`latest`, o una versione precisa come `1.21.0`),
pubblicata solo se tutte le prove passano. Per aggiornare: `sudo docker compose pull`, poi `sudo docker compose up -d`; chi gestisce il server legge
nelle impostazioni, in Accessi, quando esce una versione nuova. Per compilarla da questo codice, con qualche minuto e qualche GB di RAM: `sudo docker compose up -d --build`.

1. **Proxy**: Posta ascolta solo su `127.0.0.1:8090`. Davanti va un proxy sulla stessa macchina che faccia HTTPS, inoltri
   i WebSocket, mantenga `Host` e scriva `X-Forwarded-For`. Con Caddy bastano due righe:

       posta.example.com {
           reverse_proxy 127.0.0.1:8090
       }

   Un esempio più completo è in `deploy/proxy/`, con uno scenario per CrowdSec. Il proxy deve essere uno solo.
2. **Primo utente**: si apre l'indirizzo e ci si registra con il codice scritto nel registro. Poi la registrazione si chiude: gli altri entrano con un invito da Impostazioni, Utenti.

       sudo docker compose logs posta | grep 'codice di avvio'

3. **Caselle**: si aggiungono dall'interfaccia. Gmail, iCloud, Yahoo e altri vogliono una "password per le app".
4. **Accesso**: in Impostazioni conviene attivare subito la verifica in due passaggi o una passkey.

**Copie**: servono il database e `segreti/chiave`, conservati in due posti diversi. Senza la chiave le password delle caselle
non si aprono più; chi ha entrambi può leggere tutto. Questi comandi fanno una copia completa mentre Posta è in funzione (il file
non deve esistere già) e controllano che si apra davvero con la chiave di adesso:

    sudo docker compose exec posta /posta copia /dati/copia.db
    sudo docker compose exec posta /posta verifica /dati/copia.db

Per ripristinarla, a Posta ferma (i dati di prima restano accanto, come `posta.db.prima-…`). I messaggi che aspettavano di
partire possono essere partiti dopo la copia, quindi non ripartono da soli: si trovano in "In uscita".

    sudo docker compose stop
    sudo docker compose run --rm posta ripristina /dati/copia.db
    sudo docker compose up -d

**Aggiornare**: dopo aver fatto una copia, `git pull` e `sudo docker compose up -d --build`, oppure si carica l'immagine nuova e `sudo docker compose up -d`.

Per provarla sul proprio PC senza proxy si mette `POSTA_INDIRIZZO=http://localhost:8090`.

### Su Proxmox, senza Docker

Si apre `posta-server.tgz` dell'[ultima versione](https://github.com/andrea1999-wq/posta-api/releases/latest) in una cartella vuota sull'host e lì si esegue
`create.sh` (in cima al file c'è come). Per aggiornare si copia il nuovo `posta-server.tgz` nel contenitore come `/root/posta-nuova.tgz` e lì si esegue
`update.sh <versione>`, che è nello stesso pacchetto: se la versione nuova non risponde, torna quella di prima con i suoi dati. `create.sh` crea un contenitore Debian con Posta come servizio ristretto, nginx per HTTPS e un firewall che la isola dal
resto della rete: la raggiunge solo il proxy. `test.sh`, da eseguire nel contenitore, la verifica con dati finti.

### Antivirus (facoltativo)

Nel contenitore Proxmox, o su qualsiasi Debian con lo stesso servizio, `antivirus.sh` aggiunge ClamAV senza rete e senza
privilegi: vuole circa 2,5 GB di RAM (`pct set <id> --memory 2560`). Con Docker si collega il socket di un `clamd` proprio e si
imposta `POSTA_ANTIVIRUS`.

Non è obbligatorio: un piccolo antivirus è già integrato. Una volta al giorno scarica le regole di [YARA Forge](https://yarahq.github.io/), e guarda dentro
gli archivi, le macro che partono da sole e gli script nei PDF. I file li legge un processo separato, senza file né rete, che usa circa 50 MB mentre
lavora (170 MB per qualche secondo al giorno, per preparare le regole), e niente della posta esce dal server. Conosce meno virus di ClamAV, che può
lavorargli accanto. Un allegato con un virus si apre solo dopo una conferma.

### Accesso con Google e Microsoft (facoltativo)

Il modo più semplice è da Posta: al primo avvio, o poi in Impostazioni, Accessi, il primo utente registrato trova i passi e gli
indirizzi da ricopiare, e i dati restano cifrati nel database. Qui sotto c'è la strada dalla configurazione del server, che se c'è vince.

Lo fa una volta sola chi gestisce il server, con il proprio account Google o Microsoft; è gratis. Chi usa Posta vede poi solo i
pulsanti "Continua con Google" e "Continua con Microsoft". Nei passi, al posto di `posta.example.com` va il proprio indirizzo.

**Google**

1. Si apre [Google Auth Platform](https://console.cloud.google.com/auth/overview) con il proprio account Google, si crea un progetto
   (nome a piacere) e si preme "Inizia".
2. Nome dell'app: per esempio `Posta`. Email per l'assistenza e dati di contatto: **il proprio indirizzo**. Quello per l'assistenza
   Google lo mostra a chi entra, quindi meglio uno che si può far vedere. Va scritto solo lì, mai nei file di Posta. Pubblico: **Esterno**.
3. **Branding**: niente logo (obbligherebbe alla verifica), e si compilano
   - pagina iniziale `https://posta.example.com/informazioni`
   - norme sulla privacy `https://posta.example.com/privacy`
   - termini di servizio `https://posta.example.com/condizioni`
   - dominio autorizzato `example.com`, senza la parte prima

   Le tre pagine ci sono già, le mostra Posta.
4. **Pubblico**: si preme "Pubblica app" e si conferma. Finché resta in prova, Google scollega le caselle ogni 7 giorni.
   Per sé e poche persone che si conoscono la verifica non serve, fino a 100 account.
5. **Client**: "Crea client", tipo **Applicazione web**, URI di reindirizzamento autorizzato
   `https://posta.example.com/auth/google/ritorno`. Si crea e si scarica subito il file JSON: Google mostra il segreto una volta sola.
   Va custodito come una password.
6. Per i calendari si attivano due API nello stesso progetto: [Google Calendar API](https://console.cloud.google.com/apis/library/calendar-json.googleapis.com)
   e [CalDAV API](https://console.cloud.google.com/apis/library/caldav.googleapis.com). Per la posta non servono.
7. Per mandare i file grandi con un link si attiva anche [Google Drive API](https://console.cloud.google.com/apis/library/drive.googleapis.com).
   Posta chiede `drive.file`: vede solo i file che crea lei. Poi ogni utente si collega da Impostazioni, Scrittura.

**Microsoft** (non ancora provato con un account vero)

1. Si apre [Entra, Registrazioni app](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade) e si preme
   "Nuova registrazione". Serve un account di lavoro che possa farlo, o uno personale con Azure attivo.
2. Si compila il modulo così e si preme "Registra":

   | Campo | Che cosa mettere |
   |---|---|
   | Nome | `Posta` |
   | Tipi di account supportati | **Qualsiasi tenant Entra ID + account Microsoft personali** |
   | URI di reindirizzamento, la tendina | **Client pubblico/nativo (per dispositivi mobili e desktop)**, non "Web" |
   | URI di reindirizzamento, l'indirizzo | `https://posta.example.com/auth/microsoft/ritorno` |

3. Nella pagina che si apre si copia l'ID applicazione (client). Non c'è nessun segreto.

App già registrata senza l'indirizzo? La si apre, poi "Gestisci", "Autenticazione", "Aggiungi URI di reindirizzamento",
"Applicazioni per dispositivi mobili e desktop". I permessi Posta li chiede all'accesso. Se un'organizzazione li vuole già in elenco:
"Autorizzazioni API", scheda "API Microsoft", Microsoft Graph, "Autorizzazioni delegate", `IMAP.AccessAsUser.All`, `SMTP.Send` e `offline_access`.
Per i file grandi su OneDrive il permesso è `Files.ReadWrite`, chiesto solo quando un utente lo collega: nella registrazione non si cambia niente.

**Accenderli, con Docker**

1. Il file di Google va accanto alla chiave:

       sudo install -o 10001 -g 10001 -m 400 client_secret_*.json segreti/google.json

2. Accanto a `compose.yml` si crea questo file, togliendo ciò che non serve:

   ```yaml
   # compose.override.yml
   services:
     posta:
       environment:
         POSTA_GOOGLE_FILE: /run/secrets/posta_google
         POSTA_MICROSOFT_ID: 00000000-0000-0000-0000-000000000000
       volumes:
         - ./segreti/google.json:/run/secrets/posta_google:ro
   ```

3. `sudo docker compose up -d`

**Accenderli, nel contenitore Proxmox**

1. Dall'host: `pct push <id> client_secret_….json /etc/posta/google.json --perms 400`. L'ID di Microsoft va in
   `/etc/posta/ambiente`, come `POSTA_MICROSOFT_ID=…`.
2. Nel contenitore, `systemctl edit posta` e si aggiunge:

   ```ini
   [Service]
   LoadCredential=google:/etc/posta/google.json
   Environment=POSTA_GOOGLE_FILE=%d/google
   ```

3. `systemctl restart posta`

Poi si cancella il file scaricato.

**Entrare**: Caselle, nuova casella, "Continua con Google". Google avvisa che l'app non è verificata, perché è la propria: "Avanzate",
poi "Apri Posta". Si lasciano tutte le spunte. Succede una volta per casella, e di nuovo se si cambia la password di Google.

**Calendari**: Calendario, "Collega un calendario", Google, "Continua con Google". È un permesso a parte, quindi viene chiesto anche
se la casella è già collegata. I calendari che Google non offre via CalDAV, come certe festività, restano fuori.

**Se Posta dice che non è impostato bene**, o Google e Microsoft si fermano prima:

| Codice | Che cosa correggere |
|---|---|
| `redirect_uri_mismatch`, `AADSTS50011` | l'URI di reindirizzamento manca o non è identico |
| `AADSTS7000218` | l'URI è sotto "Web" invece che sotto "Applicazioni per dispositivi mobili e desktop" |
| `invalid_client`, `AADSTS700016` | ID o segreto sbagliato, o l'app non accetta ogni tipo di account |
| `accessNotConfigured` | una delle due API dei calendari è spenta, e il messaggio dice quale: i passi sono in Impostazioni, Accessi, che apre il progetto giusto; appena accese possono volerci alcuni minuti |

### Impostazioni

| Variabile | Significato | Di serie |
|---|---|---|
| `POSTA_INDIRIZZO` | indirizzo pubblico, `https://…` | `http://localhost:porta` |
| `POSTA_CHIAVE_FILE` / `POSTA_CHIAVE` | chiave principale, almeno 32 caratteri casuali | obbligatoria |
| `POSTA_ASCOLTO` | indirizzo e porta di ascolto | `127.0.0.1:8080` |
| `POSTA_DATI`, `POSTA_WEB` | cartella dei dati, cartella dell'interfaccia | `./dati`, `./dist/web` |
| `POSTA_REGISTRAZIONE` | `chiusa`, `primo` (solo il primo utente, con codice), `aperta` | `chiusa` |
| `POSTA_PROXY` | `1` se davanti c'è un solo proxy fidato | no |
| `POSTA_HOST_INTERNI` | `1` per permettere server di posta nella rete interna | no |
| `POSTA_VIRUS` | l'antivirus integrato; 0 lo spegne | 1 |
| `POSTA_ABUSE_CHIAVE` | chiave gratuita di [abuse.ch](https://auth.abuse.ch/): impronte dei virus noti (MalwareBazaar) e siti che li diffondono (URLhaus) | nessuna |
| `POSTA_ANTIVIRUS` | socket di `clamd`, per usare anche ClamAV | nessuno |
| `POSTA_GOOGLE_FILE`, `POSTA_MICROSOFT_ID` | accendono [l'accesso con Google e Microsoft](#accesso-con-google-e-microsoft-facoltativo) | spento |
| `POSTA_MAX_MESSAGGIO_MB`, `POSTA_MAX_ALLEGATI_MB` | misure massime | 50, 25 |
| `POSTA_CACHE_MB` | spazio per la piccola cache (`cache.db`): messaggi aperti o arrivati nell'ultimo giorno, le loro immagini, le righe degli elenchi e le ricerche ripetute, cifrati; quando è piena esce ciò che si usa meno; 0 la spegne e la cancella | 150 |
| `POSTA_LUOGHI` | il servizio che trova posti e indirizzi mentre scrivi un evento, compatibile con Photon, `https://…`; 0 lo spegne | `https://photon.komoot.io/api/` |
| `POSTA_PUSH_CONTATTO` | contatto dato ai servizi di notifica dei browser, `https://…` o `mailto:…` | l'indirizzo pubblico |
| `POSTA_DIARIO` | `debug` per un registro più dettagliato | normale |

`posta reimposta <utente>` crea una nuova password e toglie secondo fattore e passkey a chi resta chiuso fuori;
`posta copia <file>` copia il database, `posta verifica <file>` controlla una copia, `posta ripristina <file>` la rimette.

## Sapere se un messaggio è stato aperto

Posta lo chiede a ogni invio: no, sì ma nascosto, oppure sì con una riga in fondo al messaggio che lo dice a chi riceve. Se spegni la domanda in Impostazioni, Scrittura, i messaggi partono senza, e l'occhio in fondo a chi scrive lo mette solo a quel messaggio. In Inviati l'occhio aperto dice che il messaggio è stato aperto, quello barrato che non risulta; dentro il messaggio c'è quando e quante volte. **Pixel di lettura**, nel menu, elenca tutti i messaggi mandati così.

**Come funziona.** Il messaggio porta un'immagine invisibile di 1×1 (un "tracking pixel") con un indirizzo casuale tutto suo sul proprio
server, `https://posta.example.com/i/….gif`. Quando il programma del destinatario mostra le immagini la chiede al server, e Posta segna l'ora.
Conserva solo quando e quante volte, per un anno al massimo, accanto a oggetto e destinatari del tuo messaggio, cifrati: niente indirizzo di rete e niente programma. Il proxy può comunque scriverli nel suo registro.

**Chiedere prima.** Nell'Unione Europea di regola serve il consenso del destinatario *prima* di mandargli un'immagine del genere; avvisarlo
non basta. Le [linee guida europee](https://www.edpb.europa.eu/system/files/2024-10/edpb_guidelines_202302_technical_scope_art_53_eprivacydirective_v2_en_0.pdf)
citano proprio i tracking pixel nelle mail, e così il [Garante italiano](https://www.garanteprivacy.it/temi/tracking-pixel); in Germania la regola è il
[§ 25 TDDDG](https://www.gesetze-im-internet.de/ttdsg/__25.html). Un'eccezione chiara per i privati non l'abbiamo trovata. Non è un parere legale:
chi usa la funzione ne risponde.

**Che cosa non può dire.** È un indizio, non una prova:

- chi blocca le immagini non risulta, anche se ha letto;
- anche i programmi scaricano le immagini: Apple Mail appena arriva il messaggio, e i filtri che controllano la posta. Quello che arriva nei primi
  due minuti (20 secondi per Gmail), dai data center e dai filtri di posta (`server/src/mail/networks.txt`), o da chi segue anche un collegamento che
  nessuno può premere, non conta: Posta dice "Scaricata in automatico, forse non letta". Altrimenti dice "Probabilmente letta", mai di più;
- l'immagine è una per messaggio: con più destinatari si sa che qualcuno ha aperto, non chi;
- rileggere la propria copia in Posta non conta, in un altro programma (Gmail, Spark…) sì;
- Posta blocca queste immagini per chi la usa: un messaggio letto in una casella dello stesso server non risulta mai aperto.

**Il proxy.** `/i/*` deve essere raggiungibile da ovunque. Se il proxy lascia entrare solo alcuni paesi serve un'eccezione per quel percorso:
Gmail e altri scaricano le immagini dai loro server, che spesso stanno altrove. Lì non c'è altro, e un indirizzo inventato riceve la stessa
immagine vuota. In Caddy, dentro il filtro che lascia fuori gli altri:

    not path_regexp ^/i/[A-Za-z0-9_-]{22}\.(gif|htm)$

**Correttezza.** Il destinatario non vede l'immagine ma può scoprirla. Per la posta di lavoro la legge può chiedere di dirglielo o di avere
prima il suo consenso (nell'Unione europea, per esempio): nel dubbio, lasciarlo spento.

## Assistenti (MCP)

L'indirizzo è `https://…/mcp`; la chiave si crea in Impostazioni, Assistenti, e si manda come `Authorization: Bearer posta_…`.
Per usarlo da claude.ai il proxy deve lasciar entrare [gli indirizzi di Anthropic](https://platform.claude.com/docs/en/api/ip-addresses),
solo su quel percorso. Da Claude Code:

    claude mcp add --transport http posta https://…/mcp --header "Authorization: Bearer posta_…"

## App per Windows, Linux e Android

Tengono un collegamento aperto per gli avvisi: niente Google o Microsoft in mezzo. Sono native, in Rust con Slint per Windows e Linux
e in Kotlin per Android: hanno schermate loro e prendono dal server solo i dati. Un certificato fatto in casa si accetta solo dopo averne confrontato l'impronta.

- **Linux**: [si scarica l'AppImage](https://github.com/vinciraia99/posta-windows/releases/latest), si rende eseguibile e si apre (Ubuntu 22.04, Debian 12 o più recenti).
- **Windows**: [si scarica l'installer](https://github.com/vinciraia99/posta-windows/releases/latest). Non è firmato con un certificato a pagamento, quindi SmartScreen avvisa alla prima apertura.
- **Android**: [si scarica l'APK](https://github.com/vinciraia99/posta-android/releases/latest) e si permette al browser di installare app.

All'avvio chiedono l'indirizzo del proprio server: dentro non hanno indirizzi, account né chiavi. Poi si aggiornano da sole da quelle
pagine, e installano solo ciò che è firmato con la chiave di questo progetto.

Senza app si può comunque installare Posta dal browser ("Aggiungi a schermata Home"), notifiche comprese.

## Sviluppo

| Cartella | Che cos'è |
|---|---|
| [`server/`](server/README.md) | il server in Rust |
| [`server/tests/`](server/tests/README.md) | prove del programma intero |
| [`webui/`](webui/README.md) | la pagina web in React |
| [`deploy/`](deploy/README.md) | esempi di proxy, installazione senza Docker, aggiornamenti |
| [`docs/api/`](docs/api/README.it.md) | le API del server, chiamata per chiamata |

`cargo test` prova le parti del server, `npm run test:e2e` il programma intero contro un server di posta finto
(variabili `POSTA_BIN`, `JAVA`, `GREENMAIL_JAR`; `RADICALE` per i calendari), attacchi compresi (`attacks.test.ts`).

I testi nel codice sono in italiano e fanno da chiave per le traduzioni, in `server/src/base/i18n.json`
e negli altri repo; se ne manca una, le prove non passano.

## Licenza

AGPL-3.0: si può usare, modificare e ridistribuire, anche a scopo commerciale, con la stessa licenza. Chi offre ad altri una
versione modificata, anche solo in rete, deve offrirne anche il codice.

Deriva da [Ratatoskr](https://github.com/magnuspihl/Ratatoskr): l'interfaccia ne è un adattamento, il server è stato riscritto.
