Nama : Junathan Richie

NRP : 5025231019

# Aplikasi Registrasi Siswa MVVM + Room Database

Aplikasi Android untuk registrasi dan pengelolaan data siswa dengan fungsi CRUD menggunakan arsitektur MVVM, Room Database, dan Jetpack Compose.

## Struktur Folder

```
com.example.registrasi_siswa
├── data/
│   ├── Siswa.kt
│   ├── SiswaDao.kt
│   └── AppDatabase.kt
├── ui/
│   ├── FormInput.kt
│   ├── StudentItem.kt
│   ├── MainScreen.kt
│   └── theme/
│       ├── Color.kt
│       ├── Theme.kt
│       └── Type.kt
├── viewmodel/
│   └── StudentViewModel.kt
└── MainActivity.kt
```

## Kode Program

### Entity Siswa

```kt
@Entity(tableName = "siswa")
data class Siswa(
    @PrimaryKey(autoGenerate = true)
    val id: Int = 0,
    val nama: String,
    val email: String
)
```

### DAO (Data Access Object)

```kt
@Dao
interface SiswaDao {

    @Insert
    suspend fun insertSiswa(siswa: Siswa)

    @Update
    suspend fun updateSiswa(siswa: Siswa)

    @Delete
    suspend fun deleteSiswa(siswa: Siswa)

    @Query("SELECT * FROM siswa ORDER BY id DESC")
    fun getAllSiswa(): Flow<List<Siswa>>
}
```

### Database

```kt
@Database(entities = [Siswa::class], version = 1)
abstract class AppDatabase : RoomDatabase() {

    abstract fun siswaDao(): SiswaDao

    companion object {
        @Volatile
        private var INSTANCE: AppDatabase? = null

        fun getDatabase(context: Context): AppDatabase {
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "siswa_database"
                ).build()
                INSTANCE = instance
                instance
            }
        }
    }
}
```

### ViewModel

```kt
class StudentViewModel(private val dao: SiswaDao) : ViewModel() {

    val siswaList = dao.getAllSiswa()
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(),
            initialValue = emptyList()
        )

    fun tambahSiswa(nama: String, email: String) {
        viewModelScope.launch {
            dao.insertSiswa(Siswa(nama = nama, email = email))
        }
    }

    fun hapusSiswa(siswa: Siswa) {
        viewModelScope.launch { dao.deleteSiswa(siswa) }
    }

    fun editSiswa(siswa: Siswa) {
        viewModelScope.launch { dao.updateSiswa(siswa) }
    }
}
```

### UI Form Input

```kt
@Composable
fun FormInput(
    nama: String,
    email: String,
    onNamaChange: (String) -> Unit,
    onEmailChange: (String) -> Unit,
    onTambahClick: () -> Unit
) {
    Column {
        TextField(
            value = nama,
            onValueChange = onNamaChange,
            label = { Text("Nama") },
            modifier = Modifier.fillMaxWidth()
        )
        Spacer(modifier = Modifier.height(12.dp))
        TextField(
            value = email,
            onValueChange = onEmailChange,
            label = { Text("Email") },
            modifier = Modifier.fillMaxWidth()
        )
        Spacer(modifier = Modifier.height(16.dp))
        Button(onClick = onTambahClick, modifier = Modifier.fillMaxWidth()) {
            Text("Tambah Siswa")
        }
    }
}
```

### UI Student Item

```kt
@Composable
fun StudentItem(
    siswa: Siswa,
    onDelete: () -> Unit,
    onEdit: () -> Unit
) {
    Card(
        modifier = Modifier.fillMaxWidth().padding(vertical = 6.dp),
        shape = RoundedCornerShape(20.dp)
    ) {
        Row(
            modifier = Modifier.fillMaxWidth().padding(16.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Box(
                modifier = Modifier.size(50.dp).clip(CircleShape).background(Color(0xFFDCC8FF)),
                contentAlignment = Alignment.Center
            ) {
                Text(text = siswa.nama.take(1), fontSize = 20.sp)
            }
            Spacer(modifier = Modifier.width(12.dp))
            Column(modifier = Modifier.weight(1f)) {
                Text(text = siswa.nama, style = MaterialTheme.typography.titleMedium)
                Text(text = siswa.email, style = MaterialTheme.typography.bodyMedium)
            }
            IconButton(onClick = onEdit) {
                Icon(Icons.Default.Edit, contentDescription = "Edit")
            }
            IconButton(onClick = onDelete) {
                Icon(Icons.Default.Delete, contentDescription = "Delete")
            }
        }
    }
}
```

### UI Main Screen

```kt
@Composable
fun MainScreen(viewModel: StudentViewModel) {
    var nama by remember { mutableStateOf("") }
    var email by remember { mutableStateOf("") }
    val siswaList by viewModel.siswaList.collectAsState()

    Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
        Text(text = "Registrasi Siswa", style = MaterialTheme.typography.headlineMedium)
        Text(text = "Kelola data siswa", style = MaterialTheme.typography.bodyLarge)
        Spacer(modifier = Modifier.height(20.dp))
        FormInput(
            nama = nama, email = email,
            onNamaChange = { nama = it },
            onEmailChange = { email = it },
            onTambahClick = {
                if (nama.isBlank()) return@FormInput
                if (email.isBlank()) return@FormInput
                if (!email.contains("@")) return@FormInput
                viewModel.tambahSiswa(nama, email)
                nama = ""; email = ""
            }
        )
        Spacer(modifier = Modifier.height(20.dp))
        if (siswaList.isEmpty()) Text(text = "Belum ada data siswa")
        LazyColumn {
            items(siswaList) { siswa ->
                StudentItem(
                    siswa = siswa,
                    onDelete = { viewModel.hapusSiswa(siswa) },
                    onEdit = { viewModel.editSiswa(siswa.copy(nama = siswa.nama + " Updated")) }
                )
            }
        }
    }
}
```

## Penjelasan Program

### Arsitektur MVVM

Aplikasi ini mengikuti pola arsitektur **MVVM (Model-View-ViewModel)** yang memisahkan tanggung jawab setiap lapisan:

- **Model**: Lapisan data yang terdiri dari `Entity` (`Siswa`), `DAO` (`SiswaDao`), `Database` (`AppDatabase`). Bertanggung jawab mengelola data dari Room Database.
- **View**: Lapisan UI yang dibuat dengan Jetpack Compose (`MainScreen`, `FormInput`, `StudentItem`). Hanya menampilkan data dan meneruskan aksi pengguna ke ViewModel.
- **ViewModel**: Jembatan antara View dan Model (`StudentViewModel`). Menyimpan state daftar siswa sebagai `StateFlow` dan menjalankan operasi CRUD menggunakan coroutine.

Alur kerja MVVM pada aplikasi ini:
```
User input data & klik Tambah Siswa
        ↓
Compose UI (MainScreen → FormInput)
        ↓
ViewModel.tambahSiswa()
        ↓
DAO.insertSiswa()
        ↓
Room Database (SQLite)
        ↓
Flow<List<Siswa>> emit data terbaru
        ↓
ViewModel siswaList (StateFlow) update
        ↓
Compose UI recompose (LazyColumn refresh)
```

### Room Database

- `@Entity`: Anotasi yang menandai sebuah data class sebagai tabel dalam database SQLite. Setiap field menjadi kolom tabel.
- `@PrimaryKey(autoGenerate = true)`: Menandai field sebagai primary key yang nilainya otomatis bertambah setiap ada data baru.
- `@Dao`: Anotasi yang menandai interface sebagai Data Access Object, tempat mendefinisikan operasi database.
- `@Insert`, `@Update`, `@Delete`: Anotasi untuk operasi CRUD. Room otomatis menghasilkan query SQL-nya.
- `@Query`: Anotasi untuk menjalankan query SQL kustom. Digunakan untuk mengambil semua data siswa terurut dari terbaru.
- `@Database`: Anotasi pada abstract class yang merupakan entry point utama Room Database.
- `@Volatile`: Memastikan nilai variabel `INSTANCE` selalu dibaca dari memori utama, bukan cache thread, sehingga aman diakses oleh banyak thread.
- `synchronized(this)`: Memastikan hanya satu thread yang bisa membuat instance database di saat yang sama (thread-safe singleton).

### Kotlin Coroutines & Flow

- `suspend fun`: Fungsi yang bisa dijeda (di-suspend) tanpa memblokir thread. Digunakan pada operasi insert, update, dan delete di DAO.
- `Flow<List<Siswa>>`: Stream data reaktif dari Room yang otomatis memancarkan nilai terbaru setiap kali data di database berubah.
- `stateIn()`: Mengubah `Flow` menjadi `StateFlow` yang menyimpan state terakhir dan bisa diobservasi oleh UI.
- `SharingStarted.WhileSubscribed()`: Mengaktifkan pengumpulan Flow hanya saat ada subscriber (UI aktif), menghemat resource.
- `viewModelScope.launch`: Membuat coroutine yang terikat dengan lifecycle ViewModel. Coroutine otomatis dibatalkan saat ViewModel dihancurkan.

### Jetpack Compose

- `@Composable`: Anotasi yang menandai sebuah fungsi sebagai fungsi UI Compose.
- `remember { mutableStateOf("") }`: Membuat state lokal yang diingat Compose antar recomposition. Perubahan nilai memicu recomposition UI.
- `collectAsState()`: Mengubah `StateFlow` dari ViewModel menjadi Compose State sehingga UI otomatis recompose saat data berubah.
- `LazyColumn`: Komponen scrollable list yang hanya me-render item yang terlihat di layar, efisien untuk daftar panjang.
- `by`: Delegasi properti Kotlin yang memungkinkan penggunaan state langsung (tanpa `.value`) sebagai pembaca dan penulis.