# tugas-uts-algoritma-khafi-khoirul-ansyah_2609076013
menentukan rangking pada siswa di suatu sekolah menggunakan bahasa pemograman java
# Tugas UTS Algoritma — Penentuan Kelulusan & Piala Top 3 Siswa (`RankingSimpel`)

- **Nama:** Khafi Khoirul Ansyah
- **NIM:** 2609076013
- **Bahasa Pemrograman:** Java (`java.util.Scanner`)
- **Nama File:** `RankingSimpel.java`

---

## 1. Latar Belakang

Berawal dari kegelisahan eksistensial di dunia pendidikan: *"Kenapa sih orang disebut Juara 1, Juara 2, dan Juara 3, padahal nilainya belum tentu diurutin?"* Di program `RankingSimpel` ini, sistem perangkingan berjalan dengan aturan main yang agak lain daripada yang lain—siapa saja yang dipanggil ke urutan 1 sampai 3 langsung dianggap "Top 3 Besar", bahkan kalau nilainya bikin elus dada.

Lebih anehnya lagi, punya predikat "juara" ternyata bukan tiket gratis buat dapat piala. Di sini berlaku hukum besi batas nilai minimal **70**: kalau nilainya tembus `>= 70`, selamat, kamu resmi berhak bawa pulang piala dengan penuh kebanggaan. Tapi kalau nilainya di bawah 70, sistem nggak bakal pakai bahasa HRD yang sopan—langsung disamakan sama nasib saldo DANA yang lagi tipis dan divonis nggak lulus tanpa ampun.

Program berbasis CLI (*Command Line Interface*) di **Java** ini dibuat sebagai eksperimen iseng tapi terstruktur untuk menggabungkan perulangan `for` (1 sampai 3), percabangan `if-else`, dan *roasting* tipis-tipis supaya pengecekan nilai siswa nggak terasa kaku dan membosankan.

---

## 2. Algoritma

Berikut langkah-langkah algoritma program `RankingSimpel`:

1. **Mulai** program.
2. Inisialisasi objek `Scanner` (`input`) untuk membaca masukan integer dari keyboard.
3. Tampilkan header `=== INPUT DATA TOP 3 BESAR ===`.
4. Lakukan perulangan (`for`) dengan variabel pencacah `i` mulai dari `1` sampai `3` (`i = 1, 2, 3`):
   - Tampilkan pesan `"Masukkan Nilai Juara ke-" + i + ": "`.
   - Baca nilai siswa bertipe `int` ke dalam variabel `nilai`.
   - **Percabangan (`if-else`):**
     - Jika `nilai >= 70`, tampilkan pesan lulus dan berhak mendapat piala.
     - Jika tidak (`nilai < 70`), tampilkan pesan tidak lulus dan tidak mendapat piala.
5. Setelah perulangan selesai (`i > 3`), tutup objek `Scanner` (`input.close()`) dan tampilkan pesan `"=== Semua data juara berhasil diinput! ==="`.
6. **Selesai**.

---

## 3. Flowchart

```mermaid
<img width="857" height="1022" alt="Diagram Tanpa Judul drawio (20)" src="https://github.com/user-attachments/assets/784ec48e-9d23-4d32-9a75-92175de1a36a" />
