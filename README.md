# GUI-Based Chat Application using Python

## 👥 Group Members

* Raja Ali Shahid (63158)
* Bilal Kiani (62214)

---

## 📌 Project Overview

This repository contains multiple assignments based on **socket programming and client-server communication systems**.
The project demonstrates the evolution from a basic single client-server model to a multi-client chat system and finally a GUI-based chat application.

---

## 📂 Folder Structure

```
GUI-Chat-Application-Python/
 ├── Assignment-1-Single-Client-Server/
 ├── Assignment-2-Multi-Client-Chat-System/
 ├── Assignment-3-GUI-Chat-Application/
```

---

## 🧠 Assignment Details

### 🔹 Assignment 1: Single Client-Server

* Basic socket programming implementation
* One client connects to server
* Message sent from client to server

📌 Features:

* Simple connection using TCP
* One-way communication

---

### 🔹 Assignment 2: Multi-Client Chat System

* Server handles multiple clients using threads
* Linked list used to store client information
* Clients can send messages simultaneously

📌 Features:

* Multi-client support
* Commands:

  * `/list` → show connected clients
  * `/msg <name> <message>` → send private message
  * `/quit` → exit

---

### 🔹 Assignment 3: GUI Chat Application (Python)

* GUI built using Tkinter
* Real-time chat system
* Client-server architecture

📌 Features:

* User-friendly interface
* Multiple users communication
* Live message display

---

## ⚙️ Technologies Used

* C++ (Socket Programming)
* Python (Tkinter GUI)
* Linux (Kali Linux Environment)
* Networking Concepts

---

## ▶️ How to Run

### 🖥️ Assignment 1 & 2 (C++)

Step 1: Compile

```
g++ server.cpp -o server
g++ client.cpp -o client
```

Step 2: Run server

```
./server
```

Step 3: Run client (in another terminal)

```
./client
```

---

### 🖥️ Assignment 3 (Python GUI)

Run:

```
python3 gui.py 127.0.0.1 5566 Username
```

---

## 📊 Results

* Successful communication between client and server
* Multi-client system working correctly
* GUI chat application functioning properly

According to the report, the system successfully handled multiple clients and enabled real-time communication between users 

---

## ⚠️ Limitations

* Works only on local network
* No encryption
* Limited UI design

---

## 🚀 Future Improvements

* Add encryption for security
* Improve GUI design
* Add file sharing
* Implement login system

---

## 📚 References

* Python Documentation: https://docs.python.org/3/
* Tkinter Documentation: https://docs.python.org/3/library/tkinter.html
* Socket Programming Guide

---

## ✅ Conclusion

This project demonstrates the practical implementation of socket programming concepts, including client-server communication, multi-threading, and GUI-based interaction.
