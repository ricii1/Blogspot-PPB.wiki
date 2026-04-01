Nama : Junathan Richie

NRP : 5025231019

# Program Kalkulator Kotlin


https://github.com/user-attachments/assets/89b7a30b-f2d7-401d-aa6c-9bd319154a67


Program dapat diakses di [main.kt berikut](https://github.com/ricii1/Blogspot-PPB/blob/main/KotlinKalkulator/main.kt)

```kt
// ANSI color codes
const val RED = "\u001B[31m"
const val GREEN = "\u001B[32m"
const val YELLOW = "\u001B[33m"
const val RESET = "\u001B[0m"

fun main() {

    println("${GREEN}=== KALKULATOR SEDERHANA ===${RESET}")
    while(true){
        println("${YELLOW}---Perhitungan Baru---${RESET}")
        try {
            print("Masukkan angka pertama (atau ketik 'keluar' untuk tutup): ")
            val input1 = readLine()!!

            if (input1.lowercase() == "keluar") {
                println("${GREEN}Terima kasih telah menggunakan kalkulator!${RESET}")
                break
            }

            val num1 = input1.toDouble()
            print("Masukkan operator (+, -, *, /, mod): ")
            val operator = readLine()

            print("Masukkan angka kedua: ")
            val num2 = readLine()!!.toDouble()

            val result = when (operator) {
                "+" -> num1 + num2
                "-" -> num1 - num2
                "*" -> num1 * num2
                "/" -> {
                    if (num2 != 0.0) num1 / num2
                    else {
                        println("${RED}Error: Tidak bisa dibagi dengan nol!${RESET}")
                        continue
                    }
                }
                "mod" -> num1 % num2
                else -> {
                    println("${RED}Error: Operator tidak valid!${RESET}")
                    continue
                }
            }

            println("${GREEN}Hasil: $result${RESET}")
        } catch (e: NumberFormatException){
            println("${RED}Error: Input tidak valid! Harap masukkan angka, bukan huruf.${RESET}")
        } catch (e: Exception){
            println("${RED}Error: Terjadi kesalahan sistem (${e.message})${RESET}")
        }
    }
}
```

## Penjelasan Program
###  Struktur Utama
- `fun main() { ... }`: Titik awal masuknya program. Semua kode yang ingin dijalankan harus berada di dalam fungsi main ini.

- `while(true) { ... }`: Perintah perulangan tak terbatas. Selama kondisinya true, kode di dalamnya akan terus dijalankan. Ini membuat kalkulatormu tidak langsung mati setelah sekali hitung.

### Input & Output (I/O)
- `println()`: Mencetak teks ke terminal dan secara otomatis menambah baris baru di akhirnya.

- `print()`: Sama seperti println, tapi tidak menambah baris baru (sehingga kursor input tetap di samping teks).

- `readLine()`: Perintah untuk mengambil input teks dari pengguna lewat keyboard.

- `!!` (Not-null assertion): Memberitahu Kotlin bahwa input pasti tidak kosong. Jika ternyata kosong, program akan error.

- `.toDouble()`: Mengubah data teks (String) menjadi angka desimal (Double) agar bisa dihitung secara matematis.

- `.lowercase()`: Mengubah teks menjadi huruf kecil semua. Ini berguna agar jika pengguna mengetik "KELUAR" atau "Keluar", program tetap mengenalinya sebagai "keluar".
- `ANSI color codes`: Mengubah teks menjadi berwarna dengan menggunakan ANSI color codes

```kt
const val RED = "\u001B[31m"
const val GREEN = "\u001B[32m"
const val YELLOW = "\u001B[33m"
const val RESET = "\u001B[0m"
```

### Logika & Alur
- `val`: Digunakan untuk membuat variabel yang nilainya tetap (tidak bisa diubah setelah diisi).

- `if (kondisi) { ... }`: Percabangan. Jika kondisi di dalam kurung terpenuhi, maka kode di dalamnya dijalankan.

- `break`: Perintah untuk menghentikan paksa perulangan (while) saat itu juga.

- `continue`: Perintah untuk melompati sisa kode di bawahnya dan langsung kembali ke awal perulangan (while).

- `when (variabel) { ... }`: Berfungsi sebagai switch-case dengan mencocokkan nilai variabel dengan berbagai pilihan (seperti operator +, -, dst).

- `->`: Operator panah yang digunakan dalam when untuk menentukan aksi apa yang harus dilakukan jika nilai cocok.

### Penanganan Error (Exception Handling)
- `try { ... }`: Blok kode yang "dicoba" jalankan. Jika di dalamnya terjadi error, program tidak akan langsung mati.

- `catch (e: Exception) { ... }`: Bagian yang "menangkap" error jika terjadi masalah di dalam blok try.

- `NumberFormatException`: Jenis error khusus yang terjadi jika program gagal mengubah teks menjadi angka (misalnya pengguna memasukkan huruf saat diminta angka).

### Operator Matematika
- `+, -, *, /, %`: Operator standar tambah, kurang, kali, bagi, dan modulo.