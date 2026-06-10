Nama : Junathan Richie

NRP : 5025231019

# Aplikasi News App MVVM + RestAPI
<img width="720" height="1600" alt="WhatsApp Image 2026-06-10 at 09 43 39 (1)" src="https://github.com/user-attachments/assets/0696c475-60e6-4c06-a4db-525d1ed701d4" />
<img width="720" height="1600" alt="WhatsApp Image 2026-06-10 at 09 43 39" src="https://github.com/user-attachments/assets/66a0adcf-6373-439e-a378-7a57f975c426" />

Aplikasi Android untuk menampilkan berita terkini (top headlines) dan detail berita menggunakan arsitektur MVVM, Retrofit untuk koneksi ke NewsAPI, dan Jetpack Compose Navigation. Kode full di link berikut https://github.com/ricii1/Blogspot-PPB/tree/main/NewsApp 

## Struktur Folder

```
com.newsapp
├── data/
│   ├── api/
│   │   ├── ApiService.kt
│   │   └── RetrofitClient.kt
│   ├── model/
│   │   ├── Article.kt
│   │   └── NewsResponse.kt
│   └── repository/
│       └── NewsRepository.kt
├── ui/
│   ├── screens/
│   │   ├── HomeScreen.kt
│   │   └── DetailScreen.kt
│   ├── components/
│   │   └── NewsCard.kt
│   └── theme/
│       ├── Color.kt
│       ├── Theme.kt
│       └── Type.kt
├── viewmodel/
│   ├── NewsViewModel.kt
│   └── NewsUiState.kt
├── navigation/
│   └── NavGraph.kt
└── MainActivity.kt
```

## Kode Program

### Data Model

```kt
data class Article(
    val title: String,
    val description: String?,
    val content: String?,
    val author: String?,
    val urlToImage: String?,
    val publishedAt: String
)

data class NewsResponse(
    val status: String,
    val totalResults: Int,
    val articles: List<Article>
)
```

### API Service & Retrofit Client

```kt
interface ApiService {

    @GET("top-headlines")
    suspend fun getTopHeadlines(
        @Query("country")
        country: String = "us",

        @Query("apiKey")
        apiKey: String
    ): NewsResponse
}

object RetrofitClient {

    private const val BASE_URL = "https://newsapi.org/v2/"

    val apiService: ApiService by lazy {
        Retrofit.Builder()
            .baseUrl(BASE_URL)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(ApiService::class.java)
    }
}
```

### Repository

```kt
class NewsRepository {

    suspend fun getNews() =
        RetrofitClient.apiService
            .getTopHeadlines(
                apiKey = "YOUR_API_KEY"
            )
}
```

### UI State

```kt
sealed class NewsUiState {
    object Loading : NewsUiState()

    data class Success(
        val articles: List<Article>
    ) : NewsUiState()

    data class Error(
        val message: String
    ) : NewsUiState()
}
```

### ViewModel

```kt
class NewsViewModel : ViewModel() {

    private val repository = NewsRepository()

    private val _uiState =
        MutableStateFlow<NewsUiState>(NewsUiState.Loading)
    val uiState = _uiState.asStateFlow()

    private val _selectedArticle =
        MutableStateFlow<Article?>(null)
    val selectedArticle = _selectedArticle.asStateFlow()

    init {
        loadNews()
    }

    fun loadNews() {
        viewModelScope.launch {
            try {
                _uiState.value = NewsUiState.Loading
                val response = repository.getNews()
                _uiState.value = NewsUiState.Success(response.articles)
            } catch (e: Exception) {
                _uiState.value = NewsUiState.Error(e.message ?: "Unknown Error")
            }
        }
    }

    fun selectArticle(article: Article) {
        _selectedArticle.value = article
    }
}
```

### UI Komponen NewsCard

```kt
@Composable
fun NewsCard(
    article: Article,
    onClick: () -> Unit
) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .padding(8.dp)
            .clickable { onClick() }
    ) {
        Column {
            AsyncImage(
                model = article.urlToImage,
                contentDescription = null,
                modifier = Modifier
                    .fillMaxWidth()
                    .height(200.dp)
            )

            Text(
                text = article.title,
                style = MaterialTheme.typography.titleMedium,
                modifier = Modifier.padding(12.dp)
            )
        }
    }
}
```

### Home Screen

```kt
@Composable
fun HomeScreen(
    viewModel: NewsViewModel,
    onDetailClick: (Article) -> Unit
) {
    val state by viewModel.uiState.collectAsState()

    when (state) {
        is NewsUiState.Loading -> {
            Box(
                modifier = Modifier.fillMaxSize(),
                contentAlignment = Alignment.Center
            ) {
                CircularProgressIndicator()
            }
        }

        is NewsUiState.Success -> {
            val articles = (state as NewsUiState.Success).articles

            LazyColumn {
                items(articles) { article ->
                    NewsCard(article = article) {
                        onDetailClick(article)
                    }
                }
            }
        }

        is NewsUiState.Error -> {
            val error = state as NewsUiState.Error

            Column(horizontalAlignment = Alignment.CenterHorizontally) {
                Text(error.message)

                Button(onClick = { viewModel.loadNews() }) {
                    Text("Retry")
                }
            }
        }
    }
}
```

### Detail Screen

```kt
@Composable
fun DetailScreen(article: Article) {
    Column {
        AsyncImage(
            model = article.urlToImage,
            contentDescription = null,
            modifier = Modifier
                .fillMaxWidth()
                .height(250.dp)
        )

        Text(
            article.title,
            style = MaterialTheme.typography.headlineSmall,
            modifier = Modifier.padding(16.dp)
        )

        Text(article.description ?: "", modifier = Modifier.padding(16.dp))
        Text(article.content ?: "", modifier = Modifier.padding(16.dp))
    }
}
```

### Navigasi

```kt
@Composable
fun AppNavGraph() {
    val navController: NavHostController = rememberNavController()
    val viewModel = viewModel<NewsViewModel>()

    NavHost(
        navController = navController,
        startDestination = "home"
    ) {
        composable("home") {
            HomeScreen(viewModel = viewModel) { article ->
                viewModel.selectArticle(article)
                navController.navigate("detail")
            }
        }

        composable("detail") {
            val selectedArticle by viewModel.selectedArticle.collectAsState()

            selectedArticle?.let { article ->
                DetailScreen(article = article)
            }
        }
    }
}
```

## Penjelasan Program

### Arsitektur MVVM

Aplikasi ini mengikuti pola arsitektur **MVVM (Model-View-ViewModel)** yang memisahkan tanggung jawab setiap lapisan:

- **Model**: Lapisan data yang terdiri dari `Article`, `NewsResponse` (data class), `ApiService` & `RetrofitClient` (koneksi ke NewsAPI), dan `NewsRepository` (sumber data tunggal untuk ViewModel).
- **View**: Lapisan UI yang dibuat dengan Jetpack Compose (`HomeScreen`, `DetailScreen`, `NewsCard`). Hanya menampilkan data sesuai state dan meneruskan aksi pengguna (klik kartu, retry) ke ViewModel.
- **ViewModel**: Jembatan antara View dan Model (`NewsViewModel`). Menyimpan state UI sebagai `StateFlow<NewsUiState>` dan menjalankan pengambilan data menggunakan coroutine.

Alur kerja MVVM pada aplikasi ini:

1. App dibuka
2. `NewsViewModel.init { loadNews() }` dipanggil
3. `NewsRepository.getNews()` dijalankan
4. `RetrofitClient` memanggil `ApiService.getTopHeadlines()`
5. Request dikirim ke NewsAPI (`https://newsapi.org/v2/top-headlines`)
6. Response diterima dan diubah menjadi `NewsResponse(articles)`
7. `_uiState.value = NewsUiState.Success(articles)`
8. `HomeScreen` recompose, `LazyColumn` menampilkan `NewsCard`
9. User klik `NewsCard`, `viewModel.selectArticle(article)` dipanggil
10. `navController.navigate("detail")`, `DetailScreen` menampilkan artikel

### Retrofit & Network Layer

- `interface ApiService`: Mendefinisikan endpoint API menggunakan anotasi Retrofit (`@GET`, `@Query`). Setiap fungsi bersifat `suspend` agar dapat dipanggil dari coroutine tanpa memblokir thread utama.
- `RetrofitClient`: Singleton (`object`) yang membangun instance Retrofit dengan `BASE_URL` NewsAPI dan `GsonConverterFactory` untuk mengubah JSON response menjadi data class Kotlin secara otomatis.
- `by lazy`: Memastikan instance `ApiService` hanya dibuat sekali, saat pertama kali diakses.

### Kotlin Coroutines & Flow

- `suspend fun getNews()`: Fungsi yang bisa dijeda tanpa memblokir thread, digunakan untuk request HTTP ke NewsAPI.
- `MutableStateFlow<NewsUiState>`: Menyimpan state UI saat ini (Loading/Success/Error) dan otomatis memancarkan nilai baru setiap kali state berubah.
- `asStateFlow()`: Mengekspos `MutableStateFlow` sebagai `StateFlow` read-only ke UI agar state tidak bisa diubah langsung dari luar ViewModel.
- `viewModelScope.launch`: Membuat coroutine yang terikat dengan lifecycle ViewModel, otomatis dibatalkan saat ViewModel dihancurkan.
- `try-catch`: Menangani kegagalan jaringan (misalnya tidak ada koneksi internet) dan mengubah state menjadi `NewsUiState.Error`.

### Jetpack Compose

- `@Composable`: Anotasi yang menandai sebuah fungsi sebagai fungsi UI Compose.
- `collectAsState()`: Mengubah `StateFlow` dari ViewModel menjadi Compose State sehingga UI otomatis recompose saat data berubah.
- `when (state)`: Menentukan tampilan berdasarkan `NewsUiState` — `CircularProgressIndicator` saat loading, `LazyColumn` berisi `NewsCard` saat sukses, atau pesan error dengan tombol "Retry" saat gagal.
- `LazyColumn` + `items()`: Menampilkan daftar berita secara efisien, hanya merender item yang terlihat di layar.
- `AsyncImage` (Coil): Memuat gambar dari URL (`urlToImage`) secara asinkron langsung di dalam Composable.

### Navigasi (Navigation Compose)

- `rememberNavController()`: Membuat dan mengingat `NavController` yang mengatur perpindahan antar layar.
- `viewModel<NewsViewModel>()`: Membuat instance `NewsViewModel` yang dibagikan (shared) antara `HomeScreen` dan `DetailScreen` melalui `AppNavGraph`.
- `NavHost` + `composable("home"/"detail")`: Mendefinisikan graf navigasi dengan dua tujuan, `home` sebagai layar awal.
- `selectArticle()`: Menyimpan artikel yang dipilih ke dalam `StateFlow` di ViewModel sebelum navigasi, sehingga `DetailScreen` dapat membaca artikel yang sama tanpa perlu serialisasi data lewat argumen navigasi.
