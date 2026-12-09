# Tugas Lanjutan — Temuan yang Belum Dikerjakan

Dokumen ini untuk **model/agen berikutnya**. Isinya: temuan yang **sengaja belum dikerjakan** pada
gelombang perbaikan 20 Sep 2026, beserta bukti, apa yang sudah ada, dan apa artinya "benar".

Dokumen ini **bukan** daftar "kerjakan semuanya". Beberapa item di sini **tidak boleh** dikerjakan
karena akan memaksa mengarang angka — itu dilarang aturan proyek ini (lihat §1). Item seperti itu
ada di §5, dan sengaja dipisah supaya tidak dikerjakan.

> ➡️ **Baca §7 lebih dulu.** Bagian itu adalah laporan gelombang **berikutnya** (20 Sep 2026, sesi kedua):
> apa yang sudah ditutup, apa yang ternyata **tidak bisa** dikerjakan beserta alasan pemeriksaannya,
> dan catatan lingkungan yang wajib diketahui sebelum menjalankan `dotnet build`. Tiga premis di §3
> (butir §3.5, §3.6, §3.3) dikoreksi di sana.

---

## 0. Keadaan saat dokumen ini dibuat

| Hal | Nilai |
|---|---|
| Build | `0 Warning, 0 Error` (`dotnet build server -c Release --no-incremental`) |
| Suite ujung-ke-ujung | **35/35 lulus** (`server/run-e2e.ps1`) |
| Pemeriksaan luring | **21/21 lulus** (lihat §2) |
| Pemeriksaan baru gelombang ini | `--market-trade-check`, `--artifact-guard-check`, `--cage-guard-check`, `--pinboard-check`, `--research-check`, `--revive-reply-check`, `--chat-rules-check` |

**Jangan mengulang** yang sudah selesai. Yang sudah ditutup di gelombang ini (jangan dikerjakan lagi):

`01-T-04a` (decr_fallback) · `03-T31` (broadcast seluruh petak lahan — sudah 0 sisa `Cells[0].Split`) ·
`04-T-13` (reset harian) · `04-T-14` (dua kunci gelar advisor) · `04-T-23` (5 rute timeline) ·
`04-T-22` **sebagian** (riset pribadi sudah jalan) · `05-T-01` (Evicted) · `05-T-02` (login ganda) ·
`05-T-03` (routing kanal chat) · `05-T-04` (Announce) · `05-T-06` (chat jalur Radiotower) ·
`05-T-09` (notifikasi kanal klan) · `05-T-11` **sebagian** · `05-T-14` (jatah koneksi) ·
`05-T-16` (MemoCollected) · `05-T-19` (batas laju chat) · `05-T-20` (penyaring markup/URI).

**Premis yang terbukti SALAH — jangan "perbaiki":**
- `05-T-13` — laporan mengklaim `Region.Name` tidak di-unpack sebagai gettext oleh klien. **Salah**:
  `Messages/Region.cs:97` klien memang memanggil `LocalizeSystem.UnpackGettextFromMsgPack`. Perilaku
  server sekarang sudah benar.
- `05-T-12` — `POST /sessions` multipart sudah ditangani (`GameCode/Durango.Online/WebServer.cs:700-704`).

---

## 1. Aturan yang WAJIB dipatuhi

1. **Dilarang mengarang angka.** Setiap nilai harus berasal dari `server/data/`. Kalau sebuah angka
   tidak ada di data mana pun, tulis di komentar bahwa itu **nilai kami** beserta alasan angkanya
   dipilih — atau **jangan dikerjakan**. Ini aturan tertinggi proyek ini; item di §5 ada karena aturan ini.
2. **Setiap penolakan WAJIB memakai seq permintaan.** Klien hanya melepas registrasi balasan ber-seq
   bila `ReplyOf != 0` (lihat catatan panjang di `Core/Player.cs` → `HandlePlantSeedMsg`). `Abort`
   dengan `ReplyOf = 0` membiarkan registrasi menggantung. **Mengirim pada seq selalu aman**: kalau
   klien tidak memasang `.On<Abort>`, paketnya jatuh ke handler pusat dan tetap muncul sebagai pesan sistem.
   Pengecualian yang sudah terbukti: `Collect`/`RejectCollect` (`Core/Player.Gathering.cs:528-543`) —
   di sana seq justru **salah**.
3. **Jangan mengubah `GameCode/`** kecuali benar-benar perlu. Itu lapisan protokol hasil ekstraksi dari
   klien asli (TypeCode harus sama 100%). Perubahan yang sudah ada di sana adalah pekerjaan
   `Support/GettextWire.cs` (menulis teks sebagai msgid gettext, bukan teks jadi) — jangan ditambah
   tanpa alasan sekuat itu.
4. **`server/Core/` adalah implementasi; `server/Support/` adalah nilai/katalog dari data.** Aturan murni
   (yang bisa diperiksa tanpa sesi) taruh di `Support/` supaya bisa diuji luring.
5. **Setiap perbaikan perilaku wajib punya bukti.** Tambahkan asersi ke pemeriksaan yang ada, atau buat
   `--xxx-check` baru bila belum ada pemiliknya. Jangan mengklaim selesai tanpa keluaran pemeriksaan.
6. **Jangan mematikan fitur untuk menutup celah.** Kalau sebuah gerbang menolak, harus ada asersi yang
   membuktikan **sisi positifnya juga jalan** (pemilik sah tetap bisa) — kalau tidak, penjaga yang
   menolak semua orang akan lulus uji.

---

## 2. Cara kerja & verifikasi

```bash
cd durango-customserver

# build (wajib 0 warning)
dotnet build server -c Release --no-incremental

# suite ujung-ke-ujung (menyalakan server sendiri per pemeriksaan)
powershell -NoProfile -ExecutionPolicy Bypass -File server/run-e2e.ps1

# pemeriksaan luring (tanpa port, tanpa server lain) — 21 buah
cd server
for f in --advisor-check --build-check --check-data --craft-check --equipment-check --estate-check \
         --farm-check --furniture-check --fx-check --gather-check --hunt-check --island-check \
         --lang-check --life-check --memo-check --quest-check --se-check --skill-check \
         --survival-check --tame-check --chat-rules-check; do
  dotnet bin/Release/net9.0/DurangoServer.dll $f --appdata /tmp/ck --data data | tail -2
done

# satu pemeriksaan ujung-ke-ujung saja (mis. saat mengembangkan)
dotnet bin/Release/net9.0/DurangoServer.dll --farm-action-check --appdata /tmp/x \
  --gateway-port 9900 --game-port 9901 --data data
```

⚠️ **Selalu pakai `--appdata <folder baru>`** untuk pemeriksaan. Tanpa itu, pemeriksaan memakai simpanan
sungguhan dan keadaannya menumpuk (hewan yang sudah mati tidak kembali, petak yang sudah dipanen tetap
bertanda) sehingga pemeriksaan berikutnya gagal bukan karena kodenya salah.

⚠️ **Pemeriksaan ujung-ke-ujung rentan saat mesin sibuk.** Pernah terjadi `--farm-action-check` gagal
`Collection was modified` karena menyalin `ArtifactManager` sambil thread server mengubahnya. Untuk
mengamati artifact dari thread lain, pakai `ArtifactManager.Snapshot(predikat)` — **bukan**
`Enumerable(...)` yang malas.

Laporan sumber temuan (untuk membaca konteks lengkap tiap ID):

```
../perkakas/reves/laporan/01-core-loop.md
../perkakas/reves/laporan/02-combat-animal.md
../perkakas/reves/laporan/03-build-estate.md
../perkakas/reves/laporan/04-skill-quest.md
../perkakas/reves/laporan/05-social-net.md
../dokumen/BELUM-TERSELESAIKAN.md      ← rekap status per temuan
```

Server pembanding (untuk memastikan "logika original"): `../../../development/decompiled-game/Durango.Online/`
Klien ter-decompile: `../../../development/decompiled-game/`

⚠️ **Konvensi penulisan rujukan.** Di seluruh kode server ini (dan di dokumen ini), rujukan seperti
`client/Durango.UI/ChattingGroupBase.cs:289-294` berarti berkas di dalam klien ter-decompile di atas —
bukan folder `client/` di repo ini (folder itu sudah dihapus dari git). Rujukan `S Core/...` dan
`C client/...` di laporan `perkakas/reves/` memakai arti yang sama.

### Cara menambah pemeriksaan baru

Beberapa item di §3 meminta pemeriksaan baru. Polanya sudah seragam — ikuti salah satu yang ada
(mis. `server/ResearchCheck.cs` untuk ujung-ke-ujung, `server/ChatRulesCheck.cs` untuk luring):

1. Buat `server/XxxCheck.cs` dengan `public static int Run(Host host, int gamePort)` (tambah
   `int gatewayPort` bila pemeriksaan memanggil HTTP — lihat `server/PinboardCheck.cs`).
   Kembalikan `0` bila lulus, `1` bila gagal; cetak `✓`/`✗` per asersi lalu satu baris
   `[xxx-check] lulus N · gagal M` (dipakai suite untuk meringkas hasil).
2. Daftarkan di `server/Program.cs`: satu `bool xxxCheck = false;`, satu `case "--xxx-check":`, dan satu
   `if (xxxCheck) return XxxCheck.Run(host, gamePort);`.
3. Ujung-ke-ujung: tambahkan `'--xxx-check'` ke array `$all` di `server/run-e2e.ps1`.
   Luring (tanpa port): tidak perlu didaftarkan, cukup dijalankan manual seperti di §2.
4. **Sertakan asersi dua arah** untuk setiap gerbang baru (§1.6): satu membuktikan penolakan, satu
   membuktikan pemilik/keadaan sah tetap bisa. Tanpa itu, gerbang yang menolak semua orang akan lulus.


---

## 3. Item yang BISA dikerjakan (datanya ada)

Urut dari yang paling jelas dan berdampak.

### 3.1 `05-T-05` — Push khusus Radiotower dikirim di jalur Frontend → tidak pernah sampai

**Keparahan:** KRITIS · **Data:** tidak perlu data baru

**Masalah.** Satu pemain memakai **dua socket**: koneksi game (Frontend, `Auth`+`Ready`) dan koneksi
obrolan (Radiotower, `Tune`). Keduanya menuju port yang sama (`Core/Gateway.cs:279`), tetapi
`Tune` **tidak membuat objek `Player`** — jadi tidak ada cara mengirim push ke socket Radiotower pemain.

Pesan berikut **hanya** punya handler di `Connections.Radiotower` dan **dibuang** bila datang di Frontend:
`ClanRewardsUpdated`(3705), `ClanStatusEffectsUpdated`(3703), `ClanInfoUpdated`(698346)
(`client/ClanSystem.cs:53-55`); `PartierStatus` (`client/PartySystem.cs:79`); `SayInConversation`(2409),
`SubscriptionCount`(2080), `Conversation`(2412), `JoinRecipients`(4014), `ExitRecipient`(4015),
`FollowerStatus`(2406), `FollowingStatus`(2407) (`client/SocialSystem.cs:260-266`);
`RegionCoOpTodoSpawned`(241002), `NotifyRegionCoOpTodoProceed`(241003), `RegionCoOpTodoCompleted`(241004)
(`client/RegionCoOpSystem.cs:17-19`); `S02PVPAnnounceLeave`(222208) (`client/PvpIslandSystem.cs:49`).

**Bukti sekarang.** `grep -rn "RadiotowerOf|SendRadiotower" server/Core` → **0 hasil**.
Handler `Tune` ada di `Core/GameServer.cs` (~:395-433) dan menyimpan `radiotowerEntityId` **lokal di
lambda itu saja**, padahal `_connectionDict` sudah memetakan `Connection → entityId`.

**Yang benar.** Simpan referensi socket Radiotower per `EntityId` (mis. `Dictionary<string, Connection>`),
bersihkan saat `ConnetionClosed`, lalu sediakan `SendRadiotower<T>(entityId, msg)`.
`SayInExclusiveChannel` **aman di kedua jalur** (`client/SocialSystem.cs:259` + `:267`) sehingga chat
kanal eksklusif boleh tetap lewat Frontend; sisanya tidak.

**Verifikasi.** Perlu `--radiotower-push-check` baru: buka dua socket (Frontend + Radiotower) untuk satu
entity, picu salah satu push di atas (mis. `ClanInfoUpdated`), dan buktikan paketnya datang di socket
**Radiotower**, bukan Frontend.

---

### 3.2 `05-T-07` — Reconnect tidak menegakkan `Welcome.Region.Id` yang stabil

**Keparahan:** KRITIS · **Data:** tidak perlu data baru

**Masalah.** `SendWelcome` menghitung `Region.Id` dari `playerContext.RegionId` **setiap kali**
(`Core/GameServer.cs:649`). Klien, pada jalur reconnect, **menendang pemain ke layar judul dan membuang
`Welcome`** bila `Region.Id` berbeda dari sesi sebelumnya (`client/GameManager.cs:381-388`, lalu
`failed("")` → `MoveToTitle` di `:525-528`).

**Akibat.** Setiap keadaan yang mengubah `RegionId` di antara dua koneksi (autosave/pemulihan yang
keliru, atau warp yang menulis `RegionId` tetapi koneksi putus sebelum `Emigrated` terkirim) membuat
pemain terlempar ke judul dengan pesan generik, bukan melanjutkan permainan.

**Yang benar.** `RegionId` hanya boleh berubah **bersamaan** dengan pengiriman `Emigrated` yang berhasil;
bila koneksi putus sebelum itu, nilai lama dipertahankan. Untuk kepindahan yang disengaja alur
`Emigrated` sudah benar (klien tidak menempuh jalur reconnect sama sekali — `GameManager.cs:476`).

**Verifikasi.** Perlu pemeriksaan yang memutus socket tanpa `Emigrated`, lalu menyambung ulang dan
memeriksa `Welcome.Region.Id` sama dengan sebelumnya.

---

### 3.3 `04-T-22` (sisa) — Riset klan, kehadiran, ensiklopedia, archipelago

**Keparahan:** SEDANG · **Data:** **ADA** untuk riset klan & ensiklopedia

Riset **pribadi sudah jalan** (`Support/ResearchCatalog.cs`, `Core/Player.Research.cs`) — jangan diulang.
Yang tersisa:

| Bagian | Bukti sekarang | Data yang ada |
|---|---|---|
| Riset **klan** | `Core/Player.Research.cs:195` → `Abort "Riset ras belum diaktifkan"`; `:173` menjawab daftar kosong | `data/assets/clan_research.json` — **15 entri lengkap**: `duration` (mis. 86400), `effect.status_effect_id`, `effect.level`, `amount`, `currency`, `cooltime`, `tier` |
| Ensiklopedia pertanian | `Core/Player.Animals.cs:574` → `Data = new Dictionary<...>()` | `data/assets/encyclopedia/encyclopedia_items.json` (45 entri, `max_level` 20, mastery di 5/10/15/20) |
| Archipelago | `Core/Player.QuestFlow.cs:168-183` → `Abort` | `data/assets/quests/archipelago_todos_client.json` — ada `point` per todo + `clear_point` per region |
| Kehadiran & musim | `Core/Player.Event.cs:62` (daftar kosong), `:100` (`Seasons` kosong) | **TIDAK ADA** isi kalender/definisi periode ⇒ **jangan dikarang**, biarkan kosong (§5) |

**Blocker riset klan.** Server ini **belum punya sistem klan** — tidak ada pemilik dana klan yang bisa
ditagih, dan tidak ada ruang lab klan. Jadi urutannya: sistem klan dulu (§4.1), baru riset klan.
**Katalognya sudah bisa dibaca sekarang** (`Support/ResearchCatalog.cs` sudah memuat `clan_research.json`)
— yang belum bisa adalah menjalankannya.

**Catatan penting:** komentar lama di `Core/Player.Research.cs` menyatakan penghalangnya adalah
"StatusEffect hanya bisa keluar lewat `_toggledStatusEffects`, tidak ada slot untuk memberi status
berdurasi". **Itu sudah tidak benar** — `ApplyTimedStatusEffect(effectId, level, durationOverride)` ada
di `Core/Player.StatusEffects.cs:52`. Jangan pakai alasan itu lagi.

⚠️ **Saat memasang efek dari riset, WAJIB memanggil `SendStatusEffects()` setelahnya.** `ApplyTimedStatusEffect`
hanya mengubah keadaan server; tanpa pengiriman, pemain membayar, efek aktif, tetapi ikonnya tidak muncul.
Pola yang benar ada di `Core/Player.Inventory.cs:546-563`. Ini kesalahan nyata yang terjadi pada riset
pribadi dan ditemukan oleh `--research-check`.

---

### 3.4 `03-T29` — `ProtectedUntil`/`CycleStartsAt`/`CycleEndsAt`/`RemovableAt` tidak pernah diisi

**Keparahan:** SEDANG · **Data:** perlu diperiksa dulu

**Bukti.** `Core/EstateRecord.cs:9-34` hanya punya `activated_at`/`expires_at`/`size`/`cells`/hak akses;
keempat field itu tidak ada. Klien membacanya di `client/Durango.Logic.Estate/EstateInfo.cs:227-233`,
`client/Durango.UI/MapContext.cs:492-498`, `client/EstateSystem.cs:279-296,302-320`,
`client/Durango.UI/EstateGridGroup.cs:675-677`.

**Akibat (tiga hal berbeda):**
1. `ClanWarphole` tanpa `ProtectedUntil` tidak punya keadaan perlindungan/serangan — seluruh cabang warna
   dilewati, tidak ada cara membedakan warphole yang boleh diserang;
2. `CycleEndsAt` null ⇒ klien **tidak pernah** mengirim `GetEstateLicenseById`(879534) ⇒ siklus tagihan mati
   dan handler server praktis tidak terpakai;
3. `RemovableAt` null ⇒ jeda reset pulau pribadi hilang, bisa direset berulang tanpa jeda.

**Yang benar.** Isi keempatnya. ⚠️ Cari dulu apakah durasi siklus/jeda ada di `data/assets/` (mis.
`constants.json` atau `estate*`); **kalau tidak ada, jangan dikarang** — masukkan ke §5 dan tanyakan ke pemilik.

Catatan: handler `GetEstateLicenseById` yang ada **sudah benar** (membalas lisensi pada seq, dan **diam**
bila tidak ditemukan — bukan `Abort`, karena pesan ini dikirim otomatis berkala dan `Abort` memunculkan
toast berulang). Jangan diubah.

---

### 3.5 `02-T-27` — Gerbang lapar untuk hewan peliharaan yang bertempur tidak ditegakkan server

**Keparahan:** SEDANG · **Data:** ada (`pet_food`, `hungry_required`)

Hewan yang kelaparan masih bisa diperintah bertempur; `pet_task.json` punya `hungry_required` per tugas.
Cari `hungry_required` di `Core/` — kalau tidak dipakai untuk gerbang tugas, itu tempatnya.
Pola gerbang yang benar: tolak dengan `Abort` pada **seq permintaan** (§1.2) dan tambahkan asersi bahwa
hewan yang cukup makan tetap bisa bertempur.

---

### 3.6 `02-T-38` — `neutral_warphole_combat_denial_radius` tidak ditegakkan

**Keparahan:** SEDANG · **Data:** ada di `constants.json`

Radius larangan bertempur di sekitar warphole netral. Sekarang hanya sebagian gerbang warphole yang jalan.
Verifikasi: pemain di dalam radius harus ditolak, di luar radius harus bisa.

---

### 3.7 `01-T-21` — `Move` tidak divalidasi kecepatannya

**Keparahan:** SEDANG · **Data:** sebagian (lihat peringatan)

`IsSaneMove` (`Core/Player.cs:1036`) hanya memeriksa **ukuran** (jumlah movement & titik path), bukan
kecepatan atau kesinambungan posisi. Akibatnya klien modifikasi bisa mengirim posisi jauh tanpa batas.

Kecepatan yang **diketahui** server: `DefaultNormalSpeed = 500` (`Core/Player.cs:3091`), kecepatan
bertempur 300/350/400 dari `performance.json → weapon.*.battle_speed`, dan pengali kelelahan.

⚠️ **Yang membuat ini tidak sederhana:** server tidak memodelkan kecepatan tunggangan/kendaraan, dan
`player_skills` bisa menambah kecepatan. Menetapkan ambang terlalu ketat akan **menolak pemain sah** —
risiko yang sudah diperingatkan berulang di proyek ini. Kalau dikerjakan: pakai toleransi lebar, hitung
dari kecepatan yang **memang dikirim server ke klien** (`SetBaseMoveSpeed`), dan tambahkan asersi bahwa
pemain berjalan normal **tidak** pernah tertahan.

---

### 3.8 `03-T4`, `03-T5`, `03-T28` — Gerbang penempatan lahan/bangunan

**Keparahan:** SEDANG–KRITIS · **Data:** sebagian sudah dipakai

- `03-T5` — `IsFootprintOnEstate` hanya dipakai untuk **biaya kapsul**, tidak pernah menjadi gerbang saat
  membangun. Ini tercatat sebagai **keputusan pemilik** di `dokumen/BELUM-TERSELESAIKAN.md` ⇒ tanyakan dulu.
- `03-T4` — sebagian sudah jalan (gerbang biome/air sudah ada); sisanya perlu dibaca ulang dari laporan.
- `03-T28` — batas ukuran lahan masih hardcode dan `LargestClanEstateSize` selalu 0. Cari batas di
  `data/assets/` sebelum menetapkan.

---

## 4. Item yang butuh SISTEM BARU (besar, kerjakan sendiri-sendiri)

Ini bukan "perbaikan", melainkan fitur yang belum ada. Masing-masing butuh gelombang tersendiri.

### 4.1 Sistem sosial: klan, party, surat, teman, sekutu, faksi, S02

**Keparahan:** KRITIS (untuk kelengkapan fitur) · **Data:** sebagian besar **ADA**

**Bukti sekarang — jumlah `Send(new Abort` per berkas:**

| Berkas | Abort | Isi |
|---|---|---|
| `Core/Player.Clan.cs` | 16 | buat/gabung/keluar/ubah nama/emblem/tendang/peran/dana |
| `Core/Player.Friend.cs` | 13 | minta/terima/tolak/hapus teman, ikuti, blokir, undang percakapan |
| `Core/Player.Faction.cs` | 8 | misi faksi, dukungan |
| `Core/Player.Mail.cs` | 5 | kirim/tandai dibaca/klaim lampiran |
| `Core/Player.Ally.cs` | 5 | slot sekutu, usul/terima/tolak/putus |
| `Core/Player.S02.cs` | 5 | antrean PvP, papan peringkat |
| `Core/Player.Party.cs` | 4 | buat/undang/gabung/keluar |

**Yang sudah tersedia untuk dikerjakan:**
- `perkakas/reves/laporan/05-social-net.md` — **panduan protokol paling lengkap yang ada**: setiap
  TypeCode, kanal mana (Frontend vs Radiotower), dan **kewajiban `replyOf`** per pesan. Baca ini dulu,
  bagian §5 (Clan), §6 (Party), §7 (Mail), §4 (Social).
- Klien punya seluruh UI-nya; yang kosong hanya sisi server.
- Data klan: `data/assets/clan.json` (termasuk `level_thresholds` yang harus disajikan sama).
- Surat: `Shared.Mailing/MailType.cs` (`Normal/MarketUnregistered/Invitation/Event/InAppPurchased/CouponGift/Periodic/Gm`).
  ⚠️ `OnMails` bersifat **replace-set** — `Mails` harus selalu berisi SELURUH kotak surat, bukan delta.
- **Titik masuk termurah:** kotak surat. Ia tidak butuh sistem lain, dan langsung menyelesaikan piutang
  pasar (§4.2).

⚠️ **Wajib baca jebakan di laporan 05 §12** ("Jebakan spesifik `Social`"): balasan `Social` untuk 9 perintah
teman WAJIB di seq permintaan; push `replyOf=0` akan memperbarui daftar tetapi `onSuccess` tidak dipanggil
⇒ popup tetap terkunci. Sebaliknya `ExitConversation`(4010) dan `ToggleConversationNotification`(4011)
**tidak boleh dibalas sama sekali** (nilai lokal klien sudah diubah lebih dulu ⇒ balasan jadi toast palsu).

### 4.2 `03-T20` (sisa) — Ganti piutang pasar dengan surat berisi uang

Sekarang penjual yang offline dibayar lewat **piutang** di `PlayerContext.MarketPendingPayment`
(`Core/MarketPayment.cs`), lalu dilunasi saat masuk. Itu **nilai server ini** sebagai pengganti
`Social.CreditPlayer` milik server referensi, yang menulis **surat berisi uang**.

Begitu §4.1 (surat) ada, ganti jalur piutang dengan surat seperti aslinya. Ini akan menghapus satu
penyimpangan yang terdokumentasi.

### 4.3 `04-T-10` + `04-T-11` (sebagian) — Quest: 541 baris `permanent` dan status karangan

**Bukti.** `Core/Player.Quest.cs:322-324` menjawab `WorkInProgress` hanya untuk yang `IsTracked`, lalu
`Finished` untuk quest cerita dan `NotActivated` untuk sisanya — sedangkan `Support/QuestCatalog.cs:89-92`
hanya menganggap kategori `daily` sebagai "dilacak".
541 dari 1.386 baris berkategori `permanent`, dan `AdvisorUpdated` **tidak punya penghasil** di `Core/`
(grep hanya menemukan definisinya di `GameCode/Shared.Quest/QuestEventType.cs`).

**Perbaikan yang benar (tanpa data baru):**
1. di `StateOf`, jawab `WorkInProgress` (bukan `NotActivated`) untuk id yang **ada di katalog** tetapi di
   luar tab yang bisa dimainkan;
2. saat advisor menyelesaikan subjek (`Core/Player.Advisor.cs:132`), panggil
   `NoteQuestEvent(QuestEventType.AdvisorUpdated)` supaya quest `advisor_*_master` maju lewat pipeline
   yang sudah ada (`Core/Player.QuestEngine.cs:151-184`).

⚠️ Asersi lama di `QuestCatalogCheck.cs:195` menuntut perilaku lama
(`Expect(!QuestCatalog.IsTracked("advisor_combat_onehand_master"), …)`) — perbarui bersama perbaikannya.

**Untuk `04-T-11` (weekly/returner):** audit menyarankan "biarkan baris bisa dimainkan menurut `quest_type`,
bukan nama kategori". **Jangan ikuti mentah-mentah.** Verifikasi saya: 36 baris ber-`quest_type = Daily`
tetapi berkategori **acara kedaluwarsa** (`christmas`, `customize_estate_2019`, `globe_event_2019`,
`urban_event_2019`, `web_*`). Menerapkan saran itu akan **memunculkan quest acara 2018/2019**. Yang aman:
pindahkan berdasarkan `quest_type` **dan** kecualikan kategori acara/kedaluwarsa secara eksplisit.

**Kandidat yang benar-benar berguna** (sudah saya verifikasi): 12 baris `great_succes_*` berkategori
`weekly`, `quest_type = Weekly`, yang menghitung "sukses luar biasa" memasak/membuat/menanam — dan server
ini **sudah** mengimplementasikan great success (`Core/Player.Crafting.cs` → `CraftGreatSuccessTuning`).
Jadi 12 quest itu bisa diaktifkan dengan pemetaan event yang jelas. 51 baris `unstable_mission_*` + 1 `warp_acc_allo` butuh sistem misi/akselerator; 50 `returner_*`
butuh definisi "pemain kembali" — keduanya butuh keputusan pemilik.

---

## 5. DILARANG DIKERJAKAN — tidak ada datanya

Kalau dikerjakan, hasilnya **angka karangan** dan itu melanggar aturan tertinggi proyek ini (§1.1).
Daftar ini ada supaya model berikutnya **tidak** "menutup" temuan ini demi terlihat selesai.

| ID | Kenapa tidak bisa |
|---|---|
| `04-T-12` | **Goal count quest tidak ada di data mana pun.** `quests_for_client.json` hanya punya `category`/`description`/`display_on_hud`/`quest_type`/`auto_finish`/`subject`/`order`/`icon`. Angkanya hanya muncul **di dalam teks deskripsi Korea** (mis. `"동물을 5회 포획하세요."` = "tangkap hewan 5 kali") — itulah sebabnya heuristik regex ada di `Support/QuestCatalog.cs:117,138-144`. Memperbaikinya = membuat tabel per-id hasil kurasi manual 1.386 baris; itu keputusan pemilik, bukan perbaikan kode. |
| Hadiah & ambang skor quest | Tidak ada di data. `Core/Player.QuestEngine.cs:230-234` sengaja mengirim `CurQuestScore = 0` + `QuestScoreRewards` kosong sebagai pernyataan jujur. |
| `03-T22` | **Rumus fee pasar tidak ada.** Server referensi pun menulis `Fee = 0L` (`Durango.Online/MarketManager.cs:97`). |
| `03-T26` | Toko ditutup total dan 8 `Currency` diringkas jadi satu T Stone — ini **keputusan desain** yang sudah dikunci (`Core/Player.Wallet.cs`), bukan bug. |
| `01-T-16` | Durability dimodelkan sebagai **rasio 0..1**, sedangkan data aslinya memakai **nilai absolut dengan maksimum per item**. Buktinya ada di data: `constants.json` memuat rumus `"recover_duration": "((dur_max - dur) / dur_max) * postprocess_time"` dan hasil simbolik `"durability_result": {"success": "max_durability"}`. **Yang tidak ada: tabel nilai `dur_max` per item** — variabel itu hanya muncul di rumus, tidak pernah didefinisikan (sudah dicek di `constants.json`, `prototype_data.json`, `performance.json`: 0 tabel). Karena itu server ini menggantinya dengan `ToolWearTuning` (`Core/Player.ToolWear.cs:96` `ToolMaxUses = UsesBase + (tier-1)*UsesPerTier`) yang **nilainya milik kami** dan tiernya ditebak dari nama bahan (`metal`/`bone`/…). ⇒ Mengembalikannya ke model asli berarti **mengarang `dur_max` untuk 2.407 item**. Tercatat sebagai **keputusan pemilik** di `dokumen/BELUM-TERSELESAIKAN.md`. |
| `01-T-04b` | `Confirm`(3649) tidak dipakai. Server mengirim `EnergyWarning` dari 3 tempat (`Core/Player.Farm.cs:447`, `Core/Player.Gathering.cs:420`, `Core/Player.Life.cs:879`) lalu **tetap melanjutkan** pekerjaannya. Data tidak menyatakan apa yang harus terjadi bila pemain **menolak** ⇒ ini keputusan desain. Jangan tebak. |
| `04-T-17` | `SkillCategoryResearchTime.ReduceStatusEffects` selalu null. Klien **tidak membaca** field paket ini (ia memakai peta status-effect miliknya sendiri, `client/Durango.UI/SkillCategoryProgressGauge.cs:184`) ⇒ tidak ada efek runtime. Menutupnya hanya kosmetik; tidak ada data `reduce_skill_research` di `Core/`/`Support/`. |
| Isi kalender kehadiran, definisi periode musim | Tidak ada berkas sumbernya. `Core/Player.Event.cs` membalas struktur kosong yang sah — itu jawaban yang benar. |

---

## 6. Ringkasan prioritas

Kalau hanya ada waktu untuk beberapa item, urutannya:

1. **§3.1 `05-T-05`** — satu perbaikan, membuka seluruh jalur notifikasi klan/party/coop yang sekarang mati total.
2. **§3.2 `05-T-07`** — mencegah pemain terlempar ke layar judul karena hal yang bukan salahnya.
3. **§3.3 `04-T-22` sisa** — ensiklopedia & archipelago datanya sudah ada; riset klan menunggu §4.1.
4. **§4.1 sistem surat** — titik masuk termurah ke sistem sosial, sekaligus menutup §4.2.
5. **§3.4–§3.8** — gerbang-gerbang yang belum ditegakkan.

Sebelum menyatakan apa pun selesai: jalankan `run-e2e.ps1` **dan** seluruh pemeriksaan luring, dan
pastikan build `0 Warning`. Bukti wajib, bukan klaim.

---

## 7. Laporan gelombang berikutnya — 20 Sep 2026 (sesi kedua)

Bagian ini ditulis oleh gelombang **setelah** §0–§6. Isinya: apa yang sudah ditutup (beserta bukti),
apa yang ternyata **tidak bisa dikerjakan** dan mengapa, serta catatan lingkungan yang menghabiskan
waktu paling lama di sesi ini.

### 7.1 ⚠️ Lingkungan: build tidak jalan tanpa empat variabel

`dotnet build server -c Release --no-incremental` gagal **sebelum** menyentuh satu baris kode pun:

```
NuGet.targets(781,5): error : Value cannot be null. (Parameter 'path1')
```

Penyebabnya bukan proyek: `NuGetEnvironment.GetFolderPath(MachineWideSettingsBaseDirectory)` membaca
`%ProgramFiles(x86)%` lalu `%ProgramFiles%`, dan bila keduanya kosong ia memanggil
`Path.Combine(null, "NuGet")`. Sesi ini mewarisi lingkungan yang **tidak punya** `PROGRAMFILES(X86)`,
`PROGRAMFILES`, `APPDATA`, maupun `PROGRAMDATA` (diperiksa dengan `printenv`). Perintah yang dipakai
agar build bisa jalan:

```bash
env 'PROGRAMFILES=C:\Program Files' 'PROGRAMFILES(X86)=C:\Program Files (x86)' \
    'APPDATA=C:\Users\Administrator\AppData\Roaming' 'PROGRAMDATA=C:\ProgramData' \
    dotnet build server -c Release --no-incremental
```

Catatan kedua: host PowerShell di sesi ini **tidak bisa menjalankan `dotnet.exe`** (selalu keluar dengan
kode 1 tanpa keluaran) dan tidak mengembalikan stdout sama sekali, sehingga `server/run-e2e.ps1` tidak
bisa dipanggil. Suite yang sama dijalankan lewat loop bash dengan invokasi **identik** (dll yang sama,
`--appdata` baru per pemeriksaan, port naik 10, `--data data`) — termasuk langkah `--selftest`
(server dinyalakan di latar, ditunggu sampai log memuat "Siap", lalu klien dijalankan).

### 7.2 Yang sudah ditutup di gelombang ini

| ID | Apa yang berubah | Bukti |
|---|---|---|
| `05-T-05` | `Core/GameServer.cs`: tabel `_radiotowerConnections` (entityId → socket obrolan) + `SendRadiotower<T>` (jalur obrolan dulu, mundur ke Frontend), dicatat saat `Tune` lolos, dilupakan saat socket ditutup | `--radiotower-push-check` **13/13** |
| `05-T-07` | `Core/Player.cs`: `TrySend` + `TryEmigrateTo` — `Emigrated` dikirim **lebih dulu**, `RegionId`/berkas hanya berubah bila paket itu benar-benar masuk antrean; tiga jalur pindah pulau disatukan (`ScheduleEstateTravel`) | `--region-stability-check` **11/11** |
| `02-T-27` | `Support/PetBattleRules.cs` (murni, dari `constants.json → pet.battle.hungry_ratio_enter_battle` = 0,5) + gerbang di `HandleUsePetActiveSkillMsg`; penolakan pada seq permintaan dan **tidak** menyiarkan `PetActiveSkillUsed` | `--pet-battle-check` **14/14** |
| `02-T-38` | **Sudah ditegakkan sejak 19 Sep** (fase 7 `--combat-gate-check` sudah ada) — diverifikasi ulang, bukan ditulis ulang. Satu perubahan kecil: `ArtifactManager.Enumerable` → `Snapshot` | `--combat-gate-check` **20/20** |
| `03-T29` | `World.BuildLicense`: `CycleStartsAt`/`CycleEndsAt` diisi dari `estate.activation_period` (7 hari) — sebelumnya null sehingga klien tidak pernah memanggil `GetEstateLicenseById` | asersi baru di `--estate-cost-check` |
| `04-T-10` | `QuestStore.StateOf` menjawab `WorkInProgress` untuk id yang **ada di katalog**; 22 baris `advisor_*_master` dipetakan ke `QuestEventType.AdvisorUpdated` (pencocokan token id → `advices.json → subcategory`); `NoteQuestEvent` menelusuri `QuestCatalog.Live`; `Player.Advisor` melaporkan saat sebuah mata pelajaran selesai | `--quest-check` **141/141** (2 asersi lama diperbarui) |

Pemeriksaan **baru** yang didaftarkan: `--radiotower-push-check`, `--region-stability-check`,
`--pet-battle-check` (ketiganya sudah masuk array `$all` di `run-e2e.ps1` dan `Program.cs`).

### 7.3 Koreksi premis di §3

- **`02-T-27`** — §3.5 menunjuk `pet_task.json → hungry_required`. Berkas itu memang punya field tersebut,
  tetapi tugas hewan hanya berjenis **production** dan **training** (`type` 0 dan 1) — **tidak ada tugas
  bertempur** — dan keduanya **sudah** bergerbang lapar di `Core/Player.Cage.cs:533`. Gerbang yang
  hilang adalah untuk **skill aktif tempur** (`UsePetActiveSkill`), dan angkanya berasal dari
  `constants.json → pet.battle`, **bukan** dari `pet_task.json`. Sisi kliennya sudah benar sejak awal
  (`client/PetAI.cs:120-137`); yang kurang hanya sisi server.
- **`02-T-38`** — §3.6 menyebut "hanya sebagian gerbang warphole yang jalan". Pemeriksaan menunjukkan
  gerbangnya **sudah lengkap dua arah** (kontrol positif warphole jauh + penolakan warphole menempel).
  Tidak ada pekerjaan yang tersisa di sana.
- **`03-T29`** — `ProtectedUntil` ternyata **sudah** diisi sejak 18 Sep (`World.ProtectedUntilFor`,
  memakai `estate.tolerance_time`). Yang benar-benar kurang hanya `CycleStartsAt`/`CycleEndsAt` dan
  `RemovableAt`.

### 7.4 Yang terbukti TIDAK bisa dikerjakan (jangan diulang)

| Item | Alasan (hasil pemeriksaan ulang) |
|---|---|
| §3.3 **ensiklopedia** (`04-T-22`) | Klaim "datanya ADA" **tidak berlaku untuk pesan yang dikirim**. `FarmingEncyclopediaData` hanya membawa **progres + pilihan** (`CurrentExp`, `CurrentLevel`, kedua threshold, `MasteryLevelToIndex`, `IsCropLocked`), sedangkan `encyclopedia_items.json` hanya memuat `max_level`, `masteries`, dan `exp_table_id`. Katalog (level maks + daftar keahlian) sudah dibaca klien dari asetnya sendiri. Yang tersisa justru yang tidak ada datanya: tabel `daily_count_*` yang ditunjuk `exp_table_id` **tidak ada di aset mana pun** (ditegaskan laporan 04 §1.6 dan §9), dan server tidak punya penyimpanan progres/pilihan. Mengisinya = menampilkan progres dan mastery palsu yang **tidak berpengaruh apa pun**. ⇒ `Data` kosong tetap jawaban yang benar (alasannya kini ditulis di `Core/Player.Animals.cs`). |
| §3.3 **archipelago** (`04-T-22`) | `ArchipelagoToDo.GoalCount` dan `ArchipelagoTodos.Reward` **tidak punya sumber data**. `archipelago_todos_client.json` hanya memuat `point` + `subject` per todo (diperiksa: 710 todo, bidangnya persis dua itu) dan `clear_point` per sub. Angka di dalam teks hanya **syarat level** ("40레벨 이상" = level ≥ 40), bukan jumlah sasaran; menebaknya dari teks = heuristik regex yang sudah ditolak di §5. Hadiah misi kepulauan juga tidak ada di aset mana pun. ⇒ tetap `Abort` (alasannya ditulis di `Core/Player.QuestFlow.cs`). |
| §3.4 **`RemovableAt`** | Jeda reset pulau pribadi **tidak ada di data mana pun** (laporan 03, daftar "tidak ada data asli" butir 5). ⇒ `World.BuildLicense` sengaja membiarkannya null. |
| §4.3 **weekly `great_succes_*`** | Datanya cukup (12 baris, 4 rasa: `cook`/`craft`/`farm`/`process`, sasaran 1/10/15 terbaca dari deskripsi), tetapi mengaktifkannya menuntut **tiga hal baru** yang belum ada: (a) **kunci reset mingguan** (`ResetDailyQuests` hanya melayani kategori `daily`; `quest_type = Weekly` butuh garis dasar sendiri), (b) kategori `weekly` diizinkan di tab klien, (c) dimensi peristiwa baru "great success" — `QuestCatalog.Matches` mencocokkan **satu** string filter, sedangkan quest ini butuh "kategori resep **dan** berhasil-yakni-great-success" sekaligus. Belum dikerjakan; sudah dipetakan di sini supaya gelombang berikutnya tidak mengulang analisisnya. |

### 7.5 Sisa yang belum disentuh

`03-T4`·`03-T5`·`03-T28` (§3.8), `01-T-21` (§3.7), dan seluruh §4.1/§4.2/§4.3-sisa. Catatan data yang
sudah didapat untuk §3.8: `constants.json → estate.max_size = {"3": 6}` (kunci = `Shared.Estate.OwnerType`,
3 = `ClanWarphole`) dan `estate.urban_level_limit = 30` — keduanya **ada**, sedangkan
`PersonalEstateMaxSize = 36` di `Core/Player.PersonalRegion.cs:334` **tidak punya sumber data** (nilai kami).
`EstateLicenses.LargestClanEstateSize` masih 0 dan memang tidak bisa diisi sebelum ada sistem klan (§4.1).

