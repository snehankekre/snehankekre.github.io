---
title: Reading WhatsApp on Windows through a debugging port
publishDate: 2026-11-30
excerpt: "The Windows WhatsApp app encrypts its local message store, but it is WhatsApp Web running in Edge WebView2, and one registry value opens a Chrome DevTools port on it alone. From there Playwright can read every chat the app has loaded, and download attachments with the app's decryptor."
image: '~/assets/images/og-whatsapp-on-windows-over-cdp.png'
draft: false
---

I have a script that reads my work WhatsApp every 15 minutes and lists the messages still
waiting on a reply. On a Mac it copies the app's SQLite database, which
[keeps every message unencrypted](/posts/whatsapp-for-mac-internals). In November I had
to make the same script run on Windows, for an always-on laptop. I built it in a Windows
11 virtual machine, and the Mac approach stopped working there. The way in was a
debugging port on the running app. Opening it the documented way, with an environment
variable, gave Microsoft Teams a debugging port too, and when Teams started first my
script read Teams instead of WhatsApp. A registry value that names WhatsApp alone fixed it.

On the Windows build I installed on 27 November 2026, the app keeps its data in
IndexedDB, Chromium's LevelDB-backed browser database, under
`LocalCache\EBWebView\Default\IndexedDB` in its package folder. After the first sync it was
18 MB. Chat names and ids were readable in those files. I searched them for 8 messages I
knew had arrived between 18:00 and 18:53 that day, as UTF-8 and as UTF-16, and found none.
LevelDB can compress its blocks, but the chat names came through readable in the same
files. The app encrypts the message text before it stores it, with a key it keeps in the
same folder ([details below](#the-encrypted-store)).

The running app holds the decrypted messages in memory, and the script reads them from
there. [whatsapp-web.js](https://github.com/pedroslopez/whatsapp-web.js/blob/38eb45b2759450cc6fccb6a7a3f2cbc3bdb87db2/README.md) already reads
WhatsApp Web in memory, from a browser that Puppeteer launches, and it signs in as a new
linked device by QR code. The WhatsApp app on the laptop is already linked to the phone,
so my script attaches to it and adds no device and no second browser. The whatsapp-web.js
README warns that WhatsApp does not allow unofficial clients and may block accounts that
use them. My script only reads from the official app, and I can't say whether WhatsApp
could tell the difference.

The script is read-only. It never sends a message, clicks anything or marks a chat as
read.

## WhatsApp for Windows runs in WebView2

WhatsApp for Windows is WhatsApp Web running inside
[Microsoft Edge WebView2](https://learn.microsoft.com/en-us/microsoft-edge/webview2/), the
component Windows apps use to embed Chromium. WebView2 reads extra Chromium command-line
flags from an
[environment variable](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/webview-features-flags),
`WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS`, and one of those flags opens the
[DevTools protocol](https://chromedevtools.github.io/devtools-protocol/) remote debugging
port. I started with that variable, set for my Windows user, and it reached more than
WhatsApp. In my test VM, Teams picked up the same flag (new Outlook did not), and both apps
asked for port 9229. Whichever started first got 127.0.0.1:9229, and the other fell back to
`[::1]:9229`. When Teams started first, my script connected to Teams.

WebView2 also reads its flags from a
[registry value named after the app](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/webview2-idl#createcorewebview2environmentwithoptions).
It checks the app's Application User Model ID first, then its executable name, which
WebView2 passes to its browser process as `--webview-exe-name=WhatsApp.Root.exe`. This
opens the port for WhatsApp alone:

```powershell
$k = 'HKLM:\SOFTWARE\Policies\Microsoft\Edge\WebView2\AdditionalBrowserArguments'
if (-not (Test-Path $k)) { New-Item -Path $k -Force | Out-Null }
New-ItemProperty -Path $k -Name 'WhatsApp.Root.exe' -PropertyType String -Force `
  -Value '--remote-debugging-port=9229 --remote-allow-origins=http://127.0.0.1:9229'
```

Only administrators can write under `Policies`, in `HKCU` as well as `HKLM`, so this runs
in an elevated PowerShell. With the value set and the variable removed, I started Teams
first and WhatsApp second. Teams had no debugging port, and WhatsApp held 127.0.0.1:9229.

After WhatsApp is started again, it listens on 127.0.0.1:9229 like any Chrome launched
with that flag. Playwright's
[`connectOverCDP`](https://playwright.dev/docs/api/class-browsertype#browser-type-connect-over-cdp)
attaches to it, and the script finds the
page whose URL starts with `https://web.whatsapp.com`.

## Reading chats and messages

WhatsApp Web ships its own module system, and `window.require` returns internal modules
by name. `WAWebCollections` holds the chats and messages the app has in memory.
whatsapp-web.js
[reads the same collections](https://github.com/pedroslopez/whatsapp-web.js/blob/38eb45b2759450cc6fccb6a7a3f2cbc3bdb87db2/src/util/Injected/Utils.js):

```js
import { chromium } from 'playwright-core';

const browser = await chromium.connectOverCDP('http://127.0.0.1:9229');
const page = browser.contexts().flatMap(c => c.pages())
  .find(p => p.url().startsWith('https://web.whatsapp.com'));

const { chats, msgs } = await page.evaluate(() => {
  const C = window.require('WAWebCollections');
  return {
    chats: C.Chat.getModelsArray().map(c => ({ jid: c.id._serialized, name: c.formattedTitle })),
    msgs: C.Msg.getModelsArray().map(m => ({
      id: m.id.toString(), chat: m.id.remote._serialized, t: m.t,
      me: !!m.id.fromMe, type: m.type, text: m.type === 'chat' ? m.body : (m.caption || ''),
    })),
  };
});
await browser.close();  // disconnects; the app keeps running
```

`m.t` is a Unix timestamp in seconds. `m.type` is a string here (`chat`, `image`, `ptt`
for a voice note, `document`, `revoked` for a deleted message). The Mac database uses integers for the
same types.

These are internal names, and any update can change them. On this build the message key
had no `_serialized` property, which is why the id comes from `toString()`.

## Keeping messages the app drops from memory

The app holds only recent messages in memory. Shortly after a fresh start on 30 November
it held 278 messages across 156 chats. For 130 of those chats it had loaded one message or
none, usually the last one shown in the chat list, and the most it had for any chat was
53. The Mac app's database for the same account has over 10,000 message rows. One read is
never the whole history. The
script keeps every message it has ever seen in a JSON store and writes its CSV output from
that store, so the history only grows. Each chat and message gets an integer id the first
time it appears, which keeps the output in the same shape as on the Mac, where ids come
from the database's row ids.

This caused a problem on the first day. Searching or scrolling in the app loads old
messages into memory, and the next run sees them for the first time. With ids handed out
in first-seen order they looked new, and a search for one name produced alerts for 22
messages from weeks earlier. Now a message that turns up for the first time with a
timestamp more than ten minutes older than the newest message in the store gets a negative
id. It fills in history without crossing the watermark that decides what counts as new.

## Detecting a lost connection

If the laptop loses its connection, the app still holds the messages it already had, and
every read succeeds with nothing new in it, as on an afternoon when nobody writes. The
script reads the connection state on every run:

```js
window.require('WAWebSocketModel').Socket.state  // 'CONNECTED' when it is live
```

If it is anything other than `CONNECTED`, the script saves what it read and then exits
with an error, so the scheduler reports a failure.

## Downloading attachments

Voice notes and documents are encrypted blobs on WhatsApp's media servers, and the message
model in memory carries the key and hashes needed to fetch and decrypt them. The app's
`WAWebDownloadManager` does both. The script calls it with the fields from the message,
base64-encodes the bytes inside the page, and writes them to disk outside it:

```js
const buf = await window.require('WAWebDownloadManager').downloadManager.downloadAndMaybeDecrypt({
  directPath: m.directPath, encFilehash: m.encFilehash, filehash: m.filehash,
  mediaKey: m.mediaKey, mediaKeyTimestamp: m.mediaKeyTimestamp,
  type: m.type, mimetype: m.mimetype, signal: new AbortController().signal,
  downloadQpl: noop,
});
```

`downloadQpl` is a performance logger the app passes in from elsewhere, and the function
expects one. A [`Proxy`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy) that returns itself for every property access and every call
stands in for it:

```js
const noop = new Proxy(function () {}, {
  get: (t, k) => k === 'then' ? undefined : noop,
  apply: () => noop,
});
```

Some of these calls are awaited, which is why `then` returns `undefined`. Without that,
`noop.then` would be a function, `await` would treat the Proxy as a
[thenable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise#thenables) and call
`then`, and nothing would ever resolve it.

The script downloads at most 15 files a run, newest first, skips anything over 25 MB, and
gives up on a file after three failed attempts.

## The encrypted store

The debugging port also opens the app's IndexedDB from inside the page, where the
structure is easier to read than in the LevelDB files. On 30 November the `message` store
in the `model-storage` database had 10,385 rows, about as many as the Mac database holds
for the same account, against the 278 messages in memory. Each row keeps its id, type,
timestamp, sender and recipient as plain fields. The text sits in a field named
`msgRowOpaqueData`, which holds a ciphertext, a 16-byte IV, a key id and a scheme number.
All 10,383 ciphertexts were multiples of 16 bytes. That fits AES-CBC with padding, and the
app ships a `WACryptoAesCbc` module, but I haven't confirmed the cipher.

Every row had key id 1. The key lives in a second database, `wawc_db_enc`, whose `keys`
store held a single Web Crypto `CryptoKey`: an HKDF base key, marked non-extractable, with
an expiry in September 2028. The non-extractable flag only stops page scripts from
exporting the key. When Chromium stores a `CryptoKey` in IndexedDB, its serializer
[writes the key's raw bytes](https://chromium.googlesource.com/chromium/src/+/a259ceb6d9caef1ddbcc43f1a633a9939bdf0771/third_party/blink/renderer/bindings/modules/v8/serialization/v8_script_value_serializer_for_modules.cc#645) whatever the flag says,
and both databases live in the same folder,
`https_web.whatsapp.com_0.indexeddb.leveldb`. So the files probably carry everything
needed to read the messages, unless the key derivation also uses a value kept somewhere
else. I haven't decrypted a row to prove it, because I don't know the salt and info the
app passes to HKDF.

## Security

Anything that can reach 127.0.0.1:9229 can run code inside WhatsApp with the same power
this script has, including sending messages as you. On 1 December I tried it in the test
VM. One call to `sendTextMsgToChat` from the app's `WAWebSendTextMsgChatAction` module sent
a text from the work account to my personal number, and the app marked it sent. The port
listens only on localhost, and `--remote-allow-origins` limits which web pages may open a
DevTools connection, but malware already running on the machine would not need a web page. I would only run this
on a machine that runs nothing else, under an account nobody else uses. The registry value
keeps the port to WhatsApp. With the environment variable, anything on the machine could
also drive Teams through the port Teams held.

## Keeping it running

The registry value must be in place before WhatsApp starts, so the setup script adds
WhatsApp to startup after setting it. The laptop must not
sleep, and WhatsApp must stay linked to the phone. If it is logged out, the script fails
on the next run with "WhatsApp has no chats loaded".
