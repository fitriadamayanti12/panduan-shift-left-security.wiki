![Flowchart SAST](https://github.com/user-attachments/assets/ff88d59a-4aef-42de-97d2-09f11f5ab9f9)

## Pembuatan Repository dan Commit dan Push Code
Proses pengujian Static Application Security Testing (SAST) pada Gambar di atas diawali ketika pengembang melakukan commit atau push kode sumber aplikasi web (OWASP Juice Shop dan Blog App) ke repository GitHub. Aktivasi workflow GitHub Actions terjadi secara otomatis sebagai respons terhadap perubahan kode, merepresentasikan implementasi prinsip shift-left security yang memindahkan pengujian keamanan ke tahap paling awal siklus pengembangan. Mekanisme pemicu ini menjamin setiap modifikasi kode segera melalui pemeriksaan keamanan menyeluruh sebelum berpotensi masuk ke lingkungan produksi, sehingga membentuk lapisan pertahanan proaktif pertama dalam arsitektur keamanan.


## Pemindaian dengan Tiga SAST Tools
Tahap pemindaian melibatkan tiga alat SAST yang dijalankan secara paralel dan komplementer: CodeQL (analisis semantik kode bawaan GitHub), Trivy (pemindai khusus konfigurasi kontainer dan dependensi), serta Semgrep (pendeteksi pola kerentanan berbasis aturan kustom). CodeQL melakukan pemeriksaan mendalam untuk mengidentifikasi kerentanan logis seperti injection flaws atau broken access control, Trivy berfokus pada misconfiguration wadah Docker (khususnya relevan untuk Juice Shop), sementara Semgrep mendeteksi anti-patterns keamanan menggunakan ruleset yang dapat dikustomisasi. Ketiga alat tersebut menghasilkan deteksi yang memetakan setiap kerentanan beserta tingkat keparahannya.
Software Engineer kemudian melakukan analisis hasil pemindaian dan menjalankan remediasi bertahap pada source code. Proses ini mencakup modifikasi kode untuk menutup celah keamanan—seperti mengimplementasikan input sanitization, memperbaiki authentication logic, atau mengeliminasi hardcoded secrets. Siklus remediasi bersifat iteratif dan terverifikasi: setiap perbaikan di-commit ulang ke repositori, yang secara otomatis memicu eksekusi ulang workflow SAST untuk memvalidasi efektivitas perbaikan. Pendekatan berulang ini memastikan seluruh kerentanan berisiko tinggi berhasil dieradikasi sebelum melanjutkan ke tahap deployment.


## Evaluasi Otomatis untuk Remediasi
Tahap krusial berikutnya melibatkan evaluasi otomatis tingkat keparahan menggunakan CVSS versi 4 (Common Vulnerability Scoring System versi 4), standar terkini yang memberikan penilaian risiko lebih akurat melalui penambahan metrik supplemental dan penyempurnaan skala threat metrics. Sistem secara mandiri memeriksa apakah terdapat kerentanan dengan skor CVSS ≥7 (kategori high hingga critical), seperti Attack Vector: Network dengan Impacts Beyond Vulnerable Component. Jika tidak terdeteksi kerentanan kritis (tidak), alur berakhir dan kode dianggap layak deployment.


## Workflow pengujian SAST:
1) OWASP Juice Shop: https://github.com/fitriadamayanti12/juice-shop/actions
2) Blog App: https://github.com/fitriadamayanti12/next-blog-app/actions


Skenario Pengujian SAST
![Skenario 1](https://github.com/user-attachments/assets/714cb4db-2947-4384-8bf3-1b1a210c1588)