# CIPHER R-SOCIETY (v1.0)

A custom **128-bit symmetric block cipher** delivered as a **Windows executable (.exe)**, developed as an academic project for **Information Security (Fall 2025)** at **Sindh Madressatul Islam University (SMIU)**.

> **Educational use only**. Ethical & lab environments only.

---

## ✨ Features

- **128-bit block size**, **128-bit key**
- **16-round Enhanced Feistel Network**
- **CBC mode** with random **IV** and **PKCS#7 padding**
- Standalone **Windows executable** (no Python required)
- Three design pillars:
  - **Illusion of Control** (dynamic key schedule)
  - **Non-Commutative Algebraic Cascade** (round function)
  - **Global Diffusion** (initial & final bit permutations)

---

## 📦 Repository Contents

- `Cipher_R_SOCIETY.exe` — **Standalone Windows application**
- `R-Society-Final-Report.docx` — Full project documentation
- `img/` — Demo screenshots

> 🔒 **Note:** Python source code is intentionally not included.  
> This repository distributes the **compiled executable only** for demonstration and evaluation purposes.

---

## 🖥️ System Requirements

- **Windows 10 / 11 (64-bit)**
- No Python installation required

---

## 🚀 How to Run

1. Download `Cipher_R_SOCIETY.exe`
2. Double-click to run
3. A terminal window will open with the menu:

## You'll See a Menu on Your Command Prompt
1. Encrypt Message/File
2. Decrypt Message/File
3. Exit


---

## 🧪 Encryption

1. Select **Encrypt**
2. Enter a **16-character key**
3. Enter a **message** or **file name**
4. Encrypted outputs:
   - `.bin` (binary ciphertext)
   - `.txt` (hex-encoded ciphertext)

---

## 🔓 Decryption

1. Select **Decrypt**
2. Provide encrypted file or hex string
3. Enter the same key
4. Output is displayed and saved automatically

---

## 📸 Demo Screenshots

**Encryption:**

![Encryption Demo](img/demo_encrypt.png)

**Decryption:**

![Decryption Demo](img/demo_decrypt.png)

---

## 👥 Team ($ubX0n.3x3)

- **Muhammad Ayaan Aslam** — Global Diffusion & CBC Mode  
- **Syed Zubair Sarwar** — Key Schedule Logic  
- **Muawiya Ali** — Round Function Design  
- **Zulqarnain Ahmed** — Architecture, Implementation & Final Assembly  

---

## 📜 Disclaimer

This cipher is an **academic demonstration project** created to illustrate cryptographic principles such as confusion, diffusion, Feistel reversibility, and CBC mode operation.

❗ It is **not intended for real-world secure communication**.

---

## 📄 Documentation

See **`R-Society-Final-Report.docx`** for:
- Cipher architecture
- Mathematical formulation
- Design rationale
- Security discussion

---

## 🔗 Connect With Me

**Zulqarnain Ahmed**  
🎓 Information Security Student | Cryptography & Python  
🔐 Cipher R-Society Project Author  

👉 https://linktr.ee/zulqarnainahmed07
