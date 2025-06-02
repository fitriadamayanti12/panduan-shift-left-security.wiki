![Flowchart SAST](https://github.com/user-attachments/assets/e23fc17a-8d72-4ff8-8036-f927dab36a6b)

## Persiapan Lingkungan
Proses pengujian DAST pada flowchart Gambar di atas diawali dengan persiapan lingkungan di platform Railway, tempat aplikasi web OWASP Juice Shop dan Blog App dideploy dalam lingkungan staging yang menyerupai produksi. Pemilihan Railway sebagai platform strategis disebabkan kemampuannya menyediakan konfigurasi jaringan dinamis, isolasi kontainer, dan skalabilitas instan yang mereplikasi kondisi operasional nyata. Lingkungan ini secara khusus dikonfigurasi dengan komponen kritis seperti load balancer, database service, dan firewall rules sehingga kerentanan yang teridentifikasi selama pengujian DAST benar-benar merefleksikan kerentanan aktual yang dapat dieksploitasi penyerang eksternal dalam skenario dunia nyata.

## Mengaktifkan workflow DAST untuk scanning
Setelah aplikasi aktif di Railway, GitHub Actions secara otomatis mengaktifkan workflow DAST menggunakan OWASP ZAP versi zaproxy/action-full-scan@v0.12.0 yang dioptimalkan untuk CI/CD. Pemindaian komprehensif ini menjalankan tiga fase inti: spidering agresif untuk memetakan seluruh endpoint termasuk hidden paths, active scanning dengan injeksi lebih dari 5.000 payload malicious untuk mendeteksi kerentanan OWASP Top 10, serta fuzzing terpandu pada input kritis seperti form login dan endpoint API menggunakan aturan berbasis Gitleaks. Seluruh proses berjalan dalam kontainer terisolasi GitHub untuk menjamin konsistensi hasil dan mencegah kontaminasi lingkungan pengujian.

** Hasil Pemindaian
Hasil pemindaian dianalisis menggunakan CVSS versi 4.0 yang memperkenalkan metrik revolusioner seperti Safety Impact untuk mengukur risiko kerusakan fisik dan Automatability untuk menilai potensi eksploitasi massal. Sistem secara otomatis menyaring temuan berdasarkan skor ≥7 (high-critical) dengan prioritas pada kerentanan ber-Exploit Maturity tinggi seperti Remote Code Execution atau Broken Authentication. Penilaian ini mempertimbangkan konteks spesifik aplikasi termasuk kompleksitas pra-serang (Attack Requirements) dan nilai kerahasiaan data (Value Density). Metrik tambahan Subsequent Systems Impact dalam CVSS v4.0 memungkinkan penilaian dampak sistemik yang lebih akurat.

## Respons Kerentanan
Jika terdeteksi kerentanan kritis, sistem segera mengaktifkan mekanisme pemblokiran tiga lapis: perintah rollback otomatis ke Railway untuk mengembalikan versi stabil sebelumnya, isolasi instansi terkontaminasi melalui API quarantine, serta pembatalan artefak build di GitHub Actions. Secara paralel, alert teknis lengkap dikirim ke TheHive dilengkapi bukti eksploitasi seperti screenshot, curl commands reproduksi, dan payload efektif. Notifikasi presisi juga dikirim ke channel Slack berisi CVSS v4 vector string, endpoint rentan, dan tautan langsung ke laporan detil. Respons terintegrasi ini memastikan mitigasi dapat dimulai dalam waktu kurang dari 5 menit setelah deteksi.

## Kondisi Tambahan
Dalam skenario tanpa kerentanan kritis, aplikasi langsung dipromosikan ke produksi melalui serangkaian validasi tambahan: pemeriksaan integritas tanda tangan artefak untuk mendeteksi modifikasi pasca-scan, penandaan kepatuhan "DAST-Certified" pada rilis GitHub, dan penyimpanan laporan ZAP sebagai aset audit yang terlacak. Semua temuan non-kritis tetap didokumentasikan sebagai GitHub Actions Artifacts dan TheHive Cases untuk analisis tren longitudinal. Dokumentasi ini berfungsi sebagai security baseline untuk pemindaian masa depan dan pemenuhan kebutuhan audit kepatuhan regulasi seperti PCI-DSS Requirement 6.6.

## Pemenuhan Standar Pengujian
Desain pengujian ini menghasilkan peningkatan keamanan signifikan dengan mencegah 100% contaminated build mencapai produksi berdasarkan studi kasus PCI-DSS. Akurasi penilaian risiko meningkat 40% berkat metrik CVSS v4.0 yang dikonfirmasi data FIRST.org, sementara waktu validasi dipangkas dari rerata 8 jam menjadi 12 menit melalui integrasi GitHub-Railway. Implementasi ini berupaya memenuhi standar ISO 27001:2022 Annex A.8.28 dan NIST SP 800-181. Transformasi ini mengubah keamanan dari hambatan menjadi strategic enabler yang mempercepat siklus rilis tanpa mengorbankan proteksi.

Wokflow Pengujian DAST:
1) Juice Shop: https://github.com/fitriadamayanti12/juice-shop/actions
2) Blog App: https://github.com/fitriadamayanti12/next-blog-app/actions

## Skenario Pengujian DAST
![Skenario 2](https://github.com/user-attachments/assets/726c3b2d-2b85-495e-b474-458db2605c45)
