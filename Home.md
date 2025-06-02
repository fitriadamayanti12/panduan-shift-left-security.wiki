# Panduan _Shift Left Security_

## Pengenalan Konsep _Shift-Left Security_

Smith (2001) memperkenalkan ide Shift-Left dengan tujuan agar pengujian perangkat lunak dilakukan sedini mungkin dan mencakup berbagai aspek, sehingga dapat meminimalkan kesalahan yang mungkin muncul dan menyebabkan masalah di tahap berikutnya. Carter (2017) mengembangkan konsep ini ke ranah keamanan dengan menekankan pentingnya memasukkan kesadaran keamanan sejak awal dalam proses pengembangan perangkat lunak, sehingga tercipta kolaborasi yang erat antara pengembang dan pakar keamanan. Menemukan masalah keamanan lebih awal juga mengurangi biaya dan tenaga yang dibutuhkan untuk perbaikan (McConnell 2004), serta meminimalkan dampak negatif bagi pengguna akhir.


## Definisi _Shift-Left Security_
Pendekatan keamanan yang diterapkan sejak tahap awal dalam siklus pengembangan memungkinkan organisasi untuk lebih cepat mengidentifikasi dan menangani berbagai masalah keamanan sebelum berkembang menjadi ancaman serius. Pola pikir yang proaktif dan preventif ini menjadikan keamanan sebagai bagian yang tidak terpisahkan dari proses pengembangan perangkat lunak, sehingga kolaborasi antara tim pengembang dan ahli keamanan dapat berjalan lebih efektif sejak awal. Melalui penerapan strategi ini, potensi kerentanan dan risiko keamanan dapat diminimalkan secara signifikan, sehingga menghasilkan aplikasi yang lebih kuat, aman, dan mampu bertahan menghadapi berbagai serangan siber.


## Potensi Kerentanan yang Mengancam Keamanan
Di organisasi besar, banyak potensi kerentanan yang mengancam keberlangsungan perusahaan. Selain aplikasi utama, pengembangan perangkat lunak sangat bergantung pada pustaka dan paket open source pihak ketiga yang juga berisiko mengandung celah keamanan. Jika tidak terdeteksi sejak awal, kelemahan ini dapat menyebar hingga tahap build dan deployment, membuka peluang serangan pada aplikasi dan lingkungan pengembangan. Menempatkan keamanan hanya di tahap pengujian akhir membiarkan kerentanan tetap ada sepanjang pipeline. Selain itu, tools pengembangan yang sudah tidak terpakai juga bisa menjadi titik lemah. Pendekatan shift left security membantu keamanan beradaptasi dengan model DevOps, mengelola risiko sejak awal, dan menjadikan keamanan bagian dari desain, sehingga mengurangi biaya dan kompleksitas perbaikan.


## Tujuan _Shift-Left Security_ dalam DevSecOps
Konsep DevSecOps lahir untuk menyelaraskan kecepatan pengembangan dengan manajemen risiko melalui kolaborasi lintas tim. Shift Left Security menjadi inti dari DevSecOps, mengintegrasikan keamanan sejak fase awal pengembangan. SAST (Static Application Security Testing) berperan di fase Development dan CI untuk memindai kode statis, mendeteksi kerentanan seperti hardcoded secrets atau logika autentikasi yang cacat. Di sisi lain, DAST (Dynamic Application Security Testing) menguji aplikasi yang berjalan di fase Testing dan CD untuk menemukan celah runtime seperti Cross-Site Scripting (XSS). Keduanya saling melengkapi dalam mencegah beban teknis (technical debt) dan memvalidasi keamanan dari perspektif penyerang nyata.


## _Lifecycle_ DevSecOps
![image](https://github.com/user-attachments/assets/af3ee399-6261-4b2d-82c1-6adc0bdcd959)