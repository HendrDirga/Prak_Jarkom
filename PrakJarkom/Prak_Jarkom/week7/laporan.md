# MODUL 7 - SOCKET PROGRAMMING: MEMBUAT APLIKASI JARINGAN



|       |  |
| --------- | ---------- |
| Nama      | Hendra Dirga Dwi Saputra   |
| Nim     | 103072430018          |
| Kelas | IF-04-01        |
---

# Tujuan Praktikum

1. Memahami konsep komunikasi client-server menggunakan socket.
2. Membuat aplikasi jaringan sederhana menggunakan protokol UDP.
3. Membuat aplikasi jaringan sederhana menggunakan protokol TCP.
4. Memahami perbedaan mekanisme komunikasi UDP dan TCP.

---

# Praktikum Socket UDP

## Kode UDPServer.py

```python
from socket import *

serverPort = 12000

serverSocket = socket(AF_INET, SOCK_DGRAM)
serverSocket.bind(('', serverPort))

print("The server is ready to receive")

while True:
    message, clientAddress = serverSocket.recvfrom(2048)

    modifiedMessage = message.decode().upper()

    serverSocket.sendto(
        modifiedMessage.encode(),
        clientAddress
    )
```

## Kode UDPClient.py

```python
from socket import *

serverName = "localhost"
serverPort = 12000

clientSocket = socket(AF_INET, SOCK_DGRAM)

message = input("Input lowercase sentence: ")

clientSocket.sendto(
    message.encode(),
    (serverName, serverPort)
)

modifiedMessage, serverAddress = clientSocket.recvfrom(2048)

print(modifiedMessage.decode())

clientSocket.close()
```

## Langkah Kerja UDP

1. Membuat file UDPServer.py dan UDPClient.py.
2. Menjalankan UDPServer.py terlebih dahulu.
3. Server melakukan binding pada port 12000 dan menunggu data dari client.
4. Menjalankan UDPClient.py.
5. Client memasukkan kalimat "halo kawan".
6. Client mengirim data ke server menggunakan metode sendto().
7. Server menerima data menggunakan recvfrom().
8. Server mengubah seluruh huruf menjadi kapital menggunakan fungsi upper().
9. Server mengirim kembali hasil modifikasi ke client.
10. Client menerima data dan menampilkannya di terminal.

## Hasil Pengujian UDP

Input Client:

```text
halo kawan
```

Output:

```text
HALO KAWAN
```

## Analisis UDP

Pada percobaan ini komunikasi antara client dan server berhasil dilakukan menggunakan protokol UDP. Client mengirimkan pesan ke server tanpa melakukan pembentukan koneksi terlebih dahulu. Server menerima pesan, mengubah seluruh huruf menjadi huruf kapital, kemudian mengirimkan kembali hasilnya kepada client. Hal ini menunjukkan bahwa UDP mampu melakukan komunikasi data secara sederhana dengan mekanisme pengiriman datagram.

---

# Praktikum Socket TCP

## Kode TCPServer.py

```python
from socket import *

serverPort = 12000

serverSocket = socket(AF_INET, SOCK_STREAM)

serverSocket.bind(('', serverPort))

serverSocket.listen(1)

print("The server is ready to receive")

while True:
    connectionSocket, addr = serverSocket.accept()

    sentence = connectionSocket.recv(1024).decode()

    capitalizedSentence = sentence.upper()

    connectionSocket.send(
        capitalizedSentence.encode()
    )

    connectionSocket.close()
```

## Kode TCPClient.py

```python
from socket import *

serverName = "localhost"
serverPort = 12000

clientSocket = socket(AF_INET, SOCK_STREAM)

clientSocket.connect(
    (serverName, serverPort)
)

sentence = input("Input lowercase sentence: ")

clientSocket.send(
    sentence.encode()
)

modifiedSentence = clientSocket.recv(1024)

print("From Server:", modifiedSentence.decode())

clientSocket.close()
```

## Langkah Kerja TCP

1. Membuat file TCPServer.py dan TCPClient.py.
2. Menjalankan TCPServer.py terlebih dahulu.
3. Server melakukan binding pada port 12000 dan mulai mendengarkan koneksi menggunakan listen().
4. Menjalankan TCPClient.py.
5. Client melakukan koneksi ke server menggunakan connect().
6. Client memasukkan kata "jarkom".
7. Client mengirim data ke server menggunakan send().
8. Server menerima data menggunakan recv().
9. Server mengubah seluruh huruf menjadi huruf kapital menggunakan fungsi upper().
10. Server mengirim hasil modifikasi kembali ke client.
11. Client menerima dan menampilkan hasil yang dikirim server.
12. Koneksi TCP ditutup menggunakan close().

## Hasil Pengujian TCP

Input Client:

```text
jarkom
```

Output:

```text
From Server: JARKOM
```



# Perbandingan UDP dan TCP

| UDP                                 | TCP                                       |
| ----------------------------------- | ----------------------------------------- |
| Tidak memerlukan koneksi            | Memerlukan koneksi                        |
| Menggunakan SOCK_DGRAM              | Menggunakan SOCK_STREAM                   |
| Lebih cepat                         | Lebih andal                               |
| Tidak menjamin pengiriman data      | Menjamin pengiriman data                  |
| Menggunakan sendto() dan recvfrom() | Menggunakan connect(), send(), dan recv() |

---

# Kesimpulan

1. Socket memungkinkan komunikasi antara client dan server melalui jaringan komputer.
2. UDP merupakan protokol connectionless yang lebih sederhana dan cepat karena tidak memerlukan pembentukan koneksi.
3. TCP merupakan protokol connection-oriented yang menjamin pengiriman data secara andal.
4. Pada percobaan UDP dan TCP, server berhasil mengubah pesan yang dikirim client menjadi huruf kapital dan mengirimkannya kembali.
5. Implementasi socket menggunakan Python dapat digunakan untuk membangun aplikasi jaringan sederhana berbasis client-server.
