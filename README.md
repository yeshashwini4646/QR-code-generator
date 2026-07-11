# 🔗 QR Code Generator

A simple Python project that generates QR codes from text or URLs — quickly converting input data into a scannable QR code image for easy sharing and access.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

---

## 📖 About

This project takes any text or URL as input and generates a scannable QR code image, making it easy to share links or information in a compact, scannable format.

## ✨ Features

- 🔡 Generate QR codes from text or URLs
- 🖼️ Outputs a scannable QR code image
- ⚡ Quick and lightweight — simple script, no complex setup

## 📸 Sample Output

<div align="center">
<img src="./qrcode.png" alt="Sample QR Code" width="250"/>
</div>

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Python |
| **Library** | `qrcode` (Python QR code generation library) |

## 🚀 Getting Started

### Prerequisites
- [Python 3.9+](https://www.python.org/)

### Setup

```bash
# Clone the repository
git clone https://github.com/yeshashwini4646/QR-code-generator.git
cd QR-code-generator

# Install dependencies
pip install qrcode[pil]

# Run the script
python "qr codes.py"
```

The generated QR code image will be saved in the project folder (e.g. `qrcode.png`).

## 📂 Project Structure

```
QR-code-generator/
├── qr codes.py     # Main script — generates the QR code
├── qrcode.png       # Sample generated QR code
└── README.md
```

## 🔮 Future Improvements

- Accept custom input via command-line arguments
- Support batch QR code generation from a list of URLs
- Add customization options (color, logo embedding, size)

## 👩‍💻 Author

**Yeshashwini N**
[GitHub](https://github.com/yeshashwini4646) · [LinkedIn](https://www.linkedin.com/in/yeshashwini-n-414186308)

---

⭐ If you found this project useful, consider giving it a star!
