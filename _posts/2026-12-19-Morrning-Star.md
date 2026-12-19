---
published: true
title: "Morrning Star"
date: 2026-12-19 21:06:00 +0700
updated: "2026-12-19 21:06"
---

Sama seperti waktu [ngoprek LLM kemarin](/notes/Dari-Qwen-9B-ke-35B-Bermodal-Hardware-pas-pasan), alasannya cuma satu: penasaran. Laptop dengan spek seperti punya saya ini sebenarnya bisa dipakai buat apa saja? Setelah teks, giliran gambar.

Laptopnya masih sama, ThinkPad T15g dengan RTX 3070 Laptop 8 GB, sekarang dengan RAM 32 GB. Saya pasang ComfyUI versi portable di Windows. Masalahnya, GPU yang cuma satu itu sudah ada penghuninya, LLM yang kemarin. Jadi setiap kali mau menggambar, LLM-nya harus diusir dulu, lalu dipanggil lagi kalau sudah selesai. Satu kamar kos, dua penghuni, gantian tidur.

Saya ingin tahu model mana yang paling cocok untuk GPU 8 GB. Pesertanya lima: Qwen-Image 2.1 Turbo versi int8, Qwen-Image yang sama versi GGUF Q4, Z-Image Turbo, RealVisXL V5.0 (SDXL), dan FLUX.1-dev Q4. Semuanya diberi empat soal yang sama di 1024×1024, dengan seed yang sama:

1. Potret close-up nenek Tibet berusia 72 tahun, lengkap dengan pori-pori, bintik matahari, dan keriput.
2. Pemanjat tebing perempuan yang sedang bergelantungan, dengan sepuluh jari yang harus tetap sepuluh.
3. Kedai kopi saat senja dengan papan nama bertuliskan persis `MORNING STAR`, ditambah menu `ESPRESSO 3`, `FILTER 4`, `CROISSANT 3.5`.
4. Potret referensi karakter perempuan Indonesia 29 tahun, dengan bekas luka kecil di atas alis kiri.

Supaya adil, server ComfyUI di-restart setiap ganti model dan VRAM dipastikan kembali ke 0 MiB. Gambar pertama dihitung sebagai cold start (memuat model dari disk). Empat gambar berikutnya diambil median waktunya.

| Model | Waktu per gambar (warm) | Cold start | RAM puncak | Ukuran model |
|---|---:|---:|---:|---:|
| Qwen-Image 2.1 Turbo int8 | 20,1 detik | 31,1 detik | 18,6 GiB | 16,1 GiB |
| Qwen-Image 2.1 Turbo GGUF Q4 | 34,2 detik | 55,6 detik | 21,7 GiB | 13,2 GiB |
| Z-Image Turbo int8 | 18,4 detik | 28,8 detik | 16,7 GiB | 11,3 GiB |
| RealVisXL V5.0 | 21,4 detik | 39,0 detik | 16,7 GiB | 6,5 GiB |
| FLUX.1-dev Q4 | 84,4 detik | 112,8 detik | 23,3 GiB | 11,4 GiB |

VRAM puncak semuanya mentok di sekitar 7 GiB. Delapan giga memang segitu-gitunya.

Kenapa Qwen-Image ada dua versi? Karena awalnya saya yakin versi GGUF Q4 bakal jadi juara hemat. Filenya lebih kecil, jadi logikanya lebih ringan. Nyatanya, ComfyUI menyimpan bobot yang sudah di-dequantize di RAM. RAM malah naik sekitar 3 GiB dibanding versi int8, dan waktunya 70% lebih lambat. Sudah kecil, lambat, boros pula. Wakakaka.

Kalau yang kecil saja bisa boros, FLUX lebih parah lagi. Percobaan pertama hasilnya hitam pekat dengan semburat oranye, seperti gorengan yang ditinggal angkat jemuran. Ternyata FLUX.1-dev butuh pengaturan khusus: CFG 1 dengan FluxGuidance 3,5, sementara yang terpasang waktu itu CFG 3,5 langsung. Setelah dibetulkan, gambarnya keluar normal, tapi butuh 84 detik per gambar dan RAM sampai 23 GiB, padahal hasilnya belum sepadan. Nenek Tibet-nya jadi seperti ilustrasi, umur dan warna rambutnya salah, dan lengan kiri si pemanjat tebing bentuknya aneh.

FLUX kalah di waktu, RealVisXL kalah di ejaan. Dia cukup cepat, 21 detik per gambar, tapi papan namanya jadi `MORRNING STAR`, menunya `Espressoe`, dan sisanya huruf-huruf yang mungkin hanya bisa dibaca oleh leluhurnya. Kulit si nenek juga penuh lipatan dalam dan bercak merah, matanya seperti boneka.

![MORRNING STAR hasil RealVisXL V5.0](/assets/images/general/morrning-star.png)

Z-Image Turbo kebalikannya. Urusan teks dia paling bersih: papan nama dan ketiga baris menunya benar semua, dan dia juga yang paling cepat. Tapi giliran kulit, bintik matahari si nenek berubah jadi bercak gelap, sampai dia kelihatan lebih tua dari 72.

Yang paling seimbang justru Qwen-Image 2.1 Turbo int8, saudara tua si GGUF tadi. Kulitnya paling natural, pori-porinya ada, keriputnya halus, umurnya pas. Anatomi si pemanjat tebing benar, walaupun tangannya agak lembek. Papan `MORNING STAR`-nya tepat, menunya terbaca walaupun harganya kira-kira. Dua puluh detik per gambar.

Jadi, benchmark ini buat apa? Ya nggak buat apa-apa. Saya cuma penasaran, spek laptop saya ini sebenarnya bisa dipakai buat apa kalau dipentokin kanan. Ya lumayan, kan, bisa buat gambar. Tapi kayaknya saya nggak sampai hati kalau harus memakai laptop ini buat generate video pakai MiniMax H3. Kalau itu saya lakukan, mungkin di masa depan laptop ini bakal jadi terminator bersama AI, memburu saya sambil berteriak, "Kill mee, madafaka!!!"
