# Modul 14 - Wireshark 802.11 WiFi

|       |  |
| --------- | ---------- |
| Nama      | Hendra Dirga Dwi Saputra   |
| Nim     | 103072430018          |
| Kelas | IF-04-01        |
---

# Tujuan Praktikum

Mempelajari dan menginvestigasi cara kerja jaringan WiFi IEEE 802.11 menggunakan Wireshark.

---

# Hasil Pengamatan

## 14.3 Beacon Frames

Filter yang digunakan:

```
wlan.fc.type_subtype == 8
```

### Hasil Analisis

Berdasarkan hasil capture paket Beacon Frame diperoleh informasi sebagai berikut:

| Parameter | Nilai |
|------------|---------|
| SSID | 30 Munroe St |
| BSSID (MAC AP) | 00:16:b6:f7:1d:51 |
| Destination Address | Broadcast |
| Beacon Interval | 100 |
| Supported Rates | 1, 2, 5.5, 11, 6, 9, 12, 18 Mbps |
| Extended Supported Rates | 24, 36, 48, 54 Mbps |

### Penjelasan

Beacon Frame digunakan oleh Access Point untuk mengumumkan keberadaannya kepada perangkat lain. Pada hasil capture terlihat bahwa AP dengan SSID **30 Munroe St** secara berkala mengirimkan beacon frame ke alamat broadcast sehingga dapat ditemukan oleh client yang berada di sekitarnya.

---

## 14.4 Data Transfer

Filter yang digunakan:

```
tcp.port == 80
```

### Hasil Analisis

Ditemukan paket HTTP GET dengan informasi sebagai berikut:

| Parameter | Nilai |
|------------|---------|
| Source IP | 192.168.1.109 |
| Destination IP | 128.119.245.12 |
| Protocol | HTTP |
| Request | GET /wireshark-labs/alice.txt HTTP/1.1 |
| Host | gaia.cs.umass.edu |

### Informasi Frame 802.11

| Parameter | Nilai |
|------------|---------|
| Receiver Address | 00:16:b6:f7:1d:51 |
| Transmitter Address | 00:13:02:d1:b6:4f |
| Destination Address | 00:16:b6:f4:eb:a8 |
| Source Address | 00:13:02:d1:b6:4f |
| BSS ID | 00:16:b6:f7:1d:51 |

### Penjelasan

Host dengan alamat IP **192.168.1.109** mengirimkan permintaan HTTP ke server **128.119.245.12 (gaia.cs.umass.edu)** untuk mengambil file **alice.txt**. Paket HTTP tersebut dibawa oleh frame data IEEE 802.11.

---

## 14.5 Association / Disassociation

### Association Request

Filter yang digunakan:

```
wlan.fc.type_subtype == 0
```

### Hasil

Ditemukan frame Association Request dengan informasi:

| Parameter | Nilai |
|------------|---------|
| SSID | 30 Munroe St |
| Client MAC | 00:13:02:d1:b6:4f |
| AP MAC (BSSID) | 00:16:b6:f7:1d:51 |
| Capability Information | 0xce01 |
| Listen Interval | 0x000a |

### Supported Rates

- 1 Mbps
- 2 Mbps
- 5.5 Mbps
- 11 Mbps
- 6 Mbps
- 9 Mbps
- 12 Mbps
- 18 Mbps
- 24 Mbps
- 36 Mbps
- 48 Mbps
- 54 Mbps

### Penjelasan

Association Request merupakan proses ketika client meminta izin kepada Access Point untuk bergabung ke jaringan WiFi. Pada capture terlihat client mengirim permintaan asosiasi ke AP dengan SSID **30 Munroe St**.

---

### Deauthentication / Disassociation

Filter yang digunakan:

```
wlan.fc.type_subtype == 12
```

### Hasil

| Parameter | Nilai |
|------------|---------|
| Source | 00:13:02:d1:b6:4f |
| Destination | 00:16:b6:f7:1d:51 |
| BSSID | 00:16:b6:f7:1d:51 |
| Reason Code | Unspecified Reason (0x0001) |

### Penjelasan

Frame Deauthentication digunakan untuk mengakhiri hubungan antara client dan Access Point. Pada hasil capture terlihat client melakukan proses deauthentication dengan alasan **Unspecified Reason (0x0001)**.

---

# Kesimpulan

1. Beacon Frame digunakan oleh Access Point untuk mengumumkan keberadaan jaringan WiFi kepada perangkat di sekitarnya.
2. SSID yang diamati pada praktikum ini adalah **30 Munroe St** dengan BSSID **00:16:b6:f7:1d:51**.
3. Transfer data dilakukan menggunakan frame data IEEE 802.11 yang membawa paket HTTP.
4. Client dengan alamat MAC **00:13:02:d1:b6:4f** melakukan Association Request untuk bergabung ke jaringan WiFi.
5. Setelah komunikasi selesai, client melakukan proses Deauthentication dengan reason code **0x0001**.
6. Wireshark dapat digunakan untuk menganalisis seluruh proses komunikasi WiFi mulai dari beacon, association, transfer data, hingga deauthentication.

---

# Dokumentasi Hasil Praktikum

## 1. Beacon Frame

Filter:

```text
wlan.fc.type_subtype == 8
```

![Beacon Frame](assets/beacon-frame.png)

Gambar menunjukkan Access Point dengan SSID **30 Munroe St** mengirimkan beacon frame secara periodik kepada seluruh perangkat di jaringan.

---

## 2. Association Request

Filter:

```text
wlan.fc.type_subtype == 0
```

![Association Request](assets/association-request.png)

Terlihat client mengirimkan Association Request kepada Access Point dengan SSID **30 Munroe St** untuk bergabung ke jaringan WiFi.

---

## 3. HTTP Data Transfer

Filter:

```text
tcp.port == 80
```

![HTTP GET](assets/http-get.png)

Frame data IEEE 802.11 membawa paket HTTP GET menuju server **gaia.cs.umass.edu** untuk mengambil file **alice.txt**.

---

## 4. Deauthentication

Filter:

```text
wlan.fc.type_subtype == 12
```

![Deauthentication](assets/deauthentication.png)

Terlihat proses deauthentication antara client dan Access Point dengan reason code **0x0001 (Unspecified Reason)**.

---