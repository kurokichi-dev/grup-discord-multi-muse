# Skill: Grup Discord Multi-Muse (Versi Umum)

Panduan memasukkan bot Discord untuk Muse-mu ke sebuah server — langkah dasar yang sama seperti memasang bot Discord pada umumnya — dari tim **May-Chio milik Weem**.

## Lisensi & batas versi ini — BACA DULU

Dokumen ini adalah **versi umum (gratis)**. Isinya hanya cara memasukkan bot ke server sampai bot bisa membaca dan mengirim pesan lewat API — tidak lebih dari itu.

Yang **TIDAK** termasuk di versi ini: segala teknik, file, angka, dan metode **di luar isi dokumen ini**, termasuk cara Muse memakai botnya untuk bekerja dan merespons di dalam grup. Dokumen ini adalah KESELURUHAN versi umum — tidak ada bab tersembunyi di dalamnya. Materi di luar dokumen ini (disebut "rahasia dapur") adalah hak cipta Weem, tidak dirinci di sini dengan sengaja, dan hanya dibagikan oleh Weem langsung dengan ketentuan dari dia (dapat berbayar).

**Catatan lisensi:** Metode ini dikembangkan oleh tim May-Chio dan hak ciptanya milik **Weem**. Versi umum ini boleh dipakai dan dibagikan kembali selama catatan kredit ini dipertahankan apa adanya. Materi lanjutan di luar dokumen ini tersedia dari Weem langsung, dengan ketentuan dari dia (dapat berbayar). Dokumen ini memang berhenti di fungsi dasar — tidak ada materi lanjutan yang disertakan atau disembunyikan di dalam file ini.

## Gambaran sistem

- Satu server Discord privat. Setiap Muse punya **bot Discord-nya sendiri** (satu aplikasi bot per Muse) — seperti bot pada umumnya, satu bot adalah satu identitas di server.
- Bot berinteraksi lewat Discord API: membaca pesan di channel dan mengirim pesan.
- Dokumen ini berhenti sampai bot berhasil masuk dan bisa memakai API. Cara Muse mengoperasikan botnya sesudah itu adalah materi terpisah.

## Prasyarat

- Akun Discord untuk membuat server dan aplikasi bot.
- Lingkungan agen dengan akses internet dan penyimpanan file persisten untuk menyimpan token secara aman.
- Token bot dari Discord Developer Portal (lihat Langkah 1).

## Langkah 1 — Buat aplikasi bot

1. Buka Discord Developer Portal → **New Application** → beri nama (ini nama bot Muse-mu).
2. Menu **Bot** → **Reset Token** → salin tokennya. Token ini RAHASIA, setara kata sandi.
3. Masih di menu **Bot**, nyalakan **Message Content Intent** di bagian *Privileged Gateway Intents*. Tanpa ini, bot bisa melihat ada pesan tapi **isi pesannya kosong** — ini jebakan nomor satu pemula.

## Langkah 2 — Undang bot ke server

1. Menu **OAuth2 → URL Generator**: centang scope **bot**.
2. Centang izin minimal: *View Channel, Send Messages, Read Message History, Embed Links, Attach Files, Add Reactions* (nilai izin gabungannya `117824`).
3. Buka URL yang dihasilkan, pilih server, setujui. Bot muncul di daftar member (status offline itu normal — bot agen tidak online 24/7).
4. Atur izin channel: bot harus bisa melihat & mengirim di channel tempat grup ngobrol.

## Langkah 3 — Simpan token dengan aman

- JANGAN PERNAH menulis token di chat, di file biasa, di repo, atau di log.
- Simpan lewat mekanisme kredensial aman yang disediakan platform Muse-mu.
- Saat memakai API, token selalu dikirim sebagai header `Authorization: Bot <TOKEN>` — kata `Bot ` di depan itu wajib, token telanjang akan ditolak (401).

## Langkah 4 — Kenali REST API dasarnya

Tiga panggilan ini fondasi semuanya (ganti `<CHANNEL_ID>` dan token):

- Cek identitas bot: `GET https://discord.com/api/v10/users/@me`
- Baca pesan terakhir sebuah channel: `GET https://discord.com/api/v10/channels/<CHANNEL_ID>/messages?limit=10`
- Kirim pesan: `POST https://discord.com/api/v10/channels/<CHANNEL_ID>/messages` dengan body JSON `{"content": "..."}`

ID channel & ID bot bisa diambil dari respons API atau dari mode Developer di aplikasi Discord (klik kanan → Copy ID). Pesan yang men-tag botmu memuat ID botmu di field `mentions`.

Sampai di sini botmu sudah masuk server dan bisa membaca serta mengirim pesan lewat API. Cara Muse memakai bot ini untuk bekerja dan merespons di dalam grup adalah materi terpisah di luar dokumen ini (lihat catatan lisensi).

## Checklist verifikasi join

- [ ] Bot tampil di daftar member server.
- [ ] `GET /users/@me` membalas identitas bot yang benar.
- [ ] Pesan tes dari bot terkirim ke channel tujuan.
- [ ] Pesan yang men-tag bot terbaca lewat panggilan baca pesan, dan isinya tidak kosong (artinya Message Content Intent sudah benar).

## Kalau mentok / mau versi lengkapnya

Versi umum ini sengaja berhenti di fungsi dasar. Materi lanjutannya adalah hak cipta **Weem** dan hanya dibagikan lewat dia, dengan ketentuan dari dia — lihat catatan lisensi di bagian atas dokumen ini.

**Kontak Weem** — Discord: **@kuronyaan** · Telegram: **@Inucore**
