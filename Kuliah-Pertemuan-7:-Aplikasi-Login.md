Nama : Junathan Richie

NRP : 5025231019

# Program Aplikasi Login


https://github.com/user-attachments/assets/7b26f344-0282-4ffd-90d2-46a6786be3b6

Progm dapat diakses di [main.kt berikut](https://github.com/ricii1/Blogspot-PPB/blob/main/HalamanLogin/app/src/main/java/com/example/halamanlogin/MainActivity.kt)

```kt
package com.example.halamanlogin

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.Image
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.material3.Button
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.res.painterResource
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.text.input.PasswordVisualTransformation
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import com.example.halamanlogin.ui.theme.HalamanLoginTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            HalamanLoginTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    LoginScreen(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun LoginScreen(modifier: Modifier = Modifier){
    Column(
        modifier = Modifier.fillMaxSize(),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Image(painter = painterResource(id = R.drawable.login), contentDescription = "Login image",
            modifier = Modifier.size(200.dp))
        Text("Welcome Back", fontSize = 28.sp, fontWeight = FontWeight.Bold)

        Spacer(modifier=Modifier.height(4.dp))

        Text("Login to your account")

        var email by remember { mutableStateOf("") }
        var password by remember { mutableStateOf("") }
        OutlinedTextField(value=email, onValueChange = {email = it}, label = {
            Text("Email address")
        })

        Spacer(modifier=Modifier.height(8.dp))

        OutlinedTextField(value=password, onValueChange = {password = it}, label = {
            Text("Password")
        },
        visualTransformation = PasswordVisualTransformation(),
        keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Password)
        )
        Spacer(modifier=Modifier.height(8.dp))

        Button(onClick = { }){
            Text("Login")
        }
        Spacer(modifier=Modifier.height(32.dp))
        Text("Login to your account", modifier=Modifier.clickable{

        })
        Spacer(modifier=Modifier.height(32.dp))
        Text("Or sign in with")
        Row(
            modifier = Modifier.fillMaxWidth().padding(48.dp),
            horizontalArrangement = Arrangement.SpaceBetween
        ){
            Image(painter = painterResource(id = R.drawable.fb),
                contentDescription = "Facebook",
                modifier = Modifier.size(60.dp).clickable{
            })
            Image(painter = painterResource(id = R.drawable.google),
                contentDescription = "Google",
                modifier = Modifier.size(60.dp).clickable{
            })
            Image(painter = painterResource(id = R.drawable.xicon),
                contentDescription = "X",
                modifier = Modifier.size(60.dp).clickable{
            })
        }
    }
}

@Preview(showBackground = true)
@Composable
fun LoginScreenPreview() {
    HalamanLoginTheme {
        LoginScreen()
    }
}
```

Beberapa fungsi composable input yang digunakan sebagai berikut: 
- `OutlinedTextField` : Komponen input teks dengan garis tepi (border).
> - `value`: Menampilkan teks yang sedang tersimpan di dalam state.
> - `onValueChange`: Fungsi lambda yang menangkap setiap ketikan pengguna untuk memperbarui variabel state.
> - `label`: Teks petunjuk yang akan melayang ke atas saat kolom input aktif.
- `visualTransformation`: Mengubah tampilan teks input secara visual, contohnya `PasswordVisualTransformation()` yang menyembunyikan karakter menjadi titik/bintang.
- `keyboardOptions`: Mengatur jenis keyboard yang muncul (misalnya `KeyboardType.Password` untuk memunculkan layout keyboard khusus kata sandi).