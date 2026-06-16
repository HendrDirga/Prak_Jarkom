# MODUL 9 – WEB SERVER

|       |  |
| --------- | ---------- |
| Nama      | Hendra Dirga Dwi Saputra   |
| Nim     | 103072430018          |
| Kelas | IF-04-01        |
---

## Tujuan Praktikum

Mahasiswa mampu membuat program web server sederhana berbasis TCP Socket Programming menggunakan Python yang dapat menerima permintaan HTTP dari client dan mengirimkan file HTML sebagai respons.

---

# Langkah Kerja

## 1. Membuat File HTML

Membuat file bernama `HelloWorld.html` yang akan dikirimkan oleh web server kepada browser.

### Source Code HelloWorld.html

```html
<html>
<head>
    <title>Modul 9</title>
</head>
<body>
    <h1>Hello World</h1>
    <p>Praktikum Web Server Socket Programming</p>
</body>
</html>
```

---

## 2. Membuat Program Web Server

Membuat file Python bernama `WebServer.py` yang berfungsi sebagai web server sederhana.

### Source Code WebServer.py

```python
from socket import *
import sys

serverSocket = socket(AF_INET, SOCK_STREAM)

# Prepare a server socket
serverPort = 6789

serverSocket.bind(('', serverPort))
serverSocket.listen(1)

print("The server is ready to receive")

while True:

    # Establish the connection
    print('Ready to serve...')

    connectionSocket, addr = serverSocket.accept()

    try:

        message = connectionSocket.recv(1024).decode()

        filename = message.split()[1]

        f = open(filename[1:])

        outputdata = f.read()

        # Send one HTTP header line into socket
        connectionSocket.send("HTTP/1.1 200 OK\r\n\r\n".encode())

        # Send the content of the requested file to the client
        for i in range(0, len(outputdata)):
            connectionSocket.send(outputdata[i].encode())

        connectionSocket.send("\r\n".encode())

        connectionSocket.close()

    except IOError:

        # Send response message for file not found
        connectionSocket.send(
            "HTTP/1.1 404 Not Found\r\n\r\n".encode()
        )

        connectionSocket.send(
            "<html><body><h1>404 Not Found</h1></body></html>".encode()
        )

        # Close client socket
        connectionSocket.close()

serverSocket.close()

sys.exit()
```

---

## 3. Menjalankan Server

Server dijalankan menggunakan perintah:

```bash
python WebServer.py
```

Server akan melakukan binding pada port 6789 dan menunggu koneksi dari browser.

---

## 4. Mengakses File HTML

Browser diarahkan menuju alamat:

```text
http://localhost:6789/HelloWorld.html
```

Apabila file ditemukan, browser akan menampilkan halaman HTML yang dikirimkan oleh server.

---

## 5. Menguji Error 404

Browser diarahkan menuju alamat:

```text
http://localhost:6789/salah.html
```

Karena file tidak tersedia pada direktori server, browser akan menerima pesan error 404 Not Found.

---

# Hasil Percobaan


## Screenshot Server Berjalan

![Server Running](assets/server_running.png)

Berdasarkan gambar di atas, server berhasil dijalankan menggunakan Python dan berada pada kondisi siap menerima koneksi dari client. Pesan "Ready to serve..." menunjukkan bahwa server sedang menunggu permintaan HTTP dari browser.

---

## Screenshot Halaman HelloWorld

![Hello World](assets/helloworld.png)

Gambar di atas menunjukkan bahwa browser berhasil menerima dan menampilkan isi file HelloWorld.html yang dikirimkan oleh server. Hal ini membuktikan bahwa komunikasi HTTP antara browser dan server berjalan dengan baik.

---

## Screenshot Error 404 Not Found

![404 Not Found](assets/404.png)

Gambar di atas menunjukkan hasil ketika client meminta file yang tidak tersedia pada server. Server mengirimkan respons HTTP 404 Not Found sebagai tanda bahwa file yang diminta tidak ditemukan.

---


# Kesimpulan

1. Socket Programming Python dapat digunakan untuk membuat web server sederhana berbasis TCP.
2. Web server berhasil menerima permintaan HTTP dari browser.
3. Web server berhasil mengirimkan file HTML kepada client.
4. Browser dapat menampilkan halaman web yang dikirimkan oleh server.
5. Server mampu menangani kesalahan akses file dengan mengirimkan pesan 404 Not Found.
6. Tujuan praktikum berhasil dicapai karena web server dapat melayani request HTTP dan memberikan respons yang sesuai.

---
