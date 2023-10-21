
DataFrame adalah struktur data yang digunakan dalam pemrograman untuk menyimpan data dalam bentuk tabel yang terstruktur dan dapat diakses dengan mudah. Di Python, DataFrame dapat dibuat menggunakan library pandas. Namun, seringkali kita perlu menggabungkan beberapa DataFrame yang berbeda untuk mendapatkan data yang lebih lengkap dan lebih bermakna. 

![DataFrame](https://www.cdn.geeksforgeeks.org/wp-content/uploads/creating_dataframe1.png)

**Mengapa Menggabungkan DataFrame?**  

Saat bekerja dengan data, seringkali kita memerlukan data dari beberapa sumber yang berbeda. Kita mungkin memiliki data dari beberapa file yang berbeda, atau data yang berasal dari database yang berbeda. Dengan menggabungkan DataFrame, kita bisa menyatukan data dari berbagai sumber tersebut menjadi satu kesatuan yang lebih mudah diakses dan dikelola. 

**Cara Menggabungkan DataFrame**  
1. Concatenation  
2. Merge  
3. Join  

**Kapan Menggunakan Metode Mana?**  
Pemilihan metode penggabungan DataFrame tergantung pada tujuan yang ingin dicapai dan karakteristik dari data yang ingin digabungkan. Metode concatenation cocok digunakan jika data yang ingin digabungkan memiliki struktur dan tipe data yang sama. Sedangkan, metode merge dan join lebih cocok digunakan jika data memiliki kolom yang berbeda tetapi terhubung oleh satu kolom yang sama. 

Penggabungan DataFrame adalah proses yang penting dalam analisis data karena memungkinkan kita untuk menggabungkan data dari berbagai sumber menjadi satu kesatuan yang lebih lengkap dan bermakna. Dengan memahami metode-metode penggabungan yang tersedia dan kapan menggunakannya, kita dapat meningkatkan efisiensi dan akurasi analisis data kita.

# 1. Menggabungkan DataFrame dari Dataset dan Reshaping

## 1.1 Concatenation (Penggabungan) DataFrames
Concatenation adalah metode penggabungan DataFrame yang paling sederhana. Pada dasarnya, metode ini menyatukan DataFrame secara berdampingan atau vertical. Kita dapat menggunakan method _concat_ dari library pandas untuk melakukannya. Namun, perlu diperhatikan bahwa DataFrame yang akan digabungkan harus memiliki kolom yang sama.

![Concat](https://swdevnotes.com/images/python/2020/1004/pandas_concat_dataframes_axis_1.png)


## 1.2 Merging DataFrames (Penggabungan dengan Merge)
Merge adalah metode penggabungan DataFrame yang lebih kompleks dan sering digunakan dalam analisis data. Metode ini memungkinkan kita untuk menggabungkan DataFrame berdasarkan nilai pada kolom tertentu. Sehingga kita dapat menggabungkan DataFrame yang memiliki kolom yang berbeda namun terhubung oleh satu kolom yang sama.

![Merge](https://absentdata.com/wp-content/uploads/2019/07/pd.merge-1-1030x352.png)

## 1.3 Join DataFrames (Penggabungan dengan Join)
Join juga merupakan metode untuk menggabungkan DataFrame yang mirip dengan metode merge. Namun, metode ini fokus pada penggabungan berdasarkan index atau kolom yang sama di kedua DataFrame.

![Join](https://quantifyinghealth.com/wp-content/uploads/2023/03/different-types-of-joins-in-R.png)


## 1.4 Penggunaan Groupby dalam Penggabungan
Ketika kita menggabungkan dua DataFrame, kemungkinan besar data akan tumpang tindih atau terjadi duplikasi. Hal ini dapat menyebabkan hasil yang tidak akurat atau bahkan salah. Dengan menggunakan groupby, kita dapat menghindari hal ini karena data akan dielompokkan berdasarkan kriteria tertentu sebelum digabungkan. Selain itu, penggunaan groupby juga dapat mempermudah dalam melakukan agregasi data, seperti melakukan penjumlahan atau rata-rata pada data yang sama.

![Groupby](https://www.datasciencemadesimple.com/wp-content/uploads/2020/05/Generic-Groupby-MAX-1.png)


## 1.5 Pivot Table untuk Pivoting dan Unpivoting

Pivot dataframe merupakan teknik untuk merubah bentuk data yang awalnya berada pada baris menjadi berada pada kolom dan sebaliknya. Pengertian ini seringkali disebut juga sebagai pivoting dan unpivoting. Dengan menggunakan pivot dataframe, data yang tadinya sulit dibaca dan diolah dapat diubah menjadi lebih mudah dipahami dan diproses.

![Pivot](https://miro.medium.com/v2/resize:fit:4000/1*HJ-v-CvVUBXRWLs7DDq39Q.jpeg)

Untuk melakukan pivoting dataframe pada Pandas, terdapat dua metode yang dapat digunakan yaitu pivot() dan pivot_table(). Metode pivot() digunakan untuk mengubah bentuk data dari baris ke kolom tanpa ada perhitungan tambahan, sedangkan metode pivot_table() digunakan untuk mengubah bentuk data dengan melakukan pengelompokan berdasarkan nilai tertentu dari data yang ada.

Untuk melakukan unpivoting dataframe pada Pandas, kita dapat menggunakan metode melt(). Metode ini digunakan untuk mengubah bentuk data dari kolom ke baris dengan memecah data pada kolom-kolom tertentu menjadi beberapa baris. Dengan demikian, kita dapat melihat data yang tadinya terkonsentrasi menjadi lebih terurai sehingga lebih mudah diproses.

## 1.6 Reshaping DataFrame dengan Hierarchical Indexing (Stack dan Unstack)
**1.Hierarchical Indexing**  
Hierarchical indexing adalah sebuah teknik yang digunakan untuk mengatur data pada DataFrame secara berlapis. Hal ini memungkinkan suatu Series atau DataFrame memiliki lebih dari satu level index pada salah satu atau lebih axis-nya. Dengan menggunakan teknik ini kita dapat membuat sebuah Series atau DataFrame yang lebih kompleks dengan level index tambahan, yang mengijinkan kita untuk menavigasi data kita secara lebih mudah. 

**2.Stacking pada Hierarchical indexing**  
Stack adalah metode yang biasa digunakan untuk merapikan data dari Hierarchical indexing menjadi lebih muda dan mudah dibaca. Dengan Stack, data yang berada di kolom akan dipindahkan ke baris, hasilnya akan menjadi seperti tabel yang sudah digabungkan. Data yang semula berada di posisi kolom akan menjadi posisi baris, hal ini akan membuat dataframe baru. Stacking dapat menghasilkan dataframe baru yang berdimensi lebih kecil dari dataframe aslinya. 

**3.Unstacking pada Hierarchical indexing**  
Sebaliknya dengan stack adalah unstack. Unstack adalah kebalikan dari stack, dimana data yang awalnya berada di baris akan dipindahkan ke kolom, sehingga hasilnya akan menjadi seperti dataframe yang sudah di transpose. Unstack menghasilkan dataframe baru dengan dimensi lebih besar dari dataframe sebelumnya. Dengan menggunakan unstack, kita dapat melakukan manipulasi data dengan lebih mudah dengan perintah newdf.unstack(). 

**4.Stacking dan Unstacking dalam Penggunaan Data**  
Penggunaan fitur stack dan unstack dalam DataFrame sangat berguna dalam mengolah data yang berbentuk kompleks seperti dataera yang berisi dua level multiindex, sehingga memungkinkan kita untuk melakukan data manipulation dengan lebih efektif dan efisien.

# 2. Mengganti Nilai dalam DataFrame
## Menggunakan Metode `.replace()` untuk Mengganti Nilai
Metode `.replace()` merupakan salah satu metode yang digunakan untuk mengganti nilai dari suatu string pada bahasa pemrograman Python. Metode ini berfungsi untuk mencari dan mengganti nilai sebuah kata atau kalimat yang ada di dalam string dengan kata atau kalimat yang baru. Proses penggunaan metode `.replace()` cukup sederhana dan dapat mempermudah saat kita bekerja dengan string.

Untuk menggunakan metode `.replace()`, kita perlu menyediakan dua parameter yaitu nilai yang ingin diganti dan nilai yang baru. Bentuk umum penggunaan metode ini adalah sebagai berikut:

`string.replace(old, new)`

Di mana `string` merupakan variabel yang berisi nilai string yang ingin kita ubah, `old` merupakan nilai yang ingin kita ganti, dan `new` merupakan nilai baru yang akan menggantikan nilai lama.

Sebagai contoh, kita memiliki string berikut:

`string = "Saya suka belajar di Progate"`

Jika kita ingin mengganti kata "belajar" menjadi "mempelajari", maka kita dapat menggunakan metode `.replace()` sebagai berikut:

`string.replace("belajar", "mempelajari")`

Hasilnya, string akan berubah menjadi:

`"Saya suka mempelajari di Progate"`

Selain digunakan untuk mengganti nilai pada string, metode `.replace()` juga dapat digunakan untuk membuat program yang lebih dinamis. Misalnya dalam kasus ini, kita ingin membuat program yang meminta pengguna untuk mengisi sebuah formulir, tetapi kemudian pengguna melakukan kesalahan dan ingin mengubah nilai yang telah mereka isi sebelumnya.

Kita dapat menggunakan metode `.replace()` untuk mengganti nilai lama pada formulir dengan nilai baru yang diinputkan pengguna. Berikut adalah contoh program yang menggunakan metode `.replace()`:

```

# Membuat program untuk mengisi formulir
nama = input("Masukkan nama Anda: ")
alamat = input("Masukkan alamat Anda: ")
pekerjaan = input("Masukkan pekerjaan Anda: ")

# Print formulir yang telah diisi pengguna
print("Nama: " + nama)
print("Alamat: " + alamat)
print("Pekerjaan: " + pekerjaan)

# Pengguna ingin mengubah alamat mereka dan mengganti nilai lama dengan yang baru
alamat_baru = input("Masukkan alamat baru Anda: ")
print("Alamat baru: " + alamat.replace(alamat, alamat_baru))
```

Program di atas akan mencetak formulir yang telah diisi pengguna sesuai dengan input yang telah diberikan. Kemudian, menggunakan metode `.replace()`, kita dapat mengganti nilai lama dari alamat dengan alamat baru yang diinputkan pengguna. Hasilnya akan seperti berikut:

`Masukkan nama Anda: John`

`Masukkan alamat Anda: Jl. Ahmad Yani 12`

`Masukkan pekerjaan Anda: Mahasiswa`

`Nama: John`

`Alamat: Jl. Ahmad Yani 12`

`Pekerjaan: Mahasiswa`

`Masukkan alamat baru Anda: Jl. Sudirman 10`

`Alamat baru: Jl. Sudirman 10`

# 3. Menangani Data yang Hilang (Missing Value)
Data yang hilang (missing value) adalah data yang tidak tersedia atau tidak lengkap dalam suatu dataset. Ketika data tersebut diabaikan, maka bisa menyebabkan bias pada analisis data dan menghasilkan kesimpulan yang tidak akurat. Oleh karena itu, penting untuk menangani data yang hilang dengan cara yang tepat.

## 3.1 Mengecek Data yang Hilang dengan `isnull()` dan `notnull()`
### 3.1.1 Fungsi `isnull()`

`isnull()` adalah sebuah fungsi yang digunakan untuk memeriksa apakah suatu nilai pada suatu dataframe adalah null atau kosong. Fungsi ini mengembalikan nilai `True` jika nilai tersebut kosong atau null, dan mengembalikan nilai `False` jika nilai tersebut memiliki nilai yang valid.

Dengan menggunakan fungsi `isnull()`, Anda dapat memeriksa apakah nilai pada suatu dataframe adalah null atau kosong secara langsung. Contohnya, jika Anda ingin memeriksa apakah semua nilai pada kolom "Usia" adalah null atau tidak, Anda dapat menggunakan kode berikut:

`isnull(df["Usia"])`

Hasil dari kode tersebut akan mengembalikan sebuah series dengan nilai `True` pada kolom yang memiliki nilai null dan `False` pada kolom yang memiliki nilai valid.

### 3.1.2 Fungsi `notnull()`

Berbeda dengan fungsi `isnull()`, fungsi `notnull()` digunakan untuk memeriksa apakah nilai pada suatu dataframe adalah null atau tidak. Fungsi ini mengembalikan nilai `False` jika nilai tersebut kosong atau null, dan mengembalikan nilai `True` jika nilai tersebut memiliki nilai yang valid.

Contohnya, jika Anda ingin memeriksa apakah semua nilai pada kolom "Tanggal Lahir" adalah tidak null atau valid, Anda dapat menggunakan kode berikut:

`notnull(df["Tanggal Lahir"])`

Sama seperti fungsi `isnull()`, hasil dari kode tersebut akan mengembalikan sebuah series dengan nilai `False` pada kolom yang memiliki nilai null dan `True` pada kolom yang memiliki nilai valid.

### 3.2 Menghitung Total Data yang Hilang dengan `isnull().sum()`

`isnull().sum()` adalah sebuah fungsi pada Python yang berguna untuk menghitung total data yang hilang pada suatu dataframe atau dataset. Fungsi ini akan mengembalikan nilai berupa angka, yaitu jumlah data yang hilang pada setiap kolom.

Dengan menggunakan fungsi **isnull().sum()**, kita dapat mengetahui dengan pasti jumlah nilai yang hilang pada setiap kolom data. Ini sangat berguna dalam proses analisis data, karena dapat membantu kita untuk mengambil keputusan yang tepat dalam pengelolaan data yang hilang.

Jika kamu ingin menghitung total data yang hilang pada suatu dataframe, kamu bisa menggunakan fungsi **isnull().sum()**. Berikut adalah contoh penggunaan fungsi ini pada dataset yang terdiri dari data pemain sepak bola:

**import** pandas as pd  
**df** = pd.DataFrame({  
'Nama': ['Cristiano Ronaldo', 'Lionel Messi', 'Neymar Jr.', 'Kylian Mbappe'],  
'Posisi': ['Striker', 'Striker', 'Penyerang', 'Penyerang'],  
'Gaji (€)': [31, 29, None, 30],  
'Penalti': [42, None, 15, 18],  
'Gol': [33, 29, 30, 32]  
})  
  
df.isnull().sum()

### 3.3 Menghapus Baris atau Kolom dengan Data Hilang Menggunakan `dropna()`
### 3.4 Menggunakan Opsi `how` pada `dropna()`: 'all' dan 'any'
### 3.5 Menghapus Data Hilang dengan `loc` dan `iloc`
### 3.6 Menghapus Data Hilang dengan `thresh`
  
# 4. Pengisian Data yang Hilang (Missing Value)
## 4.1 Mengisi Data yang Hilang dengan Nilai Rata-Rata
## 4.2 Mengisi Data yang Hilang dengan Nilai Tertentu (e.g., 0)
## 4.3 Menggunakan Forward dan Backward Filling untuk Data yang Hilang
## 4.4 Pengisian dengan Label Indeks
## 4.5 Interpolasi Data yang Hilang

# 5. Mendeteksi Data Anomali (Outlier)
# 5.1 Normalisasi Data
# 5.2 Standarisasi Data

# 6. Encoding Data Kategorik Menjadi Numerik
# 6.1 Penggunaan One-Hot Encoding untuk Mengubah Data Kategorik Menjadi Numerik