# Laporan Praktikum Jaringan Komputer
## Modul 13 - Ethernet dan ARP

### Identitas

- Nama : [Nama Mahasiswa]
- NIM : [NIM]
- Kelas : [Kelas]
- Modul : Ethernet dan ARP

---

# Tujuan Praktikum

Memahami cara kerja protokol Ethernet dan Address Resolution Protocol (ARP) menggunakan Wireshark serta menganalisis frame Ethernet dan paket ARP yang ditangkap selama proses komunikasi jaringan.

---

# Langkah Praktikum

## 1. Menangkap dan Menganalisis Frame Ethernet

1. Membuka aplikasi Wireshark.
2. Memilih interface Wi-Fi yang sedang aktif.
3. Memulai proses capture paket.
4. Membuka URL:

```
http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file3.html
```

5. Menghentikan proses capture setelah halaman berhasil dimuat.
6. Mencari paket HTTP GET yang dikirim ke server.
7. Menganalisis informasi Ethernet Frame yang terdapat pada paket tersebut.

### Screenshot Halaman Web

![Halaman Web](./screenshot-web.png)

---

### Screenshot HTTP GET

![HTTP GET](./http-get.png)

---

## Hasil Pengamatan Ethernet

Berdasarkan paket HTTP GET yang ditangkap diperoleh informasi:

| Parameter | Nilai |
|------------|--------|
| Source IP | 192.168.0.149 |
| Destination IP | 128.119.245.12 |
| Source MAC Address | Intel_d7:2c:0b (f4:26:79:d7:2c:0b) |
| Destination MAC Address | TPLink_87:db:60 (1c:61:b4:87:db:60) |
| EtherType | IPv4 (0x0800) |
| Protocol | HTTP |

Pada paket tersebut terlihat browser mengirimkan permintaan:

```http
GET /wireshark-labs/HTTP-wireshark-file3.html HTTP/1.1
```

ke server:

```http
Host: gaia.cs.umass.edu
```

yang menunjukkan bahwa client meminta file HTML dari server UMass.

---

# 2. Analisis ARP

## Menghapus ARP Cache

Sebelum melakukan pengamatan ARP, cache ARP dihapus menggunakan Command Prompt Administrator.

Perintah yang digunakan:

```cmd
arp -d *
netsh interface ip delete arpcache
```

### Screenshot Penghapusan ARP Cache

![ARP Cache](./arp-cache-delete.png)

---

## Capture Paket ARP

Setelah cache ARP dihapus:

1. Menjalankan kembali Wireshark.
2. Memulai capture paket.
3. Membuka kembali halaman web.
4. Menggunakan filter:

```text
arp
```

untuk menampilkan paket ARP saja.

### Screenshot Paket ARP

![ARP](./arp-packet.png)

---

## Hasil Pengamatan ARP

Ditemukan paket ARP Request dengan informasi:

| Parameter | Nilai |
|------------|--------|
| Sender IP Address | 192.168.0.1 |
| Target IP Address | 192.168.0.86 |
| Sender MAC Address | TPLink_87:db:60 (1c:61:b4:87:db:60) |
| Target MAC Address | 00:00:00:00:00:00 |
| Destination MAC | ff:ff:ff:ff:ff:ff (Broadcast) |

Pesan ARP yang dikirim adalah:

```text
Who has 192.168.0.86? Tell 192.168.0.1
```

Pesan tersebut berarti perangkat dengan IP 192.168.0.1 sedang mencari alamat MAC dari perangkat yang memiliki IP 192.168.0.86.

Karena alamat MAC tujuan belum diketahui, paket dikirim menggunakan alamat broadcast:

```text
ff:ff:ff:ff:ff:ff
```

agar diterima oleh seluruh perangkat pada jaringan lokal.

---

# Analisis

### Ethernet

Ethernet berfungsi sebagai protokol lapisan Data Link yang mengatur pengiriman frame antar perangkat dalam jaringan lokal menggunakan alamat MAC Address.

Pada hasil capture terlihat bahwa setiap frame Ethernet memiliki:

- Source MAC Address
- Destination MAC Address
- EtherType

EtherType 0x0800 menunjukkan bahwa payload frame membawa paket IPv4.

---

### ARP

ARP digunakan untuk menerjemahkan alamat IP menjadi alamat MAC Address.

Saat perangkat mengetahui IP tujuan tetapi belum mengetahui MAC Address tujuan, perangkat akan mengirim ARP Request berupa broadcast ke seluruh jaringan.

Perangkat yang memiliki IP yang dicari akan membalas menggunakan ARP Reply yang berisi MAC Address miliknya.

Dengan mekanisme ini komunikasi Ethernet dapat dilakukan menggunakan alamat MAC yang benar.

---

# Kesimpulan

1. Ethernet digunakan untuk komunikasi pada lapisan Data Link dengan memanfaatkan alamat MAC Address.
2. Setiap frame Ethernet memiliki Source Address, Destination Address, dan EtherType.
3. ARP digunakan untuk menerjemahkan alamat IP menjadi alamat MAC Address.
4. ARP Request dikirim menggunakan broadcast karena alamat MAC tujuan belum diketahui.
5. Wireshark dapat digunakan untuk menganalisis proses komunikasi Ethernet dan ARP secara detail.

---