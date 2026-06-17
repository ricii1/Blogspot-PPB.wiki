Nama : Junathan Richie

NRP : 5025231019

# Aplikasi Tea House Membership dengan MVVM + Room + Retrofit + Jetpack Compose

Aplikasi Android untuk sistem membership kedai teh. Pengguna dapat mendaftar, login, memesan menu makanan dan minuman, memantau status pesanan secara real-time, dan melihat riwayat transaksi beserta poin membership. Dibangun menggunakan arsitektur MVVM, Room sebagai database lokal, Retrofit untuk komunikasi ke REST API, dan Jetpack Compose untuk antarmuka pengguna.

## Repositori

| Bagian | Link |
|--------|------|
| Mobile App (Android) | https://github.com/faithmry/tea-house-membership-app |
| Backend API (FastAPI) | https://github.com/faithmry/tea-house-backend-api |

## Struktur Folder

```
com.example.teahousemembershipapp
├── data/
│   ├── local/
│   │   ├── AppDatabase.kt
│   │   ├── MemberDao.kt
│   │   └── SessionManager.kt
│   ├── model/
│   │   ├── Member.kt
│   │   ├── MenuItem.kt
│   │   ├── Order.kt
│   │   └── Transaction.kt
│   ├── remote/
│   │   └── TeaHouseApiService.kt
│   └── repository/
│       └── MemberRepository.kt
├── ui/
│   ├── screens/
│   │   ├── HomeScreen.kt
│   │   ├── LoginScreen.kt
│   │   ├── RegisterScreen.kt
│   │   ├── HistoryScreen.kt
│   │   ├── AccountScreen.kt
│   │   └── OrderStatusScreen.kt
│   ├── theme/
│   │   ├── Color.kt
│   │   ├── Theme.kt
│   │   └── Type.kt
│   ├── MemberViewModel.kt
│   └── OrderViewModel.kt
└── MainActivity.kt
```

## Kode Program

### Data Model

```kt
// Dual-use: Room @Entity sekaligus @Serializable untuk Retrofit
@Serializable
@Entity(tableName = "members")
data class Member(
    @PrimaryKey val id: String,
    val name: String,
    val email: String,
    val phone: String,
    val points: Int = 0,
    val tier: String = "Bronze", // Bronze, Silver, Gold, Platinum
    val profilePictureUrl: String? = null,
    val lastSync: Long = System.currentTimeMillis()
)

@Serializable
@Entity(tableName = "transactions")
data class Transaction(
    @PrimaryKey val id: String,
    val memberId: String,
    val amount: Double,
    val pointsEarned: Int,
    val date: String,
    val type: String = "PURCHASE",
    @SerialName("orderId") val orderId: String? = null
)

@Serializable
data class MenuItem(
    val id: String,
    val name: String,
    val description: String = "",
    val price: Double,
    val category: String = "Minuman",
    @SerialName("imageUrl") val imageUrl: String? = null,
    @SerialName("isAvailable") val isAvailable: Boolean = true
)

@Serializable
data class Order(
    val id: String = "",
    @SerialName("memberId") val memberId: String,
    @SerialName("totalAmount") val totalAmount: Double,
    val status: String = "PENDING",
    @SerialName("createdAt") val createdAt: String = "",
    val items: List<OrderItem> = emptyList()
)
```

### API Service & Retrofit Client

```kt
interface TeaHouseApiService {

    @POST("register")
    suspend fun register(@Body request: RegisterRequest): AuthResponse

    @POST("login")
    suspend fun login(@Body request: LoginRequest): AuthResponse

    @GET("members/{id}")
    suspend fun getMember(
        @Header("Authorization") token: String,
        @Path("id") id: String
    ): Member

    @GET("members/{id}/transactions")
    suspend fun getTransactions(
        @Header("Authorization") token: String,
        @Path("id") id: String
    ): List<Transaction>

    @GET("menu")
    suspend fun getMenu(): List<MenuItem>

    @POST("orders")
    suspend fun createOrder(
        @Header("Authorization") token: String,
        @Body request: CreateOrderRequest
    ): Order

    @GET("orders/{id}")
    suspend fun getOrder(
        @Header("Authorization") token: String,
        @Path("id") id: String
    ): Order

    @PATCH("orders/{id}/status")
    suspend fun updateOrderStatus(
        @Header("Authorization") token: String,
        @Path("id") id: String,
        @Body request: UpdateOrderStatusRequest
    ): Order
}

// Dikonfigurasi di MainActivity.kt
val retrofit = Retrofit.Builder()
    .baseUrl("http://10.28.85.201:8080/")
    .client(okHttpClient)
    .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
    .build()
```

### Room Database & DAO

```kt
@Database(entities = [Member::class, Transaction::class], version = 2, exportSchema = false)
abstract class AppDatabase : RoomDatabase() {
    abstract fun memberDao(): MemberDao
}

@Dao
interface MemberDao {

    @Query("SELECT * FROM members WHERE id = :memberId")
    fun getMemberById(memberId: String): Flow<Member?>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertMember(member: Member)

    @Query("SELECT * FROM transactions WHERE memberId = :memberId ORDER BY date DESC")
    fun getTransactionsForMember(memberId: String): Flow<List<Transaction>>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertTransaction(transaction: Transaction)

    @Query("DELETE FROM members")
    suspend fun clearAllMembers()
}
```

### Session Manager (DataStore)

```kt
class SessionManager(private val context: Context) {

    val memberId: Flow<String?> = context.dataStore.data.map { it[KEY_MEMBER_ID] }
    val authToken: Flow<String?> = context.dataStore.data.map { it[KEY_AUTH_TOKEN] }

    // true hanya jika belum pernah register
    val isFirstLaunch: Flow<Boolean> = context.dataStore.data.map {
        it[KEY_IS_FIRST_LAUNCH] == null
    }

    suspend fun saveSession(memberId: String, token: String) {
        context.dataStore.edit { prefs ->
            prefs[KEY_MEMBER_ID] = memberId
            prefs[KEY_AUTH_TOKEN] = token
            prefs[KEY_IS_FIRST_LAUNCH] = "false"
        }
    }

    suspend fun clearSession() {
        context.dataStore.edit { prefs ->
            prefs.remove(KEY_MEMBER_ID)
            prefs.remove(KEY_AUTH_TOKEN)
        }
    }
}
```

### Repository

```kt
class MemberRepository(
    private val memberDao: MemberDao,
    private val apiService: TeaHouseApiService,
    private val sessionManager: SessionManager
) {
    private val _sessionExpiredEvent = MutableSharedFlow<Unit>(extraBufferCapacity = 1)
    val sessionExpiredEvent: SharedFlow<Unit> = _sessionExpiredEvent.asSharedFlow()

    private suspend fun <T> authenticatedCall(block: suspend () -> T): T {
        return try {
            block()
        } catch (e: HttpException) {
            if (e.code() == 401) {
                sessionManager.clearSession()
                memberDao.clearAllMembers()
                _sessionExpiredEvent.emit(Unit)
            }
            throw e
        }
    }

    suspend fun login(phone: String, password: String): String {
        val response = apiService.login(LoginRequest(phone, password))
        sessionManager.saveSession(response.memberId, response.token)
        memberDao.insertMember(response.member)
        return response.memberId
    }

    // Membaca hanya dari Room — UI tidak perlu tunggu network
    fun getMemberProfile(memberId: String): Flow<Member?> =
        memberDao.getMemberById(memberId)

    // Sync eksplisit: ambil data terbaru dari API -> simpan ke Room
    suspend fun syncMemberData(memberId: String) = authenticatedCall {
        val token = bearerToken()
        val remoteMember = apiService.getMember(token, memberId)
        memberDao.insertMember(remoteMember)
        val transactions = apiService.getTransactions(token, memberId)
        transactions.forEach { memberDao.insertTransaction(it) }
    }

    suspend fun submitOrder(memberId: String, items: List<OrderItemRequest>): Order =
        authenticatedCall { apiService.createOrder(bearerToken(), CreateOrderRequest(memberId, items)) }

    suspend fun cancelOrder(orderId: String): Order =
        authenticatedCall {
            apiService.updateOrderStatus(bearerToken(), orderId, UpdateOrderStatusRequest("CANCELLED"))
        }
}
```

### MemberViewModel

```kt
@OptIn(ExperimentalCoroutinesApi::class)
class MemberViewModel(private val repository: MemberRepository) : ViewModel() {

    private val _currentMemberId = MutableStateFlow<String?>(null)

    val isFirstLaunch: StateFlow<Boolean?> = repository.isFirstLaunch
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), null)

    val savedMemberId: StateFlow<String?> = repository.savedMemberId
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), null)

    val sessionExpiredEvent: SharedFlow<Unit> = repository.sessionExpiredEvent

    val memberProfile: StateFlow<Member?> = _currentMemberId
        .filterNotNull()
        .flatMapLatest { repository.getMemberProfile(it) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), null)

    val transactionHistory: StateFlow<List<Transaction>> = _currentMemberId
        .filterNotNull()
        .flatMapLatest { repository.getHistory(it) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), emptyList())

    fun login(phone: String, password: String) {
        viewModelScope.launch {
            try {
                val memberId = repository.login(phone, password)
                _currentMemberId.value = memberId
            } catch (e: HttpException) {
                _error.value = when (e.code()) {
                    401 -> "Nomor HP belum terdaftar atau password salah."
                    else -> "Login gagal, coba lagi."
                }
            }
        }
    }

    fun logout() {
        viewModelScope.launch {
            repository.logout()
            _currentMemberId.value = null
        }
    }
}
```

### OrderViewModel

```kt
class OrderViewModel(private val repository: MemberRepository) : ViewModel() {

    private val _cart = MutableStateFlow<Map<String, Int>>(emptyMap())
    val cart: StateFlow<Map<String, Int>> = _cart.asStateFlow()

    private val _activeOrder = MutableStateFlow<Order?>(null)
    val activeOrder: StateFlow<Order?> = _activeOrder.asStateFlow()

    private var pollingJob: Job? = null

    fun submitOrder(memberId: String) {
        val items = _cart.value.map { (id, qty) -> OrderItemRequest(id, qty) }
        viewModelScope.launch {
            try {
                val order = repository.submitOrder(memberId, items)
                _activeOrder.value = order
                clearCart()
                startPolling(order.id)
            } catch (e: Exception) {
                _orderError.value = "Pesanan Gagal: ${e.localizedMessage}"
            }
        }
    }

    private fun startPolling(orderId: String) {
        pollingJob = viewModelScope.launch {
            while (true) {
                delay(3_000)
                val order = repository.pollOrder(orderId)
                _activeOrder.value = order
                if (order.status == "RECEIVED") break
            }
        }
    }

    fun cancelOrder(onCancelled: () -> Unit) {
        val orderId = _activeOrder.value?.id ?: return
        viewModelScope.launch {
            repository.cancelOrder(orderId)
            clearActiveOrder()
            onCancelled()
        }
    }
}
```

### Home Screen

```kt
@OptIn(ExperimentalMaterial3Api::class, ExperimentalFoundationApi::class)
@Composable
fun HomeScreen(
    viewModel: MemberViewModel,
    orderViewModel: OrderViewModel,
    onOrderSubmitted: (orderId: String) -> Unit
) {
    val member by viewModel.memberProfile.collectAsState()
    val menuItems by orderViewModel.menuItems.collectAsState()
    val cart by orderViewModel.cart.collectAsState()

    val listState = rememberLazyListState()
    val coroutineScope = rememberCoroutineScope()

    val drinkRows = menuItems.filter { it.category == "Minuman" }.chunked(2)
    val foodRows  = menuItems.filter { it.category == "Makanan" }.chunked(2)

    Scaffold(
        bottomBar = {
            // Keranjang muncul hanya saat ada item dipilih
            if (totalItems > 0) {
                Surface(shadowElevation = 8.dp) {
                    Button(onClick = { orderViewModel.submitOrder(member!!.id) }) {
                        Text("Pesan Sekarang")
                    }
                }
            }
        }
    ) { innerPadding ->
        LazyColumn(state = listState) {
            item { MembershipCard(member) }

            stickyHeader {
                // Tab Minuman / Makanan — tetap terlihat saat scroll
                CategoryTabsRow(
                    onMinumanClick = { coroutineScope.launch { listState.animateScrollToItem(minumanIndex) } },
                    onMakananClick = { coroutineScope.launch { listState.animateScrollToItem(makananIndex) } }
                )
            }

            item { Text("Minuman") }
            items(drinkRows) { row -> MenuItemRow(row, cart, orderViewModel) }

            item { Text("Makanan") }
            items(foodRows) { row -> MenuItemRow(row, cart, orderViewModel) }
        }
    }
}
```

### Navigasi (Bottom Navigation + NavHost)

```kt
val navBackStackEntry by navController.currentBackStackEntryAsState()
val currentRoute = navBackStackEntry?.destination?.route

Scaffold(
    bottomBar = {
        if (currentRoute in listOf("home", "history", "account")) {
            NavigationBar {
                NavigationBarItem(
                    selected = currentRoute == "home",
                    onClick = { navController.navigate("home") { launchSingleTop = true } },
                    icon = { Icon(Icons.Default.Home, null) },
                    label = { Text("Menu") }
                )
                NavigationBarItem(
                    selected = currentRoute == "history",
                    onClick = { navController.navigate("history") { launchSingleTop = true } },
                    icon = { Icon(Icons.Default.DateRange, null) },
                    label = { Text("Riwayat") }
                )
                NavigationBarItem(
                    selected = currentRoute == "account",
                    onClick = { navController.navigate("account") { launchSingleTop = true } },
                    icon = { Icon(Icons.Default.AccountCircle, null) },
                    label = { Text("Akun") }
                )
            }
        }
    }
) { innerPadding ->
    NavHost(navController = navController, startDestination = startDestination) {
        composable("register") { RegisterScreen(...) }
        composable("login")    { LoginScreen(...) }
        composable("home")     { HomeScreen(...) }
        composable("history")  { HistoryScreen(...) }
        composable("account")  { AccountScreen(...) }
        composable("order_status/{orderId}") { OrderStatusScreen(...) }
    }
}
```

## Penjelasan Program

### Arsitektur MVVM

Aplikasi ini menggunakan **MVVM (Model-View-ViewModel)** dengan pola Repository sebagai lapisan tambahan untuk memisahkan sumber data.

- **Model**: Terdiri dari data class (`Member`, `Transaction`, `MenuItem`, `Order`), lapisan akses data lokal (`MemberDao`, `AppDatabase`, `SessionManager`), dan lapisan jaringan (`TeaHouseApiService`, `MemberRepository`). `MemberRepository` adalah satu-satunya titik akses data — ViewModel tidak pernah menyentuh DAO atau API secara langsung.
- **View**: Seluruh UI dibangun dengan Jetpack Compose. Setiap screen menerima ViewModel sebagai parameter dan hanya menampilkan data dari `StateFlow`, serta meneruskan aksi pengguna (klik, input) ke ViewModel.
- **ViewModel**: `MemberViewModel` mengelola state profil, riwayat transaksi, autentikasi, dan sesi. `OrderViewModel` mengelola keranjang belanja, pengiriman pesanan, dan polling status pesanan.

Alur kerja MVVM pada aplikasi ini:

1. App dibuka -> `SessionManager` membaca DataStore
2. Jika sudah pernah login -> `MemberViewModel.restoreSession(memberId)` dipanggil
3. `_currentMemberId` diisi -> `memberProfile` Flow aktif membaca Room
4. UI menampilkan data dari cache Room secara instan
5. Repository memanggil `syncMemberData()` -> ambil data terbaru dari API -> simpan ke Room
6. Flow di Room berubah -> `memberProfile` StateFlow emit -> UI recompose otomatis
7. Pengguna memilih menu -> `OrderViewModel.addToCart()` mengupdate `_cart` StateFlow
8. Pengguna tekan "Pesan Sekarang" -> `submitOrder()` -> `POST /orders` ke API
9. Polling dimulai setiap 3 detik -> `GET /orders/{id}` -> update `_activeOrder`
10. Status `RECEIVED` -> `syncMemberData()` -> poin & tier diperbarui di Room -> UI update

### Room Database (Offline-First)

- `@Entity`: Anotasi Room yang menjadikan data class sebagai tabel database. `Member` dan `Transaction` sekaligus merupakan `@Serializable` untuk Retrofit — satu model digunakan di dua lapisan.
- `@Dao` (Data Access Object): Interface yang mendefinisikan query database. Fungsi bertype `Flow<T>` untuk query baca agar Room otomatis memancarkan nilai baru saat data berubah, dan `suspend fun` untuk operasi tulis.
- `OnConflictStrategy.REPLACE`: Saat insert member atau transaksi yang sudah ada (berdasarkan primary key), data lama diganti dengan data baru — digunakan untuk update cache setelah sync API.
- `getMemberProfile()` di Repository **hanya membaca dari Room**, bukan dari API. Ini disengaja agar UI tidak terhambat oleh kondisi jaringan. API diakses secara terpisah melalui `syncMemberData()`.

### SessionManager (DataStore Preferences)

- `DataStore<Preferences>` digunakan sebagai pengganti SharedPreferences untuk menyimpan `memberId`, `authToken`, dan `isFirstLaunch` secara asinkron dan type-safe.
- `isFirstLaunch` bernilai `true` hanya jika kunci `IS_FIRST_LAUNCH` belum pernah di-set di DataStore (artinya pengguna benar-benar baru). Saat register atau login berhasil, kunci ini di-set ke `"false"` dan tidak pernah dihapus saat logout — agar pengguna yang sudah pernah register diarahkan ke LoginScreen, bukan RegisterScreen.
- `authToken` hanya ada di DataStore selama sesi aktif. Saat logout atau token expired (401), token dihapus dan Room dibersihkan.

### Retrofit & Network Layer

- `interface TeaHouseApiService`: Mendefinisikan semua endpoint REST API menggunakan anotasi Retrofit (`@GET`, `@POST`, `@PATCH`). Setiap fungsi bersifat `suspend` agar dapat dijalankan dalam coroutine.
- `@Header("Authorization")`: Token Bearer disertakan di setiap request yang memerlukan autentikasi. Token diambil dari `SessionManager` melalui `bearerToken()` di Repository.
- `kotlinx.serialization` digunakan sebagai converter, sehingga `@SerialName` digunakan untuk memetakan nama field JSON ke nama property Kotlin yang berbeda (contoh: `"orderId"` dari API -> `orderId` di `Transaction`).
- `authenticatedCall { }`: Wrapper di Repository yang menangkap `HttpException` dengan kode 401 — sesi langsung dihapus dan event `sessionExpiredEvent` dipancarkan ke UI untuk navigasi paksa ke LoginScreen.

### Kotlin Coroutines & Flow

- `MutableStateFlow<T>`: Digunakan di ViewModel untuk menyimpan state UI yang dapat diobservasi. Memancarkan nilai terbaru ke semua kolektor aktif saat state berubah.
- `flatMapLatest { }`: Digunakan di `MemberViewModel` untuk mengubah `_currentMemberId` Flow menjadi `memberProfile` dan `transactionHistory`. Saat `memberId` berubah (misalnya login akun lain), flow lama otomatis dibatalkan dan flow baru dari Room aktif.
- `stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), ...)`: Mengonversi Flow biasa menjadi `StateFlow` yang terikat pada lifecycle ViewModel. Flow berhenti mengumpulkan data 5 detik setelah tidak ada subscriber (hemat resource saat app di background).
- `SharedFlow` untuk `sessionExpiredEvent`: Digunakan sebagai one-shot event (bukan state) — dipancarkan sekali saat token expired, dikonsumsi oleh UI untuk navigasi ke LoginScreen.
- Polling pesanan menggunakan `while(true) { delay(3000); ... }` dalam `viewModelScope.launch` — otomatis dibatalkan saat `pollingJob?.cancel()` dipanggil atau ViewModel dihancurkan.

### Jetpack Compose

- `collectAsState()`: Mengubah `StateFlow` dari ViewModel menjadi Compose State sehingga UI otomatis recompose saat data berubah.
- `LazyColumn` + `stickyHeader { }`: Digunakan di HomeScreen untuk tab kategori "Minuman" / "Makanan" yang tetap terlihat di atas layar saat pengguna scroll ke bawah.
- `rememberLazyListState()` + `animateScrollToItem()`: Memungkinkan scroll otomatis ke posisi tertentu dalam LazyColumn saat tab kategori ditekan.
- `rememberCoroutineScope()`: Membuat CoroutineScope yang terikat pada lifecycle Composable — digunakan untuk memanggil `animateScrollToItem()` (fungsi suspend) dari dalam event handler klik.
- `NavigationBar` + `NavigationBarItem`: Komponen Material 3 untuk bottom navigation bar. Visibilitas dikendalikan oleh `currentRoute` dari `navController.currentBackStackEntryAsState()`.

### Navigasi (Navigation Compose)

- `rememberNavController()`: Membuat instance `NavController` yang mengatur perpindahan antar layar.
- `startDestination` ditentukan secara dinamis: `"register"` jika pertama kali buka app, `"home"` jika sudah ada sesi tersimpan, `"login"` jika pernah register tapi belum login.
- `launchSingleTop = true`: Mencegah duplikasi layar di back stack saat tab bottom navigation ditekan berkali-kali pada layar yang sama.
- `popUpTo("home") { inclusive = false }`: Memastikan back stack tidak menumpuk saat berpindah antar tab — back stack selalu dibersihkan kembali ke "home" sebelum navigate ke tujuan baru.
- `composable("order_status/{orderId}")`: Argumen `orderId` diteruskan lewat route string dan diambil di dalam composable melalui `navBackStackEntry.arguments`.

## Simulasi Tampilan

| Layar | Kondisi | Output |
|-------|---------|--------|
| Register | Pertama kali buka app | Form nama, email, nomor HP, password |
| Login | Sudah pernah register / logout | Form nomor HP dan password dengan validasi |
| Home — Loading | Menu sedang diambil dari API | `CircularProgressIndicator` di area menu |
| Home — Berhasil | Menu berhasil dimuat | `MembershipCard` + tab "Minuman"/"Makanan" + grid 2 kolom |
| Home — Keranjang | Ada item dipilih | Bottom bar muncul menampilkan jumlah item, total harga, tombol "Pesan Sekarang" |
| Order Status — PENDING | Pesanan baru dikirim | Status "Menunggu konfirmasi", tombol "Batalkan Pesanan" |
| Order Status — PROCESSING | Pesanan sedang dibuat | Status "Sedang diproses", polling berjalan tiap 3 detik |
| Order Status — RECEIVED | Pesanan selesai | Status "Pesanan Selesai", poin diperbarui, tombol "Lihat Poin" |
| Riwayat | Ada transaksi | Daftar transaksi dengan poin; tap item -> popup detail pesanan (menu apa saja) |
| Akun | Sudah login | Avatar, nama, tier badge berwarna, info email/HP/poin, tombol "Keluar" |
| Session Expired | Token 401 dari server | Navigasi paksa ke LoginScreen dengan pesan "Sesi berakhir" |
