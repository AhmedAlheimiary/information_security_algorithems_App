# 🔐 Information Security Algorithms App

<div align="center">

![C#](https://img.shields.io/badge/C%23-.NET_Framework-239120?style=for-the-badge&logo=csharp&logoColor=white)
![Windows Forms](https://img.shields.io/badge/Windows_Forms-Desktop_App-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual_Studio-2019-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white)

**تطبيق تعليمي لخوارزميات أمن المعلومات والتشفير**

*A comprehensive educational application demonstrating 7 classical and modern encryption algorithms with bilingual support (English & Arabic)*

</div>

---

## 📋 Overview

This Windows Forms application serves as an educational tool for learning and experimenting with various **information security encryption algorithms**. It supports both **English** and **Arabic** alphabets, making it ideal for Arabic-speaking students studying cryptography.

---

## 🔑 Implemented Algorithms

| # | Algorithm | Type | Description |
|---|-----------|------|-------------|
| 1 | **Caesar Cipher** | Substitution | Shift-based encryption/decryption for English & Arabic alphabets |
| 2 | **Affine Cipher** | Substitution | Uses `(a × x + key) mod 26` formula with primality validation |
| 3 | **Playfair Cipher** | Polygraphic | 5×5 matrix-based bigram encryption (English & Arabic) |
| 4 | **Vigenère Cipher** | Polyalphabetic | Polyalphabetic substitution using a keyword |
| 5 | **RSA Encryption** | Asymmetric | Public/Private key 2048-bit encryption using `RSACryptoServiceProvider` |
| 6 | **Hill Cipher** | Polygraphic | 3×3 matrix multiplication with inverse key decryption |
| 7 | **Language Selector** | Utility | Switch between English and Arabic alphabet modes |

---

## 🚀 Features

- ✅ **7 Encryption Algorithms** — From classical ciphers to modern RSA
- ✅ **Bilingual Support** — Full Arabic and English alphabet encryption
- ✅ **Encrypt & Decrypt** — Two-way operations for all algorithms
- ✅ **User-Friendly UI** — Simple Windows Forms interface
- ✅ **Educational Purpose** — Clear implementation for learning

---

## 🛠️ Tech Stack

- **Language:** C# (.NET Framework)
- **UI Framework:** Windows Forms
- **IDE:** Visual Studio 2019
- **Cryptography:** System.Security.Cryptography (for RSA)

---

## 📁 Project Structure

```
information_security_algorithems_App/
├── information_security_algorithems_app.sln    # Visual Studio Solution
└── THE HW1 ALL ENCRAPTION/
    ├── Form1.cs                                # Main form — All encryption logic
    ├── Form2.cs                                # Secondary form
    ├── THE HW1 ALL ENCRAPTION.csproj           # Project configuration
    └── Properties/
        └── ...
```

---

## ⚙️ How to Run

1. **Prerequisites:** Visual Studio 2019 or later with .NET Framework support
2. **Clone the repository:**
   ```bash
   git clone https://github.com/AhmedAlheimiary/information_security_algorithems_App.git
   ```
3. **Open** `information_security_algorithems_app.sln` in Visual Studio
4. **Build & Run** (F5)

---

## 📸 Usage

1. Select an encryption algorithm from the interface
2. Choose the language (English / Arabic)
3. Enter your plaintext message
4. Enter the encryption key
5. Click **Encrypt** to see the ciphertext
6. Click **Decrypt** to reverse the process

---

## 👨‍💻 Author

**Ahmed Alheimiary**

---

## 📄 License

This project is for educational purposes.
