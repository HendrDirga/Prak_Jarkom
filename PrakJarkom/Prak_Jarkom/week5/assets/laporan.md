# Modul 5 - UDP

### Identitas Praktikum

|       |  |
| --------- | ---------- |
| Nama      | Hendra Dirga Dwi Saputra   |
| Modul     | 4          |
| Praktikum | UDP        |

---

# Tujuan Praktikum

Menginvestigasi cara kerja protokol UDP menggunakan Wireshark.

---

# Langkah Praktikum

1. Menjalankan Wireshark.
2. Melakukan capture paket pada interface jaringan yang aktif.
3. Membuat lalu lintas jaringan hingga muncul paket UDP.
4. Menghentikan proses capture.
5. Memfilter paket menggunakan filter:

```text
udp
```

6. Memilih salah satu paket UDP untuk dianalisis.
7. Mengamati informasi pada header UDP dan IPv4.

---

# Bukti Praktikum

## Capture Paket UDP

![Capture UDP](images/udp-capture.png)

Gambar di atas menunjukkan hasil filtering paket UDP pada Wireshark.

---

## Detail Header UDP

![Detail UDP](images/udp-detail.png)

Dari hasil pengamatan diperoleh informasi:

| Parameter | Nilai |
|------------|--------|
| Source IP | 192.168.0.149 |
| Destination IP | 104.18.32.47 |
| Source Port | 60320 |
| Destination Port | 443 |
| Length | 1035 byte |
| Payload | 1027 byte |

---

## Detail Header IPv4

![Header IPv4](images/ipv4-detail.png)

Pada header IPv4 diperoleh informasi:

```text
Protocol: UDP (17)
```

---

# Analisis dan Jawaban

## 1. Berapa banyak field yang terdapat pada header UDP?

Header UDP terdiri dari 4 field:

1. Source Port
2. Destination Port
3. Length
4. Checksum

**Jawaban:** Header UDP memiliki **4 field**.

---

## 2. Berapa panjang masing-masing field pada header UDP?

| Field | Panjang |
|---------|---------|
| Source Port | 16 bit (2 byte) |
| Destination Port | 16 bit (2 byte) |
| Length | 16 bit (2 byte) |
| Checksum | 16 bit (2 byte) |

Total panjang header UDP:

```text
8 byte
```

**Jawaban:** Setiap field memiliki panjang 16 bit dan total header UDP adalah 8 byte.

---

## 3. Apa arti nilai pada field Length?

Nilai Length pada paket yang diamati:

```text
Length = 1035 byte
```

Field Length menunjukkan ukuran total datagram UDP yang terdiri dari header dan payload.

Verifikasi:

```text
Header UDP = 8 byte
Payload UDP = 1027 byte

Total = 8 + 1027
      = 1035 byte
```

Hasil perhitungan sesuai dengan nilai Length yang ditampilkan Wireshark.

**Jawaban:** Field Length menyatakan total ukuran datagram UDP (header + payload).

---

## 4. Berapa jumlah maksimum byte yang dapat disertakan dalam payload UDP?

Field Length UDP berukuran 16 bit sehingga nilai maksimum yang dapat direpresentasikan adalah:

```text
65535 byte
```

Karena header UDP berukuran 8 byte:

```text
65535 - 8 = 65527 byte
```

**Jawaban:** Maksimum payload UDP adalah **65.527 byte**.

---

## 5. Berapa nomor port sumber UDP?

Dari hasil pengamatan:

```text
Source Port = 60320
Destination Port = 443
```

**Jawaban:** Nomor port sumber adalah **60320**.

---

## 6. Berapa nomor protokol untuk UDP?

Pada header IPv4 diperoleh:

```text
Protocol: UDP (17)
```

Representasi nilainya:

| Format | Nilai |
|----------|--------|
| Desimal | 17 |
| Heksadesimal | 0x11 |

**Jawaban:** Nomor protokol UDP adalah **17 (0x11)**.

---

## 7. Jelaskan hubungan nomor port pada paket request dan reply

### Paket Request

| Parameter | Nilai |
|------------|--------|
| Source IP | 192.168.0.149 |
| Destination IP | 104.18.32.47 |
| Source Port | 60320 |
| Destination Port | 443 |

### Paket Reply

| Parameter | Nilai |
|------------|--------|
| Source IP | 104.18.32.47 |
| Destination IP | 192.168.0.149 |
| Source Port | 443 |
| Destination Port | 60320 |

Analisis:

- Source Port pada request menjadi Destination Port pada reply.
- Destination Port pada request menjadi Source Port pada reply.
- Alamat IP sumber dan tujuan juga bertukar posisi.

**Jawaban:** Nomor port sumber dan tujuan saling bertukar pada paket balasan sehingga paket reply dapat diidentifikasi sebagai respons terhadap paket request.

---

# Kesimpulan

Berdasarkan hasil praktikum, protokol UDP memiliki header sederhana dengan panjang 8 byte yang terdiri dari empat field yaitu Source Port, Destination Port, Length, dan Checksum. Nilai Length menunjukkan ukuran total datagram UDP yang dikirimkan. Pada header IPv4, UDP memiliki nomor protokol 17 (0x11). Hubungan antara paket request dan reply dapat diamati melalui pertukaran alamat IP serta nomor port sumber dan tujuan.
