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

# Program Kalkulator UI
Program kalkulator dalam bentuk UI mengubah [MainActivity.kt](https://github.com/ricii1/Blogspot-PPB/blob/main/KotlinKalkulator/Kalkulator/app/src/main/java/com/example/kalkulator/MainActivity.kt) dengan UI dibuat dari fungsi-fungsi composable.

[simplescreenrecorder-2026-04-01_11.49.27.webm](https://github.com/user-attachments/assets/f2ccac79-55b7-439c-b4e9-34a4d45d29b7)



```kt
package com.example.kalkulator

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.kalkulator.ui.theme.KalkulatorTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            KalkulatorTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    Kalkulator(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
fun Kalkulator(modifier: Modifier = Modifier) {
    // State untuk menyimpan data input dan hasil
    var angka1 by remember { mutableStateOf("") }
    var angka2 by remember { mutableStateOf("") }
    var hasil by remember { mutableStateOf("Hasil: 0") }
    var errorMsg by remember { mutableStateOf("") }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Text("KALKULATOR SEDERHANA", style = MaterialTheme.typography.headlineMedium)

        TextField(
            value = angka1,
            onValueChange = { angka1 = it },
            label = { Text("Angka Pertama") },
            modifier = Modifier.fillMaxWidth(),
            keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number)
        )

        TextField(
            value = angka2,
            onValueChange = { angka2 = it },
            label = { Text("Angka Kedua") },
            modifier = Modifier.fillMaxWidth(),
            keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number)
        )

        Row(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            listOf("+", "-", "*", "/", "mod").forEach { op ->
                Button(
                    onClick = {
                        try {
                            val n1 = angka1.toDouble()
                            val n2 = angka2.toDouble()

                            val res = when (op) {
                                "+" -> n1 + n2
                                "-" -> n1 - n2
                                "*" -> n1 * n2
                                "/" -> {
                                    if (n2 == 0.0) throw ArithmeticException("Pembagian nol")
                                    n1 / n2
                                }
                                "mod" -> {
                                    if (n2 == 0.0) throw ArithmeticException("Modulo nol")
                                    n1 % n2
                                }
                                else -> 0.0
                            }

                            hasil = "Hasil: $res"
                            errorMsg = ""

                        } catch (e: NumberFormatException) {
                            errorMsg = "Input harus berupa angka!"
                            hasil = "Hasil: Error"

                        } catch (e: ArithmeticException) {
                            errorMsg = "Tidak bisa menghitung dengan angka nol!"
                            hasil = "Hasil: Error Pembagian atau Modulo dengan 0"

                        } catch (e: Exception) {
                            errorMsg = "Terjadi kesalahan: ${e.localizedMessage}"
                        }
                    },
                    modifier = Modifier.weight(1f),
                    contentPadding = PaddingValues(0.dp)
                ) {
                    Text(op)
                }
            }
        }

        Spacer(modifier = Modifier.height(16.dp))

        Text(hasil, style = MaterialTheme.typography.headlineSmall)

        if (errorMsg.isNotEmpty()) {
            Text(errorMsg, color = Color.Red, style = MaterialTheme.typography.bodyMedium)
        }
    }
}

@Preview(showBackground = true)
@Composable
fun KalkulatorPreview() {
    KalkulatorTheme {
        Kalkulator()
    }
}
```