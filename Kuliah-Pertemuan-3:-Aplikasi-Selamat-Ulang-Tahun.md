Nama : Junathan Richie

NRP : 5025231019

# Aplikasi Selamat Ulang Tahun
<img width="920" height="591" alt="image" src="https://github.com/user-attachments/assets/885c1e9c-f737-4dfc-be4f-5895a10a5626" />

Perubahan utama kode ini berada pada bagian file [MainActivity.kt](https://github.com/ricii1/Blogspot-PPB/blob/main/HappyBirthday/app/src/main/java/com/example/happybirthday/MainActivity.kt) seperti berikut

```kt
package com.example.happybirthday

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import com.example.happybirthday.ui.theme.HappyBirthdayTheme
import androidx.compose.material3.Surface
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            HappyBirthdayTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ){
                    GreetingText("Happy Birthday Sam", "From Emma")
                }
            }
        }
    }
}

@Composable
fun GreetingText(message: String, from: String, modifier: Modifier = Modifier){
    Column {
        Text(
            text = message,
            fontSize = 100.sp,
            lineHeight = 116.sp
        )
        Text(
            text = from,
            fontSize = 36.sp,
            modifier = Modifier.align(alignment = androidx.compose.ui.Alignment.End)
        )
    }
}

@Preview(showBackground = true)
@Composable
fun BirthdayCardPreview() {
    HappyBirthdayTheme {
        GreetingText("Happy Birthday Sam", "From Emma")
    }
}
```
Aplikasi ini menggunakan beberapa fungsi composable seperti
* **HappyBirthdayTheme**: Wrapper tema utama yang memastikan aplikasi mengikuti panduan desain (warna dan tipografi) yang telah ditentukan di project Anda.
* **Surface**: Komponen kontainer yang menyediakan latar belakang (background) dan menentukan skema warna dasar agar teks terlihat kontras.
* **GreetingText**: Fungsi yang bertugas menyusun elemen teks ucapan secara spesifik.
* **Column**: Komponen layouting yang menyusun elemen secara vertikal (dari atas ke bawah). Di sini, Column memastikan nama pengirim berada di bawah ucapan utama.
* **Text**: Komponen dasar untuk menampilkan tulisan. Digunakan untuk menampilkan pesan ucapan dan nama pengirim dengan pengaturan fontSize dan lineHeight yang berbeda.
* **Modifier**: Objek yang digunakan untuk mendekorasi atau mengubah perilaku composable. Contohnya Modifier.fillMaxSize() agar layout memenuhi layar dan Modifier.align() untuk menggeser teks ke posisi tertentu.
* **@Preview**: Anotasi khusus yang memungkinkan kita melihat tampilan UI secara langsung di Android Studio tanpa harus menjalankan aplikasi di emulator atau perangkat fisik.

Kode lengkap aplikasi ini dapat dilihat di link berikut
https://github.com/ricii1/Blogspot-PPB/tree/main/HappyBirthday
