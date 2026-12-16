# Character Manager — TP8 (Java Visual SIH-6406)

Project Java untuk mengelola dan menampilkan karakter melalui antarmuka grafis. TP8 berfokus pada daftar karakter dinamis, statistik rata-rata level, dan pemisahan peran Model-View.

## Bukti Output Program

Screenshot berikut menunjukkan output program di terminal:

![Screenshot output terminal Character Manager](screenshots/terminal-outputTP8.png)

## Aliran Data dan MVC

`Main` menyiapkan data karakter melalui `CharacterManager`, yang bertindak sebagai bagian Model untuk mengelola koleksi. `Main` lalu mengambil salinan koleksi dengan `getAllCharacters()` dan meneruskannya ke constructor `MainWindow`. `MainWindow` berperan sebagai View: ia mengiterasi data tersebut untuk menampilkan lima karakter dan menghitung rata-rata level. Dengan demikian, pengelolaan data berada di Model, sedangkan penyajian antarmuka berada di View dan `Main` mengoordinasikan keduanya.

## Karakter Tambahan

- **Brisa** — HEALER, level 6: dipilih sebagai karakter pendukung dengan level lebih tinggi agar variasi tipe dan statistik di daftar lebih terlihat.
- **Raka** — WARRIOR, level 2: dipilih sebagai petarung pemula; levelnya yang rendah memberi kontras dengan karakter level tinggi seperti Brisa.

## Struktur Project

```text
CharacterManager/
├── screenshots/
│   └── terminal-outputTP8.png
├── src/
│   ├── Main.java
│   └── com/
│       └── unpri/
│           └── charactermanager/
│               ├── model/
│               │   ├── Character.java
│               │   ├── CharacterManager.java
│               │   └── CharacterType.java
│               └── view/
│                   └── MainWindow.java
└── README.md
```

## Identitas

- **Nama:** Bona Stiven Hutagalung
- **NIM:** 253303621216
- **Google Docs Bagian D TP8:** https://onedrive.live.com/:w:/g/personal/1D78F010E614B050/IQA4VHDqHdyXRYKcDOky6ItPAY3Gw_KmXQ9RweXA3S98pIc?resid=1D78F010E614B050!sea705438dc1d4597829c0ce932e88b4f&ithint=file%2Cdocx&e=OxKafT&migratedtospo=true&redeem=aHR0cHM6Ly8xZHJ2Lm1zL3cvYy8xZDc4ZjAxMGU2MTRiMDUwL0lRQTRWSERxSGR5WFJZS2NET2t5Nkl0UEFZM0d3X0ttWFE5UndlWEEzUzk4cEljP2U9T3hLYWZU