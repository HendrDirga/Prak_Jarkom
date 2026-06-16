# Modul 10 - Internet Protocol (IP)


|       |  |
| --------- | ---------- |
| Nama      | Hendra Dirga Dwi Saputra   |
| Nim     | 103072430018          |
| Kelas | IF-04-01        |
---

## Tujuan Praktikum

Memahami cara kerja protokol Internet Protocol (IP) menggunakan Wireshark, meliputi:

- Analisis IPv4 menggunakan traceroute.
- Analisis pesan ICMP pada traceroute.
- Analisis fragmentasi paket IP.
- Analisis paket IPv6.

---

# Alat dan Bahan

- Windows 11
- Wireshark
- Command Prompt (CMD)
- Koneksi Internet

---

# Langkah Praktikum

## 1. Menjalankan Traceroute

Membuka Command Prompt dan menjalankan perintah:

```cmd
tracert gaia.cs.umass.edu
```

Perintah ini digunakan untuk mengetahui jalur (hop) yang dilewati paket menuju server tujuan.

### Hasil Traceroute

![Traceroute](assets/traceroute.png)

---

## 2. Capture Paket Menggunakan Wireshark

1. Membuka Wireshark.
2. Memilih interface jaringan yang aktif.
3. Menjalankan proses capture.
4. Menjalankan perintah traceroute.
5. Menghentikan proses capture setelah traceroute selesai.

---

# Bagian 1 - Analisis IPv4 dan ICMP

Filter yang digunakan:

```text
icmp
```

### Hasil Filter ICMP

![ICMP](assets/icmp-filter.png)

Dari hasil capture terlihat paket:

- Echo Request
- Echo Reply
- Time-To-Live Exceeded
- Destination Unreachable

Paket-paket tersebut digunakan oleh proses traceroute untuk mengetahui jalur menuju host tujuan.

---

## Analisis Paket Time-To-Live Exceeded

Paket ICMP dipilih untuk melihat detail header IPv4.

### Detail Paket IPv4

![TTL Exceeded](assets/ttl-exceeded.png)

Informasi yang diperoleh:

| Parameter | Nilai |
|------------|---------|
| Source Address | 192.168.18.1 |
| Destination Address | 192.168.0.149 |
| Protocol | ICMP |
| TTL | 63 |
| Type | Time-To-Live Exceeded |

### Analisis

Saat traceroute dijalankan, paket dikirim dengan nilai TTL yang terus meningkat.

Router akan mengurangi nilai TTL sebesar 1 setiap kali paket melewati router.

Ketika nilai TTL mencapai 0, router mengirimkan pesan:

```text
ICMP Time-To-Live Exceeded
```

kepada pengirim.

Dengan mekanisme ini traceroute dapat mengetahui seluruh jalur yang dilalui paket menuju tujuan.

---

# Bagian 2 - Fragmentasi IP

Untuk menghasilkan paket besar digunakan perintah:

```cmd
ping gaia.cs.umass.edu -l 3000
```

### Hasil Ping 3000 Byte

![Ping 3000](assets/ping3000.png)

---

## Filter Fragmentasi

Filter yang digunakan:

```text
ip.frag_offset > 0
```

### Hasil Fragmentasi

![Fragmentasi](assets/fragmentasi.png)

Terlihat beberapa paket dengan keterangan:

```text
Fragmented IP protocol
```

yang menunjukkan paket telah dipecah menjadi beberapa fragmen.

---

## Analisis Header Fragmentasi

Informasi yang diperoleh:

| Parameter | Nilai |
|------------|---------|
| Total Length | 1500 |
| Identification | 26106 |
| More Fragments | 1 |
| Fragment Offset | 1480 |
| Protocol | ICMP |

### Analisis

Fragmentasi terjadi ketika ukuran paket melebihi MTU (Maximum Transmission Unit) jaringan.

Karena ukuran data mencapai 3000 byte, paket tidak dapat dikirim dalam satu frame sehingga dipecah menjadi beberapa fragmen.

Ciri paket fragmentasi:

- Identification sama.
- Fragment Offset berbeda.
- More Fragments bernilai 1 pada fragmen yang belum terakhir.

Tujuannya agar paket dapat melewati media jaringan yang memiliki batas ukuran frame tertentu.

---

# Bagian 3 - Analisis IPv6

Filter yang digunakan:

```text
ipv6
```

### Hasil Capture IPv6

![IPv6](assets/ipv6.png)

---

## Analisis Header IPv6

Informasi yang diperoleh:

| Parameter | Nilai |
|------------|---------|
| Version | 6 |
| Payload Length | 177 |
| Next Header | UDP (17) |
| Hop Limit | 255 |
| Source Address | fe80::786f:1aff:febd:3cbf |
| Destination Address | ff02::fb |


# Hasil Pengamatan

| Pengujian | Hasil |
|------------|--------|
| Traceroute | Berhasil |
| Capture ICMP | Berhasil |
| Paket TTL Exceeded | Berhasil ditemukan |
| Fragmentasi IP | Berhasil ditemukan |
| Capture IPv6 | Berhasil ditemukan |

---

# Kesimpulan

1. Traceroute memanfaatkan pesan ICMP Time-To-Live Exceeded untuk mengetahui jalur paket menuju host tujuan.

2. Paket IPv4 dapat mengalami fragmentasi ketika ukuran paket melebihi MTU jaringan.

3. Fragmentasi dapat diamati melalui nilai Fragment Offset dan More Fragments pada header IPv4.

4. IPv6 menggunakan alamat 128 bit yang mampu menyediakan ruang alamat jauh lebih besar dibandingkan IPv4.

5. Wireshark dapat digunakan untuk menganalisis paket IPv4, ICMP, fragmentasi IP, dan IPv6 secara detail.