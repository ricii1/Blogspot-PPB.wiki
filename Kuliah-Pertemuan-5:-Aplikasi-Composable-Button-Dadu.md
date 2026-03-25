Nama : Junathan Richie

NRP : 5025231019

# Aplikasi Composable Button Dadu
![simplescreenrecorder-2026-03-25_11 49 34](https://github.com/user-attachments/assets/966416dd-2c5b-4539-9dac-f5259b2417d7)

Perubahan utama kode berada pada bagian file [MainActivity.kt](https://github.com/ricii1/Blogspot-PPB/blob/main/DiceRoller/app/src/main/java/com/example/diceroller/MainActivity.kt) seperti berikut

```kt
package com.example.diceroller

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.Image
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.height
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.res.painterResource
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.diceroller.ui.theme.DiceRollerTheme
import kotlinx.coroutines.delay
import kotlinx.coroutines.launch
import androidx.compose.runtime.rememberCoroutineScope

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            DiceRollerTheme {
                DiceRollerApp()
            }
        }
    }
}

@Preview(showBackground = true)
@Composable
fun DiceRollerApp(){
    DiceRollerWithImageAndButton()
}

@Composable
fun DiceRollerWithImageAndButton(modifier: Modifier = Modifier){

    var result by remember { mutableStateOf(1) }
    var rolling by remember { mutableStateOf(false) }

    val scope = rememberCoroutineScope()

    val imageResource = when (result) {
        1 -> R.drawable.dice_1
        2 -> R.drawable.dice_2
        3 -> R.drawable.dice_3
        4 -> R.drawable.dice_4
        5 -> R.drawable.dice_5
        else -> R.drawable.dice_6
    }

    Column(
        modifier = modifier,
        horizontalAlignment = Alignment.CenterHorizontally
    ){
        Image(
            painterResource(id = imageResource),
            contentDescription = "Dice rolled $result"
        )

        Spacer(modifier = Modifier.height(16.dp))

        Button(
            onClick = {
                if (!rolling) {
                    rolling = true

                    scope.launch {
                        repeat(10) {
                            result = (1..6).random()
                            delay(80)
                        }
                        result = (1..6).random()
                        rolling = false
                    }
                }
            }
        ){
            Text(text = "Roll")
        }
    }
}
```

Beberapa komponen yang digunakan sebagai berikut.

- `mutableStateOf`: Ini adalah cara Jetpack Compose menyimpan data yang bisa berubah-ubah (disebut state). Pada kode di atas, result menyimpan angka dadu (1-6) dan rolling menyimpan status apakah dadu sedang berputar (true/false). Jika nilai ini diubah, Compose akan otomatis memperbarui tampilan UI di layar.

- `remember`: Berfungsi untuk "mengingat" nilai dari mutableStateOf di dalam memori. Tanpa remember, setiap kali layar diperbarui (rekomposisi), nilai dadu akan selalu kembali ke angka awal (1) dan animasi akan kacau.

- `Button`: Ini adalah komponen visual berbentuk tombol. Bagian onClick = { ... } adalah blok kode penentu aksi dan segala perintah di dalamnya hanya akan dieksekusi ketika pengguna menekan tombol tersebut.

- `rememberCoroutineScope` & `scope.launch`: Karena efek animasi putaran dadu membutuhkan waktu tunggu (jeda), diperlukan Coroutine. Fitur ini memungkinkan aplikasi menjalankan tugas delay(80) dan mengacak angka dadu berulang kali di latar belakang tanpa membuat layar aplikasi freeze.

- `Image` & `painterResource`: Image adalah komponen untuk menampilkan visual ke layar. painterResource berfungsi mengambil file gambar dari dalam folder proyek (misalnya R.drawable.dice_1) secara dinamis berdasarkan nilai result saat ini.