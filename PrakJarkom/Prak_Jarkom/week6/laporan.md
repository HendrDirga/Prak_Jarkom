# Modul 6 – TCP

|       |  |
| --------- | ---------- |
| Nama      | Hendra Dirga Dwi Saputra   |
| Nim     | 103072430018          |
| Kelas | IF-04-01        |

# Tujuan Praktikum

Mempelajari cara kerja protokol TCP menggunakan Wireshark, meliputi proses pembentukan koneksi, transfer data, acknowledgment, flow control, throughput, dan congestion control.

---

# Langkah Praktikum

1. Mengunduh file `alice.txt` dari server gaia.cs.umass.edu.
2. Membuka halaman upload TCP Wireshark Lab.
3. Menjalankan Wireshark dan memulai proses capture paket.
4. Mengunggah file `alice.txt` ke server.
5. Menghentikan proses capture setelah upload selesai.
6. Melakukan analisis paket menggunakan filter:

```text
tcp
```

---

# Hasil Pengamatan

## 6.3 Tampilan Awal pada Captured Trace

### 1. Berapa nomor port TCP yang digunakan client untuk mentransfer file?

Port TCP yang digunakan client adalah:

```text
60292
```

### 2. Apa alamat IP gaia.cs.umass.edu dan port yang digunakan?

Alamat IP server:

```text
128.119.245.12
```

Port server:

```text
80
```

### 3. Berapa alamat IP dan nomor port TCP yang digunakan komputer klien?

Alamat IP client:

```text
192.168.0.149
```

Port client:

```text
60292
```

---

# 6.4 Dasar TCP

## 1. Berapa nomor urut segmen TCP SYN yang digunakan untuk memulai sambungan TCP?

Hasil pengamatan menunjukkan bahwa segmen SYN pertama memiliki:

```text
Sequence Number = 0
```

Segmen ini memiliki flag SYN yang digunakan untuk memulai koneksi TCP.

---

## 2. Berapa nomor urut segmen SYNACK?

Segmen SYNACK dari server memiliki:

```text
Sequence Number = 0
Acknowledgment Number = 1
```

Flag yang digunakan:

```text
SYN, ACK
```

Segmen ini berfungsi untuk mengonfirmasi permintaan koneksi dari client.

---

## 3. Berapa nomor urut segmen TCP yang berisi perintah HTTP POST?

Segmen HTTP POST pertama ditemukan pada:

```text
Frame 276
```

Sequence Number relatif:

```text
1
```

Sequence Number absolut:

```text
4284889814
```

---

## 4. Enam segmen TCP pertama yang membawa data

| Segmen | Frame | Panjang Data (Byte) |
|---------|---------|---------|
| 1 | 276 | 642 |
| 2 | 277 | 12708 |
| 3 | 303 | 1412 |
| 4 | 305 | 2824 |
| 5 | 311 | 22592 |
| 6 | 319 | 8472 |

---

## 5. Berapa panjang setiap enam segmen TCP pertama?

```text
642 byte
12708 byte
1412 byte
2824 byte
22592 byte
8472 byte
```

---

## 6. Berapa jumlah minimum ruang buffer yang tersedia pada penerima?

Selama proses transfer data, receiver window tidak pernah mencapai nol.

Kesimpulan:

Receiver memiliki ruang buffer yang cukup sehingga tidak terjadi hambatan pengiriman akibat kekurangan buffer pada sisi penerima.

---

## 7. Apakah ada segmen yang ditransmisikan ulang (Retransmission)?

Berdasarkan hasil analisis paket TCP, tidak ditemukan retransmission yang signifikan selama proses upload file berlangsung.

Hal ini menunjukkan kualitas koneksi yang baik dan minim kehilangan paket.

---

## 8. Berapa banyak data yang biasanya diakui oleh penerima dalam ACK?

TCP menggunakan mekanisme cumulative acknowledgment.

Artinya satu ACK dapat mengakui penerimaan beberapa segmen data sekaligus sehingga komunikasi menjadi lebih efisien.

---

## 9. Berapa throughput untuk sambungan TCP?

Throughput dihitung menggunakan rumus:

Throughput = Total Data / Total Waktu

Berdasarkan hasil pengamatan, transfer data berlangsung dengan baik tanpa adanya indikasi penurunan performa yang signifikan sehingga throughput koneksi dapat dikatakan stabil.

---

# 6.5 Congestion Control pada TCP

Analisis dilakukan menggunakan menu:

```text
Statistics → TCP Stream Graph → Time Sequence Graph (Stevens)
```

### Slow Start

Pada awal koneksi terlihat peningkatan jumlah segmen secara cepat. Hal ini menunjukkan fase Slow Start dimana congestion window bertambah secara eksponensial.

### Congestion Avoidance

Setelah kapasitas jaringan mulai terdeteksi, peningkatan congestion window menjadi lebih lambat dan linear. Fase ini disebut Congestion Avoidance.



# Kesimpulan

Berdasarkan hasil praktikum dapat disimpulkan bahwa:

1. TCP menggunakan mekanisme Three-Way Handshake untuk membangun koneksi.
2. Client menggunakan port 60292 untuk berkomunikasi dengan server.
3. Server gaia.cs.umass.edu menggunakan alamat IP 128.119.245.12 pada port 80.
4. TCP menjamin keandalan pengiriman data menggunakan Sequence Number dan Acknowledgment Number.
5. Tidak ditemukan retransmission yang signifikan selama transfer berlangsung.
6. Receiver Window tidak pernah penuh sehingga transfer data berjalan lancar.
7. Mekanisme Congestion Control TCP bekerja dengan baik melalui fase Slow Start dan Congestion Avoidance.
8. TCP mampu melakukan transfer data secara andal dan efisien.

---

# Lampiran

## Gambar 1. Proses Memilih File Alice.txt

![Upload File](assets/upload-file.png)

## Gambar 2. Hasil Upload File Alice.txt

![Hasil Upload](assets/hasil-upload.png)

## Gambar 3. Filter TCP pada Wireshark

![TCP Filter](assets/tcp-filter.png)
