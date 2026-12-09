---
published: true
title: "Dari Qwen 9B ke 35B Bermodal Hardware Pas-pasan"
updated: "2026-12-09 17:05"
---

Sebenarnya, awal dari eksperimen ini karena saya melihat banyak yang share pakai lokal LLM di device dengan spek rendah di Twitter. Karena rasa keingintahuan saya yang tinggi (BIJI-Egg of Knowledge), saya pun mencoba model dengan parameter yang cukup kecil. Waktu itu saya sudah cukup puas menjalankan Qwen3.5 9B di laptop. Modelnya muat di VRAM 8 GB, Ollama tinggal jalan, dan jawabannya keluar sekitar 56 token per detik. Lalu saya coba pakai model yang sama buat kerja di OpenCode. Disuruh jawab satu kata, beres. Begitu harus mengikuti instruksi panjang dan manggil tool, mulai kelihatan bedanya antara model yang cepat ngetik dan model yang bisa menyelesaikan tugas. Saya melihat diri saya sendiri dalam model itu, lemot e ra karuan dan ra ngerti-ngerti. Asuog.

Pas saya revisit Twitter lagi, ternyata saya salah model. Yang saya install itu model lama, beneran lama, bukan yang sedang viral di Timeline. Usut punya usut, itu hasil sok tau saya dan AI, brainstorming sendiri, cari sendiri, kecewa sendiri. Dari situ saya sadar, mending saya ikutin model-model yang dibahas di timeline. Saya jadi penasaran sama Qwen4 35B, yang banyak disarankan di sana dengan berbagai macam publisher. Masalahnya, laptop saya ThinkPad T15g Gen 2 dengan RTX 3070 Laptop 8 GB dan RAM 16 GB satu keping. File model yang mau saya coba ukurannya 31 GB. Jelas ra mashok, harus upgrade hardware. Tapi ya, secara hitung-hitungan matematis dompet saya, ini saat yang bagus untuk menutup tab Tokopedia dan lanjut dengan apa yang dipunya.

### 35B di RAM 16 GB

Saya pakai Qwen4-35B-A3B-Uncensored kuantisasi AD-IQ3_S lewat [Atomic Engine](https://github.com/AtomicBot-ai/atomic-engine). Model ini banyak disarankan untuk laptop dengan spek lemah. Arsitekturnya Mixture of Experts. Untuk tiap token, yang aktif sekitar 3 miliar dari 35 miliar parameter. Engine menyimpan sebagian bobot expert di VRAM, sementara bobot lain bisa diakses dari RAM dan file di SSD. Dengan pembagian itu, seharusnya modelnya bisa jalan di laptop saya.

Akhirnya, dengan bantuan mocin DeepSeek dan OpenCode, saya berhasil menginstall model ini. Untuk prompt pendek setelah warm-up, saya sempat lihat 36–39 token/detik. Cukup kencang sampai saya merasa eksperimennya selesai. Lalu saya kirim prompt sekitar 32K token. Token pertama baru keluar setelah 38,7 detik, dan setelah itu model cuma menghasilkan 15,3 token/detik. Di tes mendekati 64K, saya menunggu 84,5 detik untuk token pertama, lalu dapat 5,2 token/detik. Anjay, kayak nungguin antrean beli jajanan viral.

Saya sempat mencoba mengunci sebagian expert di RAM lewat `--ram-experts-mib`. Di RAM 16 GB, percobaan itu malah memicu paging dan salah satu request jatuh ke sekitar 1,5 token/detik. Upaya menghemat VRAM dengan `--kv q8_0` juga ditolak oleh build yang saya pakai. Saat itu sudah jelas laptopnya bisa menjalankan model 35B. Pertanyaannya tinggal apakah saya betah menunggunya, dan tentu jawabannya tidak.

## Tambah satu keping, tes lagi

Kata orang, manusia tidak pernah puas, dan itu memang benar adanya. Dalam hal ini, yang tidak puas adalah rasa penasaran saya. Saya akhirnya merogoh saku lebih dalam sampai menyenggol alat kelamin, demi beli RAM 16 GB yang harganya sudah di luar batas kewajaran. Saya pasang satu keping DDR4-3200 16 GB bekas. Totalnya jadi 32 GB dual-channel. GPU dan file modelnya sama. Tambahan kapasitas memberi Windows lebih banyak ruang untuk menyimpan bagian file model yang sering dibaca. Dual-channel juga menaikkan bandwidth RAM. Karena keduanya berubah sekaligus, hasil ini belum bisa menunjukkan berapa besar kontribusi masing-masing.

Saya ulang tes dengan melihat dua angka. Time to first token (TTFT) adalah waktu tunggu sampai teks pertama muncul. Decode adalah kecepatan setelah teks mulai keluar. Dua angka ini terasa beda saat dipakai. Jawaban bisa mengalir kencang setelah saya telanjur menunggu hampir semenit.

| Prompt | TTFT, 16 → 32 GB | Decode streaming, 16 → 32 GB |
|---|---:|---:|
| Sekitar 32K | 38,7 → 24,4 detik | 15,3 → 55,2 token/detik |
| Mendekati 64K | 84,5 → 45,2 detik | 5,2 → 49,1 token/detik |

Baris kedua memakai sekitar 59K token sebelum upgrade dan 65K sesudahnya. Angka di tabel berasal dari tes di laptop saya, dengan prompt sintetis. Untuk TTFT, saya pakai waktu saat potongan pertama yang berisi teks tiba. Pengukuran awal saya pakai `time_starttransfer` dari curl, tapi angka itu sudah tercatat begitu server mengirim header HTTP, sebelum teks pertama benar-benar keluar. Detailnya ada di [metode dan hasil benchmark](https://github.com/harjunacandra/local-llm/blob/main/docs/04-benchmarks.md).

Setelah upgrade, saya sempat mengulang eksperimen pinning expert. Di sekitar 32K, pinning 4–8 GiB menghasilkan 32–37 token/detik, sementara pengaturan Auto dapat 52–55. Saya akhirnya pakai Auto dan bertahan di delapan thread. Dua belas thread juga lebih lambat di tes saya.

## Balik lagi ke OpenCode

Tes yang paling saya tunggu justru sederhana. Saya minta OpenCode bikin file `hello.txt`, baca lagi isinya, lalu balas satu kalimat. Qwen4 35B menyelesaikannya dalam 33,7 detik. Satu tugas kecil ini cukup untuk menunjukkan bahwa alur tool call-nya jalan. Saya belum tahu seberapa konsisten hasilnya kalau disuruh menangani perubahan yang lebih besar di repo.

Buat chat singkat, 9B masih enak. Di 8K, token pertama keluar sekitar 2,5 detik. Di 35B dengan RAM 32 GB, tes prompt 8K perlu 8,1 detik untuk mulai menjawab. Giliran lanjutan di tes percakapan jauh lebih cepat, sekitar 0,8–1,5 detik sampai token pertama, karena riwayatnya bisa dipakai ulang.

Saya mulai eksperimen ini karena penasaran apa yang masih bisa dikerjakan GPU 8 GB. Yang akhirnya saya beli justru satu keping RAM bekas. Sekarang kalau saya menunggu 45 detik di prompt 64K, setidaknya begitu jawabannya mulai keluar, saya bisa langsung baca tanpa nunggu kata berikutnya.

Tapi to be honest, ini masih belum bisa dipakai buat kerjaan yang sebenarnya saya incar, yaitu generate cerita. Buat saya hasilnya belum hidup, masih kering, nggak ada jiwanya. Bahkan bisa dibilang terlalu tandus. Tapi buat memuaskan rasa penasaran, kayaknya nggak ada salahnya, ya?
