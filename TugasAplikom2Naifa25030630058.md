* PENYELESAIAN MASALAH ALJABAR MENGGUNAKAN EULER MATH TOOLBOX (EMT)
** Nama  : Naifa Calya Ramadhani
** NIM   : 25030630058
** Kelas : Matematika E

* 1. Operasi Bentuk-Bentuk Aljabar
** Komponen EMT:
// - Perintah / Fungsi EMT : expand(), factor(), ratsimp() (dengan awalan simbolik &)
// - Kegunaan Utama        : Penjabaran polinomial, pemfaktoran aljabar, dan penyederhanaan pecahan rasional

** Uraian Materi (Teori):
// Bentuk aljabar tersusun atas konstanta, variabel, dan koefisien yang dihubungkan oleh operasi aritmetika.
// Operasi dasarnya mencakup penjabaran (ekspansi menggunakan hukum distributif a(b + c) = ab + ac),
// pemfaktoran (mengubah penjumlahan suku menjadi perkalian faktor), serta penyederhanaan pecahan rasional
// dengan membagi faktor persekutuan pembilang dan penyebut.

** Analisis Input-Proses-Output & Catatan Penjelasan:
// - Input  : Ekspresi polinomial (2*x - 3)*(x + 4)^2, kubik x^3 - 6*x^2 + 11*x - 6, dan pecahan rasional (x^2 - 9)/(x^2 + 6*x + 9).
// - Proses : Awalan & memanggil mesin simbolik Maxima untuk mengeksekusi fungsi expand, factor, dan ratsimp secara eksak.
// - Output : Hasil ekspansi 2x^3 + 13x^2 + 8x - 48, pemfaktoran (x - 3)(x - 2)(x - 1), dan bentuk sederhana (x - 3)/(x + 3).
// - Penjelasan Hasil: Fungsi ratsimp memfaktorkan pembilang menjadi (x - 3)(x + 3) dan penyebut menjadi (x + 3)^2 lalu mencoret faktor sekutu (x + 3).

** Kode Komputasi EMT:
>&expand((2*x - 3)*(x + 4)^2)
>&factor(x^3 - 6*x^2 + 11*x - 6)
>&ratsimp((x^2 - 9)/(x^2 + 6*x + 9))

* 2. Perhitungan dengan Operasi dan Fungsi Matematika
** Komponen EMT:
// - Perintah / Fungsi EMT : sqrt(), exp(), log(), sin(), cos()
// - Kegunaan Utama        : Evaluasi aritmetika tingkat lanjut serta fungsi elementer numerik dan simbolik

** Uraian Materi (Teori):
// Evaluasi ekspresi matematis mengikuti aturan prioritas operasi (tanda kurung, eksponen, perkalian/pembagian,
// penjumlahan/pengurangan) serta sifat-sifat fungsi elementer seperti eksponensial (e^x), logaritma natural (ln x),
// akar kuadrat, dan fungsi trigonometri dalam satuan radian.

** Analisis Input-Proses-Output & Catatan Penjelasan:
// - Input  : Ekspresi aritmetika campuran, identitas Pythagoras pada sudut pi/3, serta bentuk akar dan logaritma eksak.
// - Proses : Baris tanpa & dievaluasi secara numerik menggunakan floating-point EMT, sedangkan baris berawalan & disederhanakan secara simbolik.
// - Output : Nilai desimal 17.2970515201, nilai eksak 1, dan bentuk simbolik 6*sqrt(2) + 5.
// - Penjelasan Hasil: Pada EMT, fungsi log(x) merepresentasikan logaritma natural (basis e), sehingga log(exp(5)) bernilai 5 dan sqrt(72) disederhanakan menjadi 6*sqrt(2).

** Kode Komputasi EMT:
>(sqrt(144) + 2^3) / 4 + exp(1) * log(10)
>sin(pi/3)^2 + cos(pi/3)^2
>&sqrt(72) + log(exp(5))

* 3. Perhitungan Menggunakan Bilangan Kompleks
** Komponen EMT:
// - Perintah / Fungsi EMT : I (satuan imajiner), abs(), arg(), conj()
// - Kegunaan Utama        : Aritmetika bilangan kompleks, perhitungan modulus, sudut fase, dan konjugat

** Uraian Materi (Teori):
// Bilangan kompleks didefinisikan sebagai z = a + bi dengan a, b anggota bilangan real dan satuan imajiner i = sqrt(-1) (i^2 = -1).
// Operasi utamanya mencakup aritmetika dasar, konjugat kompleks (a - bi), modulus |z| = sqrt(a^2 + b^2), serta sudut argumen.

** Analisis Input-Proses-Output & Catatan Penjelasan:
// - Input  : Dua bilangan kompleks z1 = 3 + 4i dan z2 = 1 - 2i.
// - Proses : EMT mengoperasikan bagian real dan imajiner secara terpisah sesuai sifat i^2 = -1, serta merasionalkan penyebut pada pembagian.
// - Output : Hasil penjumlahan 4+2i, perkalian 11-2i, pembagian -1+2i, modulus 5, argumen 0.927295218002 rad, dan konjugat 3-4i.
// - Penjelasan Hasil: Modulus abs(z1) dihitung dari sqrt(3^2 + 4^2) = 5, sedangkan conj(z1) membalik tanda bagian imajiner menjadi negatif.

** Kode Komputasi EMT:
>z1 := 3 + 4*I; z2 := 1 - 2*I;
>z1 + z2
>z1 * z2
>z1 / z2
>abs(z1)
>arg(z1)
>conj(z1)

* 4. Perhitungan Menggunakan Fungsi-Fungsi Buatan Sendiri
** Komponen EMT:
// - Perintah / Fungsi EMT : function f(x) := ..., function ... endfunction
// - Kegunaan Utama        : Mendefinisikan fungsi kustom satu baris, komposisi fungsi, dan prosedur multi-baris

** Uraian Materi (Teori):
// Fungsi memetakan setiap elemen pada daerah asal (domain) ke tepat satu elemen pada daerah kawan (kodomain).
// Pendefinisian fungsi memudahkan evaluasi berulang, komposisi fungsi (f o g)(x) = f(g(x)), dan pembuatan algoritma prosedural.

** Analisis Input-Proses-Output & Catatan Penjelasan:
// - Input  : Fungsi kuadrat f(x) = x^2 - 4x + 3, fungsi linear g(x) = 2x + 1, serta koefisien a = 1, b = -5, c = 6.
// - Proses : EMT mengevaluasi g(2) terlebih dahulu sebelum mensubstitusikannya ke f(x), dan menjalankan blok diskriminan untuk menghitung b^2 - 4ac.
// - Output : Nilai f(5) = 8, komposisi f(g(2)) = 8, dan nilai diskriminan 1.
// - Penjelasan Hasil: Nilai diskriminan D = 1 > 0 menunjukkan bahwa persamaan kuadrat x^2 - 5x + 6 = 0 memiliki dua akar real yang berbeda.

** Kode Komputasi EMT:
>function f(x) := x^2 - 4*x + 3;
>function g(x) := 2*x + 1;
>f(5)
>f(g(2))
>function diskriminan(a, b, c)
$  D := b^2 - 4*a*c;
$  return D;
$endfunction
>diskriminan(1, -5, 6)

* 5. Menyelesaikan Persamaan dan Sistem Persamaan
** Komponen EMT:
// - Perintah / Fungsi EMT : &solve(persamaan, variabel)
// - Kegunaan Utama        : Mencari akar persamaan satu variabel, sistem persamaan linear (SPL), dan sistem non-linear

** Uraian Materi (Teori):
// Menyelesaikan persamaan berarti mencari himpunan nilai variabel yang memenuhi kesamaan f(x) = 0.
// Pada sistem persamaan, solusi merupakan titik potong (irisan) yang memenuhi seluruh persamaan secara simultan.

** Analisis Input-Proses-Output & Catatan Penjelasan:
// - Input  : Persamaan kuadrat 2x^2 - 5x - 3 = 0, SPL dua variabel, dan sistem non-linear lingkaran-garis.
// - Proses : Fungsi solve pada Maxima melakukan eliminasi dan substitusi simbolik untuk memperoleh solusi eksak.
// - Output : Akar kuadrat [x = 3, x = -1/2], solusi SPL [[x = 2, y = 3]], dan solusi non-linear [[x = 3, y = 4], [x = 4, y = 3]].
// - Penjelasan Hasil: Garis x + y = 7 memotong lingkaran x^2 + y^2 = 25 tepat pada dua titik koordinat, yakni (3, 4) dan (4, 3).

** Kode Komputasi EMT:
>&solve(2*x^2 - 5*x - 3 = 0, x)
>&solve([3*x + 2*y = 12, x - y = -1], [x, y])
>&solve([x^2 + y^2 = 25, x + y = 7], [x, y])

* 6. Menyelesaikan Pertidaksamaan dan Sistem Pertidaksamaan
** Komponen EMT:
// - Perintah / Fungsi EMT : &load(fourier_elim), fourier_elim(), &load(solve_rat_ineq), solve_rat_ineq()
// - Kegunaan Utama        : Menentukan interval penyelesaian pertidaksamaan linear, sistem pertidaksamaan, dan pertidaksamaan rasional

** Uraian Materi (Teori):
// Pertidaksamaan memuat tanda ketaksamaan (<, >, <=, >=). Himpunan penyelesaiannya berupa interval bilangan real
// yang diperoleh melalui analisis titik kritis pembuat nol pembilang dan syarat penyebut tidak sama dengan nol.

** Analisis Input-Proses-Output & Catatan Penjelasan:
// - Input  : Pertidaksamaan linear tunggal, sistem dua pertidaksamaan linear, dan pertidaksamaan rasional (x^2 - 4)/(x - 1) >= 0.
// - Proses : Paket fourier_elim melakukan eliminasi Fourier-Motzkin untuk mencari irisan interval, sedangkan solve_rat_ineq menguji tanda pada titik kritis x = -2, 1, 2.
// - Output : Interval [x > 8], irisan interval [2 <= x, x < 7], dan gabungan interval [[-2 <= x, x < 1], [x >= 2]].
// - Penjelasan Hasil: Pada titik kritis x = 1 digunakan tanda ketaksamaan ketat (x < 1) karena penyebut tidak boleh bernilai nol.

** Kode Komputasi EMT:
>&load(fourier_elim);
>&fourier_elim([3*x - 5 > 19], [x])
>&fourier_elim([2*x + 1 >= 5, x - 3 < 4], [x])
>&load(solve_rat_ineq);
>&solve_rat_ineq((x^2 - 4)/(x - 1) >= 0)

* 7. Manipulasi dan Perhitungan Menggunakan Matriks dan Vektor
** Komponen EMT:
// - Perintah / Fungsi EMT : det(), A' (transpos), inv(), operator \ (backslash)
// - Kegunaan Utama        : Operasi aljabar matriks dan penyelesaian sistem persamaan linear Ax = b

** Uraian Materi (Teori):
// Matriks adalah susunan bilangan berbentuk persegi panjang berukuran m x n.
// Operasi matriks meliputi determinan, transpos, invers (syarat det(A) != 0), dan penyelesaian SPL berbentuk Ax = b.

** Analisis Input-Proses-Output & Catatan Penjelasan:
// - Input  : Matriks koefisien A berukuran 3 x 3 dan vektor konstanta kolom b berukuran 3 x 1.
// - Proses : EMT menghitung determinan, transpos, matriks invers, lalu menyelesaikan Ax = b melalui eliminasi Gauss menggunakan operator \.
// - Output : Nilai det(A) = -1, matriks transpos A', matriks invers inv(A), dan vektor solusi kolom [2; 3; -1].
// - Penjelasan Hasil: Karena determinan tidak nol (-1 != 0), matriks A non-singular dan sistem memiliki solusi tunggal x = 2, y = 3, z = -1.

** Kode Komputasi EMT:
>A := [2, 1, -1; -3, -1, 2; -2, 1, 2];
>b := [8; -11; -3];
>det(A)
>A'
>inv(A)
>x_sol := A \ b

* 8. Aplikasi Aljabar dalam Masalah Sehari-hari (Optimasi Produksi)
** Komponen EMT:
// - Perintah / Fungsi EMT : Operator \ (solusi matriks) dan operator . (perkalian titik/matriks)
// - Kegunaan Utama        : Pemodelan alokasi sumber daya produksi dan perhitungan total keuntungan

** Uraian Materi (Teori):
// Pemodelan aljabar menerjemahkan masalah kontekstual (seperti batasan 100 jam kerja mesin dan 150 kg bahan baku
// untuk produk X dan Y) ke dalam sistem persamaan linear matriks untuk menentukan kombinasi produksi yang menghabiskan seluruh sumber daya.

** Analisis Input-Proses-Output & Catatan Penjelasan:
// - Input  : Matriks koefisien kebutuhan sumber daya M, vektor kapasitas [100; 150], dan vektor keuntungan per unit [40000, 50000].
// - Proses : EMT menghitung jumlah unit produksi menggunakan M \ kapasitas lalu mengalikan hasilnya dengan vektor keuntungan menggunakan perkalian matriks (.).
// - Output : Vektor produksi [30; 40] dan nilai skalar total keuntungan 3200000.
// - Penjelasan Hasil: Perusahaan harus memproduksi 30 unit barang X dan 40 unit barang Y agar jam mesin serta bahan baku habis terpakai dengan total keuntungan Rp3.200.000.

** Kode Komputasi EMT:
>M := [2, 1; 1, 3];
>kapasitas := [100; 150];
>keuntungan := [40000, 50000];
>produksi := M \ kapasitas
>total_untung := keuntungan . produksi

* DAFTAR PUSTAKA
// - Anton, H., & Rorres, C. (2013). Elementary Linear Algebra (11th ed.). John Wiley & Sons.
// - Grothmann, R. (2024). Euler Math Toolbox Documentation & Tutorials. Catholic University of Eichstatt-Ingolstadt.
// - Maxima Development Team. (2024). Maxima, a Computer Algebra System (Version 5.47.0).
// - Varberg, D., Purcell, E., & Rigdon, S. (2007). Calculus (9th ed.). Pearson Prentice Hall.