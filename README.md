# Character Manager — TP8 (Java Visual SIH-6406)

Project Java untuk mengelola dan menampilkan karakter melalui antarmuka grafis. TP8 berfokus pada daftar karakter dinamis, statistik rata-rata level, dan pemisahan peran Model-View.

## TP8 — Aliran Data
### Aliran Data dan MVC

`Main` menyiapkan data karakter melalui `CharacterManager`, yang bertindak sebagai bagian Model untuk mengelola koleksi. `Main` lalu mengambil salinan koleksi dengan `getAllCharacters()` dan meneruskannya ke constructor `MainWindow`. `MainWindow` berperan sebagai View: ia mengiterasi data tersebut untuk menampilkan lima karakter dan menghitung rata-rata level. Dengan demikian, pengelolaan data berada di Model, sedangkan penyajian antarmuka berada di View dan `Main` mengoordinasikan keduanya.

### Karakter Tambahan

- **Brisa — HEALER, level 6:** dipilih sebagai karakter pendukung dengan level lebih tinggi agar variasi tipe dan statistik di daftar lebih terlihat.
- **Raka — WARRIOR, level 2:** dipilih sebagai petarung pemula; levelnya yang rendah memberi kontras dengan karakter level tinggi seperti Brisa.
![Screenshot output terminal Character Manager](screenshots/terminal-outputTP8.png)
 
## Struktur Project

```text
CharacterManager/
├── terminal-output.png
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
- **Google Docs Bagian D TP8:** [JavaVisual_TP08](https://1drv.ms/w/c/1d78f010e614b050/IQA4VHDqHdyXRYKcDOky6ItPAY3Gw_KmXQ9RweXA3S98pIc?e=OxKafT)
