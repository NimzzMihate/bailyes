<div align="center">
  <img src="./media/banner.png" alt="Nimzz Baileys Banner" width="100%"/>
  <br/><br/>

  <img src="https://img.shields.io/badge/version-1.0.0-blueviolet?style=for-the-badge&logo=npm"/>
  <img src="https://img.shields.io/badge/node-%3E%3D20.0.0-339933?style=for-the-badge&logo=node.js&logoColor=white"/>
  <img src="https://img.shields.io/badge/ESM-only-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/license-MIT-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/WhatsApp-Multi--Device-25D366?style=for-the-badge&logo=whatsapp&logoColor=white"/>

  <br/><br/>

  <p>Custom Baileys v7 — WhatsApp Bot Library by <b>Nimzz</b><br/>
  Modifikasi dari <a href="https://github.com/WhiskeySockets/Baileys">WhiskeySockets/Baileys</a> dengan fitur lengkap siap pakai.</p>
</div>

---

## 📋 Daftar Isi

- [✨ Fitur Lengkap](#-fitur-lengkap)
- [📦 Persyaratan](#-persyaratan)
- [⚙️ Instalasi](#️-instalasi)
- [🚀 Quick Start](#-quick-start)
- [🔐 Login & Autentikasi](#-login--autentikasi)
- [💬 Mengirim Pesan](#-mengirim-pesan)
- [🔘 Interactive Messages](#-interactive-messages-button)
- [👥 Manajemen Grup](#-manajemen-grup)
- [📰 Newsletter / Channel](#-newsletter-channel)
- [🪪 JID Utils](#-jid-utils)
- [👤 Profil & Privacy](#-profil--privacy)
- [📡 Events](#-events)
- [📁 Struktur Folder](#-struktur-folder)
- [🙏 Credit](#-credit)

---

## ✨ Fitur Lengkap

<img src="./media/features.png" alt="Fitur Nimzz Baileys" width="100%"/>

| Kategori | Fitur | Status |
|---|---|---|
| **Koneksi** | Pairing Code (login tanpa QR) | ✅ |
| **Koneksi** | QR Code login | ✅ |
| **Koneksi** | Auto reconnect | ✅ |
| **Koneksi** | ASCII Banner saat connect | ✅ |
| **Pesan** | Teks, Gambar, Video, Audio, Dokumen, Stiker | ✅ |
| **Pesan** | Lokasi & Kontak | ✅ |
| **Pesan** | Poll / Voting | ✅ |
| **Pesan** | Reaksi Emoji | ✅ |
| **Pesan** | Reply / Quote | ✅ |
| **Pesan** | Forward Pesan | ✅ |
| **Pesan** | View Once | ✅ |
| **Pesan** | Album (multi foto/video) | ✅ |
| **Interactive** | Native Flow Buttons (banyak button) | ✅ |
| **Interactive** | List Message | ✅ |
| **Interactive** | Template Buttons | ✅ |
| **Interactive** | Carousel | ✅ |
| **Grup** | Buat / Keluar grup | ✅ |
| **Grup** | Rename grup | ✅ |
| **Grup** | Add / Remove / Promote / Demote member | ✅ |
| **Grup** | Invite link & revoke | ✅ |
| **Grup** | Update deskripsi | ✅ |
| **Grup** | Ephemeral (pesan hilang otomatis) | ✅ |
| **Grup** | Approve join request | ✅ |
| **Newsletter** | Buat / Hapus / Update channel | ✅ |
| **Newsletter** | Follow / Unfollow / Mute | ✅ |
| **Newsletter** | Fetch pesan channel | ✅ |
| **JID** | Decode, Encode, Normalize | ✅ |
| **JID** | isJidGroup, isJidNewsletter, dll | ✅ |
| **Profil** | Update nama, foto, status | ✅ |
| **Privacy** | Last seen, online, foto profil, status | ✅ |
| **TypeScript** | File `.d.ts` untuk semua API | ✅ |

---

## 📦 Persyaratan

- **Node.js** `>= 20.0.0`
- Project harus pakai **ESM** — tambahkan `"type": "module"` di `package.json`
- npm atau yarn

---

## ⚙️ Instalasi

Taruh folder `nimzz-baileys` di dalam project kamu, lalu:

**`package.json` project kamu:**
```json
{
  "name": "my-bot",
  "version": "1.0.0",
  "type": "module",
  "dependencies": {
    "@whiskeysockets/baileys": "github:NimzzMihate/baileys",
    "@hapi/boom": "^9.1.4",
    "pino": "^8.0.0"
  }
}
```

```bash
npm install
```

---

## 🚀 Quick Start

```js
import makeWASocket, {
    useMultiFileAuthState,
    DisconnectReason,
    fetchLatestBaileysVersion,
    isJidGroup
} from '@whiskeysockets/baileys'
import { Boom } from '@hapi/boom'

async function connectToWA() {
    const { version } = await fetchLatestBaileysVersion()
    const { state, saveCreds } = await useMultiFileAuthState('auth_info')

    const sock = makeWASocket({
        version,
        auth: state,
        printQRInTerminal: false,
        markOnlineOnConnect: true
    })

    sock.ev.on('creds.update', saveCreds)

    sock.ev.on('connection.update', async ({ connection, lastDisconnect }) => {
        if (connection === 'close') {
            const shouldReconnect =
                (lastDisconnect?.error instanceof Boom) &&
                lastDisconnect.error.output?.statusCode !== DisconnectReason.loggedOut
            if (shouldReconnect) connectToWA()
        }
        // Banner Nimzz otomatis muncul saat connection === 'open' 🎉
    })

    sock.ev.on('messages.upsert', async ({ messages }) => {
        const msg = messages[0]
        if (!msg.message || msg.key.fromMe) return

        const from = msg.key.remoteJid
        const text = msg.message?.conversation
                  || msg.message?.extendedTextMessage?.text || ''

        if (text === 'ping') {
            await sock.sendMessage(from, { text: 'pong! 🏓' })
        }
    })

    return sock
}

connectToWA()
```

---

## 🔐 Login & Autentikasi

### ⭐ Pairing Code — Direkomendasikan

> Login tanpa scan QR. Cukup masukkan kode ke WhatsApp kamu.  
> **Lebih stabil, lebih mudah, cocok untuk server/VPS/Termux.**

```js
import makeWASocket, { useMultiFileAuthState } from '@whiskeysockets/baileys'

const { state, saveCreds } = await useMultiFileAuthState('auth_info')

const sock = makeWASocket({
    auth: state,
    printQRInTerminal: false  // matikan QR
})

sock.ev.on('creds.update', saveCreds)

// Request pairing code saat belum login
if (!state.creds.registered) {
    // Tunggu sebentar agar socket siap
    await new Promise(r => setTimeout(r, 3000))

    const phoneNumber = '628xxxxxxxxxx' // nomor WA kamu, tanpa + dan spasi
    const code = await sock.requestPairingCode(phoneNumber)

    console.log('╔══════════════════════════╗')
    console.log('║  Kode Pairing kamu:      ║')
    console.log(`║  👉  ${code}            ║`)
    console.log('╚══════════════════════════╝')
    console.log('Masukkan kode di WA: Setelan > Perangkat Tertaut > Tautkan Perangkat > Tautkan dengan Nomor Telepon')
}
```

**Cara memasukkan kode di WhatsApp:**
1. Buka WhatsApp di HP kamu
2. Tap **⋮ (titik tiga)** → **Perangkat Tertaut**
3. Tap **Tautkan Perangkat**
4. Pilih **Tautkan dengan Nomor Telepon**
5. Masukkan kode yang muncul di terminal

---

### QR Code — Opsional

> Tidak disarankan untuk server/VPS karena perlu scan manual setiap sesi habis.

```js
import makeWASocket, { useMultiFileAuthState } from '@whiskeysockets/baileys'
import qrcode from 'qrcode-terminal'  // npm install qrcode-terminal

const { state, saveCreds } = await useMultiFileAuthState('auth_info')

const sock = makeWASocket({
    auth: state,
    printQRInTerminal: true  // langsung tampil di terminal
})

sock.ev.on('creds.update', saveCreds)
```

---

## 💬 Mengirim Pesan

### Teks Biasa

```js
await sock.sendMessage(jid, { text: 'Halo dari Nimzz Bot! 👋' })
```

### Gambar / Image

```js
// Dari URL
await sock.sendMessage(jid, {
    image: { url: 'https://example.com/gambar.jpg' },
    caption: 'Caption gambar 📸'
})

// Dari file lokal
import fs from 'fs'
await sock.sendMessage(jid, {
    image: fs.readFileSync('./gambar.jpg'),
    caption: 'Gambar dari file lokal'
})
```

### Video

```js
await sock.sendMessage(jid, {
    video: { url: 'https://example.com/video.mp4' },
    caption: 'Caption video 🎬'
})

// GIF / looping
await sock.sendMessage(jid, {
    video: fs.readFileSync('./animasi.mp4'),
    gifPlayback: true
})
```

### Audio / Voice Note

```js
// Audio biasa
await sock.sendMessage(jid, {
    audio: { url: 'https://example.com/audio.mp3' },
    mimetype: 'audio/mp4'
})

// Voice note (tampil seperti pesan suara WA)
await sock.sendMessage(jid, {
    audio: fs.readFileSync('./voice.ogg'),
    mimetype: 'audio/ogg; codecs=opus',
    ptt: true
})
```

### Dokumen / File

```js
await sock.sendMessage(jid, {
    document: fs.readFileSync('./file.pdf'),
    mimetype: 'application/pdf',
    fileName: 'dokumen.pdf',
    caption: 'File PDF 📄'
})
```

### Sticker

```js
await sock.sendMessage(jid, {
    sticker: fs.readFileSync('./sticker.webp')
})
```

### Lokasi

```js
await sock.sendMessage(jid, {
    location: {
        degreesLatitude: -6.2088,
        degreesLongitude: 106.8456,
        name: 'Jakarta, Indonesia',
        address: 'DKI Jakarta'
    }
})
```

### Kontak

```js
await sock.sendMessage(jid, {
    contacts: {
        displayName: 'Nimzz',
        contacts: [{
            vcard: `BEGIN:VCARD\nVERSION:3.0\nFN:Nimzz\nTEL;type=CELL;waid=628xxxxxxxxxx:+628xxxxxxxxxx\nEND:VCARD`
        }]
    }
})
```

### Poll / Voting

```js
await sock.sendMessage(jid, {
    poll: {
        name: 'Pilih yang kamu suka:',
        values: ['Opsi A', 'Opsi B', 'Opsi C'],
        selectableCount: 1
    }
})
```

### Reaksi Emoji

```js
await sock.sendMessage(jid, {
    react: {
        text: '🔥',  // kosongkan '' untuk hapus reaksi
        key: msg.key
    }
})
```

### Album (Multi Foto/Video)

```js
await sock.sendMessage(jid, {
    album: [
        { image: { url: 'https://example.com/foto1.jpg' } },
        { image: { url: 'https://example.com/foto2.jpg' } },
        { video: { url: 'https://example.com/video.mp4' } }
    ]
})
```

### Reply / Quote Pesan

```js
await sock.sendMessage(
    jid,
    { text: 'Ini balasan untuk pesanmu!' },
    { quoted: msg }  // msg = object pesan yang di-quote
)
```

### Forward Pesan

```js
await sock.sendMessage(jid, {
    forward: msg,
    force: true
})
```

### View Once (Sekali Lihat)

```js
await sock.sendMessage(jid, {
    image: fs.readFileSync('./rahasia.jpg'),
    viewOnce: true,
    caption: 'Pesan ini hanya bisa dilihat sekali!'
})
```

---

## 🔘 Interactive Messages (Button)

### 1. Native Flow Buttons

> Button modern WA. Bisa banyak button sekaligus, tampil rapi di chat.

```js
await sock.sendMessage(jid, {
    interactiveMessage: {
        header: {
            title: 'Nimzz Bot 🤖',
            hasMediaAttachment: false
        },
        body: { text: 'Silakan pilih menu di bawah:' },
        footer: { text: '@whiskeysockets/baileys v1.0.0' },
        nativeFlowMessage: {
            buttons: [
                {
                    name: 'quick_reply',
                    buttonParamsJson: JSON.stringify({
                        display_text: '🏠 Menu Utama',
                        id: 'menu_utama'
                    })
                },
                {
                    name: 'quick_reply',
                    buttonParamsJson: JSON.stringify({
                        display_text: '📋 Info Bot',
                        id: 'info'
                    })
                },
                {
                    name: 'quick_reply',
                    buttonParamsJson: JSON.stringify({
                        display_text: '⚙️ Pengaturan',
                        id: 'setting'
                    })
                },
                {
                    name: 'quick_reply',
                    buttonParamsJson: JSON.stringify({
                        display_text: '❌ Batal',
                        id: 'batal'
                    })
                }
            ]
        }
    }
})
```

**Tangkap respons button:**

```js
sock.ev.on('messages.upsert', ({ messages }) => {
    const msg = messages[0]
    const response = msg.message?.interactiveResponseMessage?.nativeFlowResponseMessage
    if (response) {
        const { id } = JSON.parse(response.paramsJson || '{}')
        if (id === 'menu_utama') sock.sendMessage(msg.key.remoteJid, { text: '🏠 Menu Utama' })
        if (id === 'info')       sock.sendMessage(msg.key.remoteJid, { text: '📋 Info Bot' })
    }
})
```

---

### 2. List Message

```js
await sock.sendMessage(jid, {
    listMessage: {
        title: 'Menu Bot',
        description: 'Pilih salah satu menu berikut:',
        buttonText: '📋 Lihat Menu',
        listType: 1,
        sections: [
            {
                title: '🛠️ Fitur Utama',
                rows: [
                    { title: 'Info Bot', rowId: 'info', description: 'Lihat info bot' },
                    { title: 'Ping', rowId: 'ping', description: 'Cek bot aktif' }
                ]
            },
            {
                title: '⚙️ Pengaturan',
                rows: [
                    { title: 'Bahasa', rowId: 'bahasa', description: 'Ganti bahasa' },
                    { title: 'Prefix', rowId: 'prefix', description: 'Ubah prefix' }
                ]
            }
        ]
    }
})
```

---

### 3. Template Buttons

```js
await sock.sendMessage(jid, {
    text: 'Pilih aksi:',
    footer: 'Nimzz Bot',
    templateButtons: [
        {
            index: 1,
            quickReplyButton: { displayText: '✅ Ya', id: 'ya' }
        },
        {
            index: 2,
            quickReplyButton: { displayText: '❌ Tidak', id: 'tidak' }
        },
        {
            index: 3,
            urlButton: {
                displayText: '🌐 GitHub',
                url: 'https://github.com/nimzz'
            }
        }
    ]
})
```

---

### 4. Carousel

```js
await sock.sendMessage(jid, {
    interactiveMessage: {
        carouselMessage: {
            cards: [
                {
                    header: {
                        imageMessage: { url: 'https://example.com/img1.jpg' },
                        hasMediaAttachment: true
                    },
                    body: { text: 'Item Pertama 🎯' },
                    nativeFlowMessage: {
                        buttons: [{
                            name: 'quick_reply',
                            buttonParamsJson: JSON.stringify({ display_text: 'Pilih Item 1', id: 'item_1' })
                        }]
                    }
                },
                {
                    header: {
                        imageMessage: { url: 'https://example.com/img2.jpg' },
                        hasMediaAttachment: true
                    },
                    body: { text: 'Item Kedua 🎯' },
                    nativeFlowMessage: {
                        buttons: [{
                            name: 'quick_reply',
                            buttonParamsJson: JSON.stringify({ display_text: 'Pilih Item 2', id: 'item_2' })
                        }]
                    }
                }
            ]
        }
    }
})
```

---

## 👥 Manajemen Grup

```js
// Buat grup
const group = await sock.groupCreate('Nama Grup', ['628xxx@s.whatsapp.net'])
console.log('ID Grup:', group.id)

// Rename grup
await sock.groupUpdateSubject('120363xxx@g.us', 'Nama Baru')

// Update deskripsi
await sock.groupUpdateDescription('120363xxx@g.us', 'Deskripsi baru')

// Tambah member
await sock.groupParticipantsUpdate('120363xxx@g.us', ['628xxx@s.whatsapp.net'], 'add')

// Kick member
await sock.groupParticipantsUpdate('120363xxx@g.us', ['628xxx@s.whatsapp.net'], 'remove')

// Promote jadi admin
await sock.groupParticipantsUpdate('120363xxx@g.us', ['628xxx@s.whatsapp.net'], 'promote')

// Demote dari admin
await sock.groupParticipantsUpdate('120363xxx@g.us', ['628xxx@s.whatsapp.net'], 'demote')

// Dapatkan invite link
const code = await sock.groupInviteCode('120363xxx@g.us')
console.log(`https://chat.whatsapp.com/${code}`)

// Reset invite link
await sock.groupRevokeInvite('120363xxx@g.us')

// Aktifkan pesan hilang otomatis (7 hari)
await sock.groupToggleEphemeral('120363xxx@g.us', 604800)

// Keluar dari grup
await sock.groupLeave('120363xxx@g.us')

// Info / metadata grup
const meta = await sock.groupMetadata('120363xxx@g.us')
console.log(meta.subject)       // nama grup
console.log(meta.desc)          // deskripsi
console.log(meta.participants)  // daftar anggota
```

---

## 📰 Newsletter / Channel

```js
// Buat channel
const ch = await sock.newsletterCreate('Nama Channel', { description: 'Deskripsi channel' })

// Follow
await sock.newsletterFollow('xxx@newsletter')

// Unfollow
await sock.newsletterUnfollow('xxx@newsletter')

// Mute notifikasi
await sock.newsletterMute('xxx@newsletter')

// Unmute
await sock.newsletterUnmute('xxx@newsletter')

// Update nama
await sock.newsletterUpdateName('xxx@newsletter', 'Nama Baru')

// Update deskripsi
await sock.newsletterUpdateDescription('xxx@newsletter', 'Deskripsi baru')

// Update foto channel
await sock.newsletterUpdatePicture('xxx@newsletter', { url: 'https://example.com/foto.jpg' })

// Fetch pesan channel
const messages = await sock.newsletterFetchMessages('xxx@newsletter', 10)

// Hapus channel
await sock.newsletterDelete('xxx@newsletter')
```

---

## 🪪 JID Utils

> JID = format unik WhatsApp untuk user, grup, dan channel.

```js
import {
    jidDecode,
    jidNormalizedUser,
    jidEncode,
    isJidGroup,
    isJidNewsletter,
    isJidBroadcast,
    isJidStatusBroadcast,
    areJidsSameUser
} from '@whiskeysockets/baileys'

jidDecode('628123456789@s.whatsapp.net')
// → { user: '628123456789', server: 's.whatsapp.net' }

jidNormalizedUser('628123456789@c.us')
// → '628123456789@s.whatsapp.net'

jidEncode('628123456789', 's.whatsapp.net')
// → '628123456789@s.whatsapp.net'

isJidGroup('120363xxx@g.us')             // true
isJidNewsletter('xxx@newsletter')        // true
isJidBroadcast('status@broadcast')       // true
isJidStatusBroadcast('status@broadcast') // true
areJidsSameUser('628xxx@s.whatsapp.net', '628xxx@lid') // true
```

**Format JID:**

| Tipe | Format |
|---|---|
| User biasa | `628xxxxxxxxxx@s.whatsapp.net` |
| Grup | `120363xxxxxxxxxx@g.us` |
| Newsletter / Channel | `xxxxxxxxxx@newsletter` |
| Status / Story | `status@broadcast` |

---

## 👤 Profil & Privacy

```js
// Update nama profil
await sock.updateProfileName('Nimzz Bot 🤖')

// Update status / bio
await sock.updateProfileStatus('Bot aktif 24 jam!')

// Update foto profil
await sock.updateProfilePicture(jid, { url: 'https://example.com/foto.jpg' })

// Ambil URL foto profil orang lain
const url = await sock.profilePictureUrl('628xxx@s.whatsapp.net', 'image')

// Ambil status seseorang
const status = await sock.fetchStatus('628xxx@s.whatsapp.net')
console.log(status?.status)

// Block user
await sock.updateBlockStatus('628xxx@s.whatsapp.net', 'block')

// Unblock user
await sock.updateBlockStatus('628xxx@s.whatsapp.net', 'unblock')

// Privacy last seen: 'all' | 'contacts' | 'contact_blacklist' | 'none'
await sock.updateLastSeenPrivacy('contacts')

// Privacy foto profil
await sock.updateProfilePicturePrivacy('contacts')

// Privacy status online
await sock.updateOnlinePrivacy('all')

// Privacy story/status
await sock.updateStatusPrivacy('contacts')

// Privacy read receipt (centang biru)
await sock.updateReadReceiptsPrivacy('all')
```

---

## 📡 Events

| Event | Kapan Terjadi |
|---|---|
| `connection.update` | Status koneksi berubah (open, close, qr) |
| `creds.update` | Credentials update — **wajib disimpan!** |
| `messages.upsert` | Pesan baru masuk |
| `messages.update` | Pesan diupdate (dibaca, dihapus, dll) |
| `messages.delete` | Pesan dihapus |
| `messages.reaction` | Ada reaksi pada pesan |
| `message-receipt.update` | Status kirim pesan berubah |
| `presence.update` | Status online / typing seseorang |
| `groups.update` | Info grup berubah |
| `groups.upsert` | Bot masuk grup baru |
| `group-participants.update` | Anggota grup berubah |
| `contacts.update` | Info kontak berubah |
| `call` | Panggilan masuk |

```js
// Handle pesan masuk
sock.ev.on('messages.upsert', async ({ messages }) => {
    for (const msg of messages) {
        if (!msg.message || msg.key.fromMe) continue

        const from     = msg.key.remoteJid
        const isGroup  = isJidGroup(from)
        const sender   = isGroup ? msg.key.participant : from
        const text     = msg.message?.conversation
                      || msg.message?.extendedTextMessage?.text || ''

        console.log(`[${isGroup ? 'GRUP' : 'PM'}] ${sender}: ${text}`)
    }
})

// Handle perubahan anggota grup
sock.ev.on('group-participants.update', ({ id, participants, action }) => {
    // action: 'add' | 'remove' | 'promote' | 'demote'
    console.log(`Grup ${id}: ${action} → ${participants}`)
})
```

---

## 📁 Struktur Folder

```
nimzz-baileys/
│
├── media/                      # Gambar untuk README
│   ├── banner.png
│   └── features.png
│
├── lib/
│   ├── Defaults/               # Konstanta & konfigurasi default
│   │   └── index.js            # LIBRARY_NAME, versi, dll
│   │
│   ├── Signal/                 # Enkripsi Signal Protocol (E2E)
│   │   └── Group/              # Group cipher & session
│   │
│   ├── Socket/                 # Core logic
│   │   ├── socket.js           # Koneksi utama & pairing code
│   │   ├── chats.js            # Profil, privacy, presence + Banner
│   │   ├── messages-send.js    # Kirim semua jenis pesan
│   │   ├── messages-recv.js    # Terima & proses pesan
│   │   ├── groups.js           # Manajemen grup
│   │   ├── newsletter.js       # Channel / newsletter
│   │   ├── business.js         # Fitur bisnis & katalog
│   │   ├── communities.js      # Manajemen komunitas
│   │   └── index.js
│   │
│   ├── Types/                  # TypeScript type definitions
│   ├── Utils/                  # Fungsi-fungsi helper
│   └── WABinary/               # Encoding/decoding protocol WA
│       └── jid-utils.js        # Semua fungsi JID
│
├── WAProto/                    # Protobuf WhatsApp
├── package.json
└── README.md
```

---

## 🙏 Credit

- Base library: [WhiskeySockets/Baileys](https://github.com/WhiskeySockets/Baileys)
- Fork dari: [@itsliaaa/baileys](https://github.com/itsliaaa/baileys) oleh Lia Wynn
- Modifikasi & kustomisasi oleh: **Nimzz**

---

<div align="center">
  <img src="./media/footer.png" alt="Footer" width="60%"/>
  <br/><br/>
  <b>Made with 💜 by Nimzz</b><br/>
  <sub>@whiskeysockets/baileys — WhatsApp Bot Library</sub>
</div>
