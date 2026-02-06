Tugas
Eksperimen 1: Persistence Test<br>
-Cookies: masih ada
-LocalStorage: masih ada
-SessionStorage: hilang 

Eksperimen 2: Tab Isolation<br>
-Berapa nilai counter di tab baru? 3
-Berapa nilai counter di tab lama? 5
Kesimpulan:
SessionStorage adalah tab-isolated

Eksperimen 3: Storage Size Comparison<br>
quota yang tersedia untuk:
    - Cookies: 4 KB
    - LocalStorage: 5-10 MB
    - SessionStorage: 5-10 MB

Eksperimen 4: Decision Quiz<br>
Decision Helper:<br>
Skenario 1: User Theme Preference<br>
LocalStorage<br>
Alasan: Karena preferensi tema harus tetap tersimpan walaupun browser ditutup.<br>
Skenario 2: Multi-step Form (Wizard)<br>
SessionStorage<br>
Alasan: Karena data form cukup tersimpan selama tab masih dibuka, dan boleh hilang saat tab ditutup.<br>
Skenario 3: Session Authentication Token<br>
Cookies (HttpOnly)<br>
Alasan: Karena token harus aman dari XSS dan cookie HttpOnly tidak bisa diakses JavaScript serta otomatis terkirim ke server.<br>                  
Skenario 4: Shopping Cart (tanpa login)<br>
LocalStorage<br>
Alasan: Karena cart harus tetap ada walaupun browser ditutup dan tidak perlu dikirim ke server.<br>

**Pertanyaan Refleksi**
1.Mengapa session token TIDAK boleh disimpan di LocalStorage?
Session token tidak boleh disimpan di LocalStorage karena LocalStorage bisa diakses oleh JavaScript. Jika terjadi XSS, token bisa dicuri dan akun pengguna bisa diambil alih.<br>
2.apa keuntungan SessionStorage untuk multi-step form dibanding LocalStorage?
SessionStorage lebih cocok untuk multi-step form karena datanya hanya tersimpan selama tab masih terbuka dan tidak bercampur dengan tab lain (tab-isolated). Jadi aman untuk data sementara.<br>
3.Jika kamu membuat aplikasi todo list offline-first, storage mana yang akan kamu gunakan dan mengapa?
Untuk aplikasi todo list offline-first, saya memilih LocalStorage karena datanya harus tetap tersimpan walaupun browser ditutup, sehingga todo tidak hilang.<br>

Bonus: Buat summary 1 paragraf tentang kapan menggunakan masing-masing storage type...<br>
-Cookies digunakan ketika data perlu ikut terkirim ke server pada setiap request (misalnya session ID) dan cocok untuk data kecil.<br>
-LocalStorage digunakan ketika ingin menyimpan data yang bersifat permanen di browser, tetap ada walaupun browser ditutup (misalnya preferensi user atau data todo sederhana).<br>
-SessionStorage digunakan untuk menyimpan data sementara yang hanya dibutuhkan selama tab masih terbuka dan tidak ingin bercampur dengan tab lain, seperti data multi-step form atau state sementara.<br>