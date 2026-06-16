# Modul 12 - ICMP dan Traceroute

## Identitas Praktikan

- Nama : Hendra
- NIM : [Isi NIM]
- Kelas : [Isi Kelas]
- Mata Kuliah : Jaringan Komputer
- Modul : Modul 12 - ICMP dan Asistensi Tugas Besar

---

# Tujuan Praktikum

1. Memahami cara kerja protokol ICMP menggunakan Wireshark.
2. Menganalisis paket ICMP Echo Request dan Echo Reply.
3. Memahami mekanisme kerja Traceroute menggunakan pesan ICMP.
4. Mengidentifikasi paket ICMP Time Exceeded pada Wireshark.

---

# 12.2 ICMP dan Ping

## Langkah Praktikum

### 1. Menjalankan Wireshark

Wireshark dijalankan dan proses packet capture dimulai pada interface Wi-Fi yang sedang digunakan.

### 2. Menjalankan Perintah Ping

Perintah yang digunakan:

```cmd
ping -n 10 google.com
```

Hasil menunjukkan bahwa seluruh paket berhasil diterima tanpa kehilangan paket.

### Screenshot Hasil Ping

![Ping](img/ping-cmd.png)

### Hasil Pengamatan

| Parameter | Nilai |
|------------|---------|
| Destination IP | 142.250.4.113 |
| Packet Sent | 10 |
| Packet Received | 10 |
| Packet Lost | 0 |
| Minimum RTT | 30 ms |
| Maximum RTT | 32 ms |
| Average RTT | 30 ms |

---

## Capture Paket ICMP pada Wireshark

Filter yang digunakan:

```text
icmp
```

Wireshark menampilkan 10 paket Echo Request dan 10 paket Echo Reply.

### Screenshot Wireshark ICMP

![Wireshark ICMP](img/icmp-filter.png)

---

## Analisis Paket ICMP Echo Request

Dari hasil capture Wireshark diperoleh informasi berikut:

| Field | Nilai |
|---------|---------|
| Type | 8 |
| Code | 0 |
| Identifier | 0x0001 |
| Sequence Number | 512 |
| Protocol | ICMP |

### Screenshot Detail Paket

![Echo Request](img/echo-request.png)

---

## Analisis

### Apa fungsi ICMP?

ICMP (Internet Control Message Protocol) digunakan untuk mengirim pesan kontrol dan informasi kesalahan pada jaringan IP. ICMP juga digunakan oleh utilitas jaringan seperti Ping dan Traceroute.

### Berapa nilai Type dan Code pada Echo Request?

| Field | Nilai |
|---------|---------|
| Type | 8 |
| Code | 0 |

Type 8 menunjukkan paket Echo Request yang dikirim oleh host sumber.

### Berapa nilai Type dan Code pada Echo Reply?

| Field | Nilai |
|---------|---------|
| Type | 0 |
| Code | 0 |

Type 0 menunjukkan paket Echo Reply yang dikirim oleh host tujuan sebagai balasan terhadap Echo Request.

### Fungsi Identifier dan Sequence Number

- Identifier digunakan untuk mengidentifikasi sesi ping.
- Sequence Number digunakan untuk membedakan urutan paket yang dikirim sehingga balasan dapat dicocokkan dengan paket asalnya.

---

# 12.3 ICMP dan Traceroute

## Langkah Praktikum

Perintah yang digunakan:

```cmd
tracert google.com
```

Traceroute digunakan untuk mengetahui jalur router yang dilewati paket menuju tujuan.

### Screenshot Hasil Traceroute

![Traceroute](img/tracert-cmd.png)

---

## Hasil Pengamatan Traceroute

Beberapa hop yang berhasil diamati:

| Hop | IP Address |
|------|------------|
| 1 | 192.168.0.1 |
| 2 | 192.168.18.1 |
| 3 | 10.106.0.1 |
| 4 | 116.199.196.250 |
| 5 | 116.199.198.26 |
| ... | ... |
| 24 | 172.253.118.102 |

Traceroute berhasil mencapai server Google dengan RTT rata-rata sekitar 30 ms.

---

## Capture Paket ICMP Time Exceeded

Pada Wireshark ditemukan paket:

```text
Time-to-live exceeded
```

Pesan ini dikirim oleh router ketika nilai TTL pada paket mencapai nol.

### Screenshot Wireshark Time Exceeded

![Time Exceeded](img/time-exceeded.png)

---

## Analisis Paket Time Exceeded

| Field | Nilai |
|---------|---------|
| Type | 11 |
| Code | 0 |

### Penjelasan

Type 11 menunjukkan pesan ICMP Time Exceeded.

Code 0 menunjukkan bahwa TTL habis selama proses pengiriman paket (TTL exceeded in transit).

---

## Mengapa Traceroute Dapat Mengetahui Jalur Router?

Traceroute bekerja dengan mengirim paket menggunakan nilai TTL yang terus meningkat.

- Paket pertama dikirim dengan TTL = 1.
- Router pertama mengurangi TTL menjadi 0 dan mengirim pesan ICMP Time Exceeded.
- Paket berikutnya dikirim dengan TTL = 2.
- Router kedua mengirim pesan ICMP Time Exceeded.
- Proses berlanjut hingga mencapai host tujuan.

Dengan cara tersebut alamat setiap router pada jalur dapat diketahui.

---

## Fungsi TTL

TTL (Time To Live) digunakan untuk membatasi jumlah hop yang dapat dilalui sebuah paket pada jaringan.

Tujuan penggunaan TTL adalah mencegah paket beredar tanpa batas apabila terjadi loop routing.

---

# Kesimpulan

1. ICMP digunakan untuk komunikasi kontrol dan pelaporan kesalahan pada jaringan IP.
2. Program Ping memanfaatkan ICMP Echo Request (Type 8) dan Echo Reply (Type 0).
3. Hasil pengujian menunjukkan seluruh 10 paket ping berhasil diterima tanpa packet loss.
4. Traceroute memanfaatkan mekanisme TTL untuk mengetahui jalur router yang dilewati paket.
5. Paket ICMP Time Exceeded memiliki Type 11 dan Code 0.
6. Wireshark dapat digunakan untuk menganalisis struktur paket ICMP secara detail.

---

# Dokumentasi

| No | Dokumentasi |
|-----|------------|
| 1 | Hasil Ping |
| 2 | Capture ICMP pada Wireshark |
| 3 | Detail Paket Echo Request |
| 4 | Hasil Traceroute |
| 5 | Paket ICMP Time Exceeded |
