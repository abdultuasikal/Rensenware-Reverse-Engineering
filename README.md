# Rensenware-Reverse-Engineering

Static binary analysis and PE32 triage documentation for Rensenware



## Deskripsi

Static binary analysis and PE32 triage documentation for `Rensenware`. Repositori ini mendokumentasikan *triage* awal dan analisis biner statis sampel `Rensenware.exe` berbasis PE32 serta .NET CLR secara langsung di PC pribadi, mencakup metadata biner/PDB, pemeriksaan *assembly* melalui `monodis`, pemetaan struktur dan *entry point* di Ghidra, serta analisis *Defined Strings*.

> **Catatan:** Seluruh langkah analisis dilakukan secara langsung di PC pribadi. Repositori ini memuat catatan teknis dan temuan analisis statis, bukan berkas biner aktif yang dapat dieksekusi.

## Metadata Sampel

- **Nama Berkas:** `Rensenware.exe`
- **Format & Arsitektur:** PE32 / .NET CLR, x86 32-bit
- **Compiler:** `cli`
- **Ukuran Berkas:** `115200` byte
- **MD5:** `60335edf459643a87168da8ed74c2b60`
- **SHA-256:** `7bf5623f0a10dfa148a35bebd899b7758612f1693d2a9910f716cf15a921a76a`
- **PDB & GUID:** `rensenWare.pdb` (`8824fbac-4559-4b11-80df-f355788dacd4`)

## Metadata Assembly (`monodis`)

- **Nama Assembly:** `rensenWare`
- **Versi:** `1.0.0.0`
- **Runtime:** `v4.0.30319`
- **PublicKey:** Kosong (*Zero sized public key*)

## Struktur PE, Disassembly & Defined Strings

- **Bagian PE:** `Headers`, `.text`, `.rsrc`, `.reloc`, dan `Debug Data`
- **Entry Point & CLR Bootstrap:** Titik masuk `entry` di `0x0041977a` meneruskan eksekusi ke `MSCOREE.DLL::_CorExeMain` untuk menjalankan kode .NET terkelola
- **Fungsi Terkelola Teramati:** Mencakup *event handler* seperti `StartDecrypt_Click` dan `ButtonIV_Click`
- **Defined Strings (461 entri):** Memuat daftar ekstensi target dokumen, media, dan arsip, ekstensi hasil enkripsi `.RENSENWARE`, nilai *hex* 64 karakter, serta nama berkas kunci dan IV (`randomkey.bin` dan `randomiv.bin`)

## Referensi

- MITRE ATT&CK – Data Encrypted for Impact (`https://attack.mitre.org/`)
- Microsoft .NET / CLR & PE Format Documentation (`https://learn.microsoft.com/en-us/dotnet/`)
- Dokumentasi Resmi Ghidra (`https://ghidra-sre.org/`)
