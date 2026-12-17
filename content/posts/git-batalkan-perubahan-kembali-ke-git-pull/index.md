+++
date = '2026-12-17T13:19:56+07:00'
draft = false
title = 'Cara "Undo" Total di Git: Kembali ke Kode Awal Saat Error Buntu'
categories = ["Programming"]
+++
![github](github_image.jpg)


Sebagai seorang programmer pemula, aku sering mengedit satu proyek yang sama dari berbagai perangkat—kadang di PC, kadang di laptop, bahkan dari HP. Solusi paling praktis agar semua file tetap sinkron tanpa harus bolak-balik memindahkan flashdisk adalah dengan menggunakan Git dan GitHub.

Alur kerjanya sederhana:

1.    Buat _repository_ (folder proyek) awal di satu perangkat (misalnya PC), lalu hubungkan dan unggah ke GitHub.

2.    Di perangkat lain (laptop atau HP), cukup jalankan perintah _git clone_ untuk mengunduh proyek tersebut. (Detail langkah setup ini akan aku bahas di artikel terpisah, ya).

Nah, kali ini aku mau berbagi solusi untuk satu skenario "panik" yang cukup sering terjadi saat ngoding.

Skenario Masalah

Bayangkan situasi ini:
Kamu baru saja mengambil versi terbaru kode dari GitHub menggunakan perintah _git pull origin main_. Setelah itu, kamu mulai mengedit banyak file dan menyimpannya (save).

Namun, saat aplikasi dijalankan, tiba-tiba muncul banyak error yang tidak ketemu solusinya. Karena sudah buntu, kamu memutuskan untuk menyerah pada perubahan tersebut dan ingin membatalkan semuanya—kembali persis ke kondisi awal sesaat setelah _git pull_ tadi.

Solusinya

Kamu tidak perlu menghapus folder proyek dan melakukan clone ulang. Cukup buka terminal di dalam folder proyekmu, lalu jalankan salah satu dari dua perintah berikut sesuai kondisi terakhirmu:

1. Jika kamu **BELUM** melakukan _git commit_ sama sekali, gunakan perintah ini untuk menghapus semua perubahan yang baru saja kamu simpan:

```
git reset --hard HEAD
```

2. Jika kamu **SUDAH** melakukan _git commit_, tetapi **BELUM** _git push_, gunakan perintah ini untuk menyamakan kembali kodemu dengan versi yang masih bersih di GitHub:

```
git reset --hard origin/main
```

(Catatan: Ganti kata main dengan nama branch yang sedang kamu kerjakan, jika berbeda).

_Perhatian: Perintah git reset --hard bersifat permanen. Semua perubahan kode yang belum di-push akan langsung dihapus dan tidak bisa dikembalikan lagi. Pastikan kamu memang benar-benar ingin membuang perubahan tersebut sebelum menekan Enter._

Bonus: Bagaimana Jika Ada File Baru yang Ikut Tertinggal?

Perintah ```git reset --hard``` hanya akan mengembalikan file lama yang sudah terdaftar di Git. Jika selama mengedit tadi kamu sempat membuat file baru (misalnya file tes atau gambar baru yang belum pernah di-commit / untracked files), file tersebut tidak akan ikut terhapus.

Untuk membersihkan sisa-sisa file baru tersebut agar proyek benar-benar bersih seperti semula, kamu bisa menggunakan perintah git clean.

Langkah aman (Cek dulu sebelum hapus):

```
git clean -nd
```

Perintah ini belum menghapus apa pun, hanya menampilkan daftar file dan folder baru yang akan dihapus.

Langkah eksekusi (Hapus permanen):

Jika daftar yang muncul sudah yakin ingin dibuang semua, jalankan:

```
git clean -fd
```

(Keterangan singkat: -f artinya paksa hapus file, dan -d artinya ikut hapus folder kosong/baru).

_Catatan: Sama seperti **git reset --hard**, file yang sudah dihapus dengan **git clean -fd** akan hilang permanen (tidak masuk ke Recycle Bin). Jadi, selalu biasakan cek dengan -nd terlebih dahulu!_

Semoga tips singkat ini bisa menyelamatkan proyekmu saat sedang buntu menghadapi error.

Selamat ngoding!
