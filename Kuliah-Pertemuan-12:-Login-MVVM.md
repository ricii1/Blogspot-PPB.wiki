Nama : Junathan Richie

NRP : 5025231019

# Aplikasi Login MVVM + Room Database

Aplikasi Android sederhana untuk login user menggunakan arsitektur MVVM, Room Database, dan Jetpack Compose. Kode lengkap dapat dilihat [di sini](https://github.com/ricii1/Blogspot-PPB/tree/main/loginmvvm)

## Struktur Folder

```
com.example.login_mvvm
├── data/
│   ├── local/
│   │   ├── dao/UserDao.kt
│   │   ├── database/AppDatabase.kt
│   │   └── entity/User.kt
│   └── repository/UserRepository.kt
├── ui/
│   └── screen/LoginScreen.kt
└── viewmodel/
    ├── LoginViewModel.kt
    └── LoginViewModelFactory.kt
```

## Kode Program

### Entity User

```kt
@Entity(tableName = "users")
data class User(
    @PrimaryKey(autoGenerate = true)
    val id: Int = 0,
    val username: String,
    val password: String
)
```

### DAO (Data Access Object)

```kt
@Dao
interface UserDao {

    @Insert
    suspend fun insert(user: User)

    @Query("SELECT * FROM users WHERE username = :username AND password = :password")
    suspend fun login(username: String, password: String): User?
}
```

### Database

```kt
@Database(entities = [User::class], version = 1)
abstract class AppDatabase : RoomDatabase() {

    abstract fun userDao(): UserDao

    companion object {
        @Volatile
        private var INSTANCE: AppDatabase? = null

        fun getDatabase(context: Context): AppDatabase {
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "login_db"
                ).build()
                INSTANCE = instance
                instance
            }
        }
    }
}
```

### Repository

```kt
class UserRepository(private val dao: UserDao) {

    suspend fun insert(user: User) {
        dao.insert(user)
    }

    suspend fun login(username: String, password: String): User? {
        return dao.login(username, password)
    }
}
```

### ViewModel

```kt
class LoginViewModel(private val repository: UserRepository) : ViewModel() {

    var loginState by mutableStateOf("")
        private set

    fun login(username: String, password: String) {
        viewModelScope.launch {
            val user = repository.login(username, password)
            loginState = if (user != null) "Login Berhasil" else "Username atau Password Salah"
        }
    }

    fun insertDummyUser() {
        viewModelScope.launch {
            repository.insert(User(username = "admin", password = "12345"))
        }
    }
}
```

### UI Login Screen

```kt
@Composable
fun LoginScreen(viewModel: LoginViewModel) {
    var username by remember { mutableStateOf("") }
    var password by remember { mutableStateOf("") }

    Column(
        modifier = Modifier.fillMaxSize().padding(16.dp),
        verticalArrangement = Arrangement.Center
    ) {
        TextField(value = username, onValueChange = { username = it }, label = { Text("Username") })
        Spacer(modifier = Modifier.height(8.dp))
        TextField(value = password, onValueChange = { password = it }, label = { Text("Password") })
        Spacer(modifier = Modifier.height(16.dp))
        Button(onClick = { viewModel.login(username, password) }) { Text("Login") }
        Spacer(modifier = Modifier.height(16.dp))
        Text(viewModel.loginState)
    }
}
```

## Penjelasan Program

### Arsitektur MVVM

Aplikasi ini mengikuti pola arsitektur **MVVM (Model-View-ViewModel)** yang memisahkan tanggung jawab setiap lapisan:

- **Model**: Lapisan data yang terdiri dari `Entity`, `DAO`, `Database`, dan `Repository`. Bertanggung jawab mengelola data dari Room Database.
- **View**: Lapisan UI yang dibuat dengan Jetpack Compose (`LoginScreen`). Hanya menampilkan data dan meneruskan aksi pengguna ke ViewModel.
- **ViewModel**: Jembatan antara View dan Model (`LoginViewModel`). Menyimpan state UI dan menjalankan logika bisnis menggunakan coroutine.

Alur kerja MVVM pada aplikasi ini:
```
User klik tombol login
        ↓
Compose UI (LoginScreen)
        ↓
ViewModel.login()
        ↓
Repository.login()
        ↓
DAO.login()
        ↓
Room Database (SQLite)
        ↓
Data dikembalikan
        ↓
ViewModel update state (loginState)
        ↓
Compose UI recompose
```

### Room Database

- `@Entity`: Anotasi yang menandai sebuah data class sebagai tabel dalam database SQLite. Setiap field menjadi kolom tabel.
- `@PrimaryKey(autoGenerate = true)`: Menandai field sebagai primary key yang nilainya otomatis bertambah setiap ada data baru.
- `@Dao`: Anotasi yang menandai interface sebagai Data Access Object, tempat mendefinisikan operasi database.
- `@Insert`: Anotasi untuk operasi INSERT ke database. Room otomatis menghasilkan query SQL-nya.
- `@Query`: Anotasi untuk menjalankan query SQL kustom. Parameter `:username` dan `:password` otomatis di-bind dari argumen fungsi.
- `@Database`: Anotasi pada abstract class yang merupakan entry point utama Room Database. Menentukan daftar entity dan versi database.
- `@Volatile`: Memastikan nilai variabel `INSTANCE` selalu dibaca dari memori utama, bukan cache thread, sehingga aman diakses oleh banyak thread.
- `synchronized(this)`: Memastikan hanya satu thread yang bisa membuat instance database di saat yang sama (thread-safe singleton).

### Kotlin Coroutines

- `suspend fun`: Fungsi yang bisa dijeda (di-suspend) tanpa memblokir thread. Wajib dipanggil dari coroutine atau suspend function lain.
- `viewModelScope.launch`: Membuat coroutine yang terikat dengan lifecycle ViewModel. Coroutine otomatis dibatalkan saat ViewModel dihancurkan.
- `CoroutineScope`: Lingkup di mana coroutine berjalan. Menentukan kapan coroutine akan dibatalkan.

### Jetpack Compose

- `@Composable`: Anotasi yang menandai sebuah fungsi sebagai fungsi UI Compose. Fungsi ini bisa memanggil fungsi Composable lainnya.
- `remember { mutableStateOf("") }`: Membuat state lokal yang diingat Compose antar recomposition. Perubahan nilai memicu recomposition UI.
- `by`: Delegasi properti Kotlin yang memungkinkan penggunaan `username` langsung (tanpa `.value`) sebagai pembaca dan penulis state.
- `LaunchedEffect(Unit)`: Menjalankan blok kode coroutine satu kali saat Composable pertama kali masuk ke Composition. `Unit` sebagai key berarti hanya dijalankan sekali.

### ViewModelFactory

- `ViewModelProvider.Factory`: Interface yang harus diimplementasikan agar `ViewModel` bisa dibuat dengan constructor yang memiliki parameter (dependency injection manual).
- `viewModel(factory = factory)`: Fungsi dari `lifecycle-viewmodel-compose` untuk mendapatkan instance `ViewModel` di dalam Composable, menggunakan factory yang disediakan.

## Simulasi Login

| Username | Password | Output |
|----------|----------|--------|
| admin    | 12345    | Login Berhasil |
| admin    | salah    | Username atau Password Salah |
| kosong   | kosong   | Username atau Password Salah |