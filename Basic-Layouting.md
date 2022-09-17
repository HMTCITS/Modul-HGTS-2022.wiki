## BASIC LAYOUTING
### Element Block & Inline
Setiap tag pada HTML berada di dalam sebuah KOTAK. Properti display pada CSS mengatur perilaku dari kotak tersebut.
#### Display
Setiap tag pada HTML berada di dalam sebuah KOTAK. Properti display pada CSS mengatur perilaku dari kotak tersebut. Contoh value dalam properti ini antara lain:
- inline
- block
- inline-block
- none
#### Block
Tag HTML yang berjenis block element akan memisahkan diri dari tag di sekitarnya. Jadi halaman HTML akan menjadi terbagi-bagi, atau menjadi blok. Contoh tag HTML yang  berupa block antara lain:
- h1-h6
- p
- ol
- ul
- li
- dll
#### Inline
Kalau tag berjenis inline element, tidak akan membuat blok sendiri, tidak terpisah dari tag di sekitarnya. Tag jenis ini akan menyatu dengan tag yang ada di sekitarnya. Juga, tidak membuat baris baru. Contoh tag HTML yang  berupa inline antara lain:
- b
- a
- button
- textarea
- strong
- dll

### CSS Dimensi
Properti di bawah ini digunakan untuk mengatur tinggi dan lebar dari suatu elemen. Contoh:
- Width
- Height
```
<img src="background_bahan.jpg" alt="" style="width: 400px; height: 200px;">
```
> Hasil: gambar `background_bahan.jpg` akan ditampilan dengan lebar 400px dan tinggi 200px, sebagai berikut:
<img width="731" alt="image" src="https://user-images.githubusercontent.com/111165036/190851901-c0ad3a2a-62b7-4422-b826-bb3da19be2b8.png">

### CSS Overflow
Properti ini akan mengontrol apa yang akan terjadi apabila konten berukuran lebih besar dari area yang ada.
- Visible : default konten akan keluar jika tidak cukup
- Auto : akan memunculkan scroll jika dibutuhkan
- Hidden : menyembunyikan konten
- Scroll : selalu memunculkan scroll meskipun konten cukup

### CSS Box Model
Dalam CSS, design dan layouting digambarkan dalam box model
- Setiap elemen di halaman berada di dalam sebuah box (kotak)
- Bisa mengatur ukuran dan posisi kotak tersebut
- Bisa memberi warna / gambar sebagai background kotak tersebut

# CSS BOX MODEL (56-61)
Di dalam CSS, apabila berbicara mengenai desain dan layout (tata letak) maka kita dapat menggunakan Box Model. Box Model ini pada dasarnya merupakan kotak yang membungkus setiap elemen HTML. Coba perhatikan gambar di bawah ini:<br><br>

<img src="https://drive.google.com/uc?export=view&id=1-88ZyQ4Ewfn0BvwM8gIR_MNq39IgxG3w" alt="css-box-model"><br>

Berikut merupakan penjelasan setiap bagiannya:

<ul>
<li> <b> Margin </b> : Area transparan di sekitar kotak (di luar border)

<li> <b> Padding </b> : Area transparan di dalam kotak (antara content dan border)

<li> <b> Border </b> : Batas di sekeliling content dan padding

<li> <b> Content </b> : Konten sebenarnya di dalam box, bisa berupa teks atau gambar
</ul>


### Margin
Margin memiliki beberapa property sebagai berikut:
<ul>
<li> margin-top : untuk mengatur margin atas
<li> margin-bottom : untuk mengatur margin bawah
<li> margin-right : untuk mengatur margin right
<li> margin-left : untuk mengatur margin left
<li> margin : untuk mengatur margin atas, kanan, bawah, kiri
</ul>


Sedangkan nilai yang dapat digunakan dalam margin:<br>
1. <b>auto</b> : Memberikan ukuran margin secara otomatis.</li>
    ```css
    margin-top: auto;
    ```

2. <b>ukuran</b> :  Menggunakan angka dengan diakhiri satuan tertentu (px, pt, cm, dst). Dapat bernilai negatif.
    ```css
    margin-left: 20px;
    ```
3. <b>persentase</b> : Mengatur margin dengan perhitungan persentase
    ```css
    margin-right: 5%;
    ```

### Padding
Padding memiliki beberapa property sebagai berikut:
<ul>
<li> padding-top : untuk mengatur padding atas
<li> padding-bottom : untuk mengatur padding bawah
<li> padding-right : untuk mengatur padding right
<li> padding-left : untuk mengatur padding left
<li> padding : untuk mengatur padding atas, kanan, bawah, kiri
</ul>


Sedangkan nilai yang dapat digunakan dalam padding <br>

1. <b>ukuran</b> :  Menggunakan angka dengan diakhiri satuan tertentu (px, pt, cm, dst)
    ```css
    padding-left: 20px;
    ```
2. <b>persentase</b> : Mengatur padding dengan perhitungan persentase
    ```css
    padding-right: 5%;
    ```


### Border
border memiliki beberapa property sebagai berikut:
<ul>
<li> border-top : untuk mengatur border atas
<li> border-bottom : untuk mengatur border bawah
<li> border-right : untuk mengatur border right
<li> border-left : untuk mengatur border left
<li> border : untuk mengatur border atas, kanan, bawah, kiri
</ul>


Terdapat beberapa style pada border, berikut merupakan contohnya:
- dotted - Border titik-titik
- dashed - Border putus-putus
- solid - Border solid
- none - Tidak ada border
- hidden - Border tersembunyi


# CSS FLOAT(62)
Float merupakan properti pada CSS untuk mengatur posisi sebuah elemen. Sebuah elemen dapat dipaksa untuk berada di sebelah kiri atau kanan dari parent/pembungkusnya dengan menggunakan properti ini.

### Text Wrapping
Membuat teks mengelilingi gambar / elemen lain<br>

### Image Gallery
Membuat serangkaian gambar menjadi galeri<br>

### Multi-column Layout
Membuat halaman memiliki beberapa kolom


# CSS POSITION (63-65)
Properti posisi menentukan jenis metode penentuan posisi yang digunakan untuk suatu elemen.
Terdapat 5 posisi berbeda
- static
- relative
- absolute
- fixed

### position: static
Value static merupakan nilai default dari position suatu element. Value static akan membuat suatu element bertumpukan.

### position: relative
Value relative digunakan untuk membuat suatu element bisa dipindah pindahkan . By default elemen memang tumpukan sebagaimana pada value static, tetapi kita bisa memindahkan elemen tersebut dengan property seperti top , left. Sehingga elemen tersebut akan menindihi layernya elemen lain.


### position: absolute
Value absolute digunakan untuk membuat suatu elemen bisa dipindahkan dan membuat elemen mengambang ke atas dibanding element lain. Bedanya dengan property relative, pada property absolute layer bawahnya akan bergeser seolah olah berada di bawah layer dengan property relative. 


### position: fixed
Value fixed digunakan untuk membuat elemen mengambang di antara elemen elemen lain dan juga bisa dipindahkan posisinya. Property ini mirip dengan property absolute. Bedanya dengan property absolute adalah property dengan value fixed posisinya akan tetap berada di posisinya terhadap layar meskin layar page scroll. 

