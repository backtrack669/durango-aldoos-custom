﻿# Durango LastHuman

Server privat untuk game **Durango: Wild Lands**, dibuat dari kode server yang disematkan NEXON di dalam game.
Sudah diport ke .NET 9 dan namanya diubah dari `Durango.Offline` menjadi **`Durango.Online`** karena proyek ini hanya menyediakan versi online.

## Struktur

```
server/          Server .NET 9
  Core/          Server utama (Host, GameServer, Gateway, World, Player, ...)
  Support/       Shim untuk pengganti yang ada di Unity (Yaml/prototype/warna/lokalisasi)
  GameCode/      Lapisan protocol + data game (852 Messages dengan TypeCode sama seperti sumber 100%)
  Shims/         UnityEngine shim (Mathf/Vector/Random/Debug)
  data/          14 peta terrain · assets (prototype/resep/artifact/pet) · config.json
game/            Game yang dapat dimainkan (tidak ada di git — salin dari paket distribusi)
```

## Memulai

Bangun server dari baris perintah:

```bash
dotnet build server -c Release
```

## Port

| Port | Kegunaan |
|---|---|
| 8190 | HTTP gateway — `/knock` `/sessions` `/entry` `/players` `/terrains` |
| 8191 | TCP game — handshake `GetClock` → `Auth` → `Ready`, lalu masuk ke dunia |

`game/server.txt` harus menunjuk ke `127.0.0.1:8190` (nilai default sudah sesuai).

Jika komputer lain (ponsel/teman di LAN) perlu terhubung, jalankan sekali sebagai **Run as administrator**:

```bash
netsh http add urlacl url=http://*:8190/ user=Everyone
```

Jika tidak, server hanya akan mendengarkan loopback (log akan memberi tahu: `wildcard bind denied, falling back to loopback`).

## Status

- Server berhasil dibangun · selftest berhasil (handshake + entity + chunk streaming)
- Server menangani **384** dari **396** pesan klien
