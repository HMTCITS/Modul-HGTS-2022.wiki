# Kerangka HTML (19)

    <!DOCTYPE html>

DOCTYPE adalah suatu deklerasi yang digunakan untuk mengidentifikasi jenis dokumen HTML yang digunakan sehingga browser dapat menentukan bagaimana memperlakukan kode tersebut.
DOCTYPE sendiri berguna untuk memberitahu programer, HTML versi berapa yang digunakan dan juga membantu programer untuk dapat menggunakan tag-tag HTML dengan benar.

    <html>

Tag ini merupakan sebagai tanda awal dari sebuah dokumen html. jadi sebelem kita memasukan head, title, dan body kita harus memasukan tag html terlebih dahulu.

    <head>

HEAD berisi informasi-informasi yang menjelaskan tentang dokumen HTML,seperti judul dokumen, basis URL suatu dokumen, hubungan antar dokumen dalam HTML, dan indeks suatu dokumen.

    <title>

Meskipun tag ini termasuk kepada bagian tag HEAD tetapi TITLE merupakan bagian dari kerangka html karena untuk membuat judul pada suatu halaman HTML kita membutuhkannya. TITLE bukan bagian dari teks dokumen dan tidak boleh mengandung tag-tag lain. TITLE biasanya ditampilkan oleh browser pada title bar dari jendela browser dan berfungsi sebagai label untuk jendela dari browser tersebut.

    <body>

Tag yang merupakan init dari kerangka html ini merupakan elemen terbesar di dalam dokumen HTML. Bagian ini bukan hanya untuk memasukkan informasi atau isi dokumen tetapi juga bisa memberikan format tertentu pada suatu kelompok teks, membuat tabel, form dan lain sebagainya.

Contoh

    <!DOCTYPE html>

    <html>

    <head>

        <title> Judul Halaman </title>

    </head>

    <body> Isi Halaman </body>

    </html>

# Bagian `<head>`

```
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="belajar buat web">
    <meta name="keywords" content="HTML, CSS, JavaScript">
    <meta name="author" content="Kurnia Cahya">
</head>
```

### Judul Halaman

Tag `<title>` mendefinisikan judul dokumen. Judul harus berupa teks saja, dan ditampilkan di bilah judul browser atau di tab halaman.

    <title></title>

### CSS

Atribut HTML `<style>` digunakan untuk menambahkan CSS ke elemen, seperti warna, font, ukuran, dan lainnya.

    <style></style>

### JavaScript

Tag `<script>` digunakan untuk menyematkan script client-side. Tag `<script>` juga dapat berisi pernyataan skrip, atau menunjuk ke file skrip eksternal melalui atribut src.

    <script></script>

### Meta

Tag `<meta>` mendefinisikan metadata tentang dokumen HTML.

Tag `<meta>` selalu masuk ke dalam elemen `<head>`, dan biasanya digunakan untuk menentukan set karakter, deskripsi halaman, kata kunci, penulis dokumen, dan pengaturan viewport.

    <meta></meta>

# Meta(21)

<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="belajar buat web">
  <meta name="keywords" content="HTML, CSS, JavaScript">
  <meta name="author" content="Kurnia Cahya">
</head>

# Bagian <body> (22)

### Text

    <h1>, <h2>, <h3>, <h4>, <h5>, <h6>, <p>, ...

### Pendukung / Atribut Text

    <br>, <hr>, <em>, <strong>, ...

### Gambar

    <img>

### Hyperlink

    <a>

### List (Bullets & Numbering)

    <ul>, <ol>, <li>, <dl>, <dt>, <dd>

# Bagian <body> (23)

### Tabel

    <table>, <thead>, <tbody>, ...

### Form

    <form>, <input>, <select>, <button>, ...

### Script

    <script>

### Object

    <object>

### Grouping

    <div>, <span>

# (24)

### Komentar

\<!-- ini komentar dan tidak akan terbaca oleh program -->

### Struktur Tag

    <namatag atribut="nilai"> ==> <body bgcolor="yellow" id="background" class="classq">

### Atribut Global

#### Accesskey

Menentukan tombol pintas untuk mengaktifkan/memfokuskan elemen. Shortcut pada setiap browser berbeda.

<ul>
    <li>Edge, IE, Chrome, Safari, Opera 15+: [ALT] + <em>accesskey</em></li>
    <li>Opera prior version 15: [SHIFT] [ESC] + <em>accesskey</em></li>
    <li>Firefox: [ALT] [SHIFT] + <em>accesskey</em></li>
</ul>

    <a href="https://www.youtube.com/" accesskey="c">Youtube</a>

<a href="https://www.youtube.com/" accesskey="c" target="_blank">Youtube</a>

#### Class

Menentukan satu atau lebih nama kelas untuk suatu elemen (mengacu pada class dalam tag style).

    <!DOCTYPE html>
    <html>
    <head>
        <style>
            h1.intro {
            color: blue;
            }

            p.important {
            color: green;
            }
        </style>
    </head>
    <body>
        <h1 class="intro">Header 1</h1>
        <p>Paragraf.</p>
        <p class="important">Contoh isi paragraf</p>
    </body>
    </html>

#### Id

Menentukan id dari suatu elemen.

    <label for="nama">Nama:</label>
    <input id="nama">

#### Dir

Menentukan arah teks untuk konten dalam elemen.

    <element dir="ltr"|"rtl"|"auto">

Terdapat beberapa nilai dari atribut dir yaitu

<ul>
<li> ltr : left to right atau dari kiri ke kanan
<li> rtl : right to left atau dari kanan ke kiri
<li> auto : tergantung pada arah konten pada halaman tersebut
</ul>

#### Lang

Menentukan bahasa dari konten elemen.

    <p lang="en">This is a paragraph.</p>

#### Style

Menentukan style CSS sebaris untuk sebuah elemen.

    <h1 style="color:blue;text-align:center;">This is a header</h1>

#### Tabindex

Menentukan urutan elemen saat menekan tombol "TAB". Untuk ke element selanjutnya klik "TAB", untuk ke elemnt sebelumnya klik "SHIFT+TAB".

    <div tabindex="3">W3Schools</div><br>
    <div tabindex="2">Google</div><br>
    <div tabindex="1">Microsoft</div>

#### Title

Menentukan informasi tambahan tentang suatu elemen. Gerakkan mouse ke arah title dan tunggu hingga nilai dari title muncul.

    <p><abbr title="World Health Organization">WHO</abbr> was founded in 1948.</p>
    <p title="Free Web tutorials">W3Schools.com</p>

# Text `<html>` (26)

#### Bold

    <b></b>
    <strong></strong>

#### Italic

    <i></i>
    <em></em>

#### Underline

    <u></u>
    <ins></ins>

# Heading `<html>` (27)

    <h1>ini adalah heading 1</h1>
    <h2>ini adalah heading 2</h2>
    <h3>ini adalah heading 3</h3>
    <h4>ini adalah heading 4</h4>
    <h5>ini adalah heading 5</h5>
    <h6>ini adalah heading 6</h6>

# List(28)

Ordered List: list yang memiliki urutan. Tipe list terdiri dari A, I, 1.

    <ol type="A">
        <li>Item 1</li>
        <li>Item 2</li>
    </ol>

<ol type="A">
    <li>Item 1</li>
    <li>Item 2</li>
</ol>

Unordered List: list yang tidak memiliki urutan. Tipe list terdiri dari circle, square, disc.

    <ul type="circle">
        <li>Item 1</li>
        <li>Item 2</li>
    </ul>

<ul type="circle">
    <li>Item 1</li>
    <li>Item 2</li>
</ul>

# Hyperlink(29)

Hyperlink merupakan salah satu tag HTML yang mampu membantu user menuju informasi lainnya.

    <a href="" target="">Hyperlink!</a>

External Link = `<a href="https://www.youtube.com/">Youtube!</a>`

Internal Link = `<a href="../page/admin.html">Admin Page!</a>`

Page Anchor = `<a href="#about">About!</a>`

Contoh perbedaan tiap nilai pada atribut `target`: https://syedmaqsoodblr.github.io/Stack-Overflow-Answers/HTML%20Frames/iframe.html

# Image(29)

Img merupakan salah satu tag HTML untuk menyematkan gambar di halaman web.

    <img src="image.jpg" alt="Kalimat Alternatif" title="Judul" width="500" height="333">

Nilai pada atribut `src` berupa path local atau link ke gambar yang dituju. Nilai pada atribut `alt` merupakan kalimat pengganti ketika gambar yang dituju tidak ada. Nilai pada atribut `title` akan muncul ketika kursor diarahkan ke gambar. Sedangkan `height` dan `width` merupakan ukuran gambar.

# Table(30-31)

Table merupakan salah satu tag HTML untuk mengatur data ke dalam dalam tabel atau berbentuk baris dan kolom.

    <table>
        <tr>
            <td>Baris 1, Kolom 1</td>
            <td>Baris 1, Kolom 2</td>
        </tr>
        <tr>
            <td>Baris 2, Kolom 1</td>
            <td>Baris 2, Kolom 2</td>
        </tr>
    </table>

<table>
    <tr>
        <td>Baris 1, Kolom 1</td>
        <td>Baris 1, Kolom 2</td>
    </tr>
    <tr>
        <td>Baris 2, Kolom 1</td>
        <td>Baris 2, Kolom 2</td>
    </tr>
</table>

### Contoh penggunaan atribut colspan pada tabel,

    <table>
        <tr>
            <th>Nama Kegiatan</th>
            <th colspan="2">Tanggal Kegiatan</th>
        </tr>
        <tr>
            <td>HMTC Goes To School</td>
            <td>23 September</td>
            <td>24 September</td>
        </tr>
    </table>

<table>
    <tr>
        <th>Nama Kegiatan</th>
        <th colspan="2">Tanggal Kegiatan</th>
    </tr>
    <tr>
        <td>HMTC Goes To School</td>
        <td>23 September</td>
        <td>24 September</td>
    </tr>
</table>

### Contoh penggunaan atribut rowspan pada tabel,

    <table>
        <tr>
            <th>Nama Kegiatan</th>
            <td>HMTC Goes To School</td>
        </tr>
        <tr>
            <th rowspan="2">Tanggal Kegiatan</th>
            <td>23 September</td>
        </tr>
        <tr>
            <td>24 September</td>
        </tr>
    </table>

<table>
    <tr>
        <th>Nama Kegiatan</th>
        <td>HMTC Goes To School</td>
    </tr>
    <tr>
        <th rowspan="2">Tanggal Kegiatan</th>
        <td>23 September</td>
    </tr>
    <tr>
        <td>24 September</td>
    </tr>
</table>

# Form(32-33)

Form pada HTML digunakan untuk mengumpulkan input user. Input ini biasa nya dikirim ke server untuk diproses

    <form action="" method=""></form>

- Atribut `action` pada form digunakan untuk menentukan ke mana data harus dikirim saat form disubmit.
- Atribut method bernilai metode yang digunakan untuk mengirim data. Atribut ini hanya bernilai:
  - "GET" = digunakan untuk meminta data kepada server dari database/sumber daya tertentu untuk diproses.
  - "POST" = digunakan untuk mengirim data ke server untuk disimpan pada database/sumber daya tertentu.

Berikut ini contoh pembuatan form yang berisi beberapa input type:

    <!DOCTYPE html>
    <html lang="en">
    <head>
        <style>
        td,
        table,
        ul {
            margin: 0px;
            padding: 0px;
        }

        .form-contoh {
            border: black solid 1px;
            padding: 10px;
        }
        </style>
    </head>
    <body>
        <form action="" class="form-contoh">
        <table cellspacing="10">
            <tr>
            <td>
                <label for="text"><b>Text</b></label>
            </td>
            <td><input type="text" id="text" /></td>
            </tr>
            <tr>
            <td>
                <label for="password"><b>Password</b></label>
            </td>
            <td><input type="password" id="password" /></td>
            </tr>
            <tr>
            <td><b>Radio</b></td>
            <td>
                <input type="radio" name="radio 1" id="radio 1" />
                <label for="radio 1">Radio 1</label>
                <br />
                <input type="radio" name="radio 1" id="radio 2" />
                <label for="radio 2">Radio 2</label>
            </td>
            </tr>
            <tr>
            <td><b>Checkbox</b></td>
            <td>
                <input type="checkbox" id="checkbox 1" />
                <label for="checkbox 1">Radio 1</label>
                <br />
                <input type="checkbox" id="checkbox 2" />
                <label for="checkbox 2">Radio 2</label>
            </td>
            </tr>
            <tr>
            <td>
                <label for="combo box"><b>Combo Box</b></label>
            </td>
            <td>
                <select id="combo box">
                <option value="option 1">Option 1</option>
                <option value="option 2">Option 2</option>
                <option value="option 3">Option 3</option>
                </select>
            </td>
            </tr>
            <tr>
            <td>
                <label for="textarea"><b>Textarea</b></label>
            </td>
            <td>
                <textarea id="textarea" cols="30" rows="3"></textarea>
            </td>
            </tr>
            <tr>
            <td colspan="2">
                <table>
                <tr>
                    <button type="button">Button</button>
                    &nbsp;
                    <button type="submit">Submit</button>
                    &nbsp;
                    <button type="reset">Reset</button>
                </tr>
                </table>
            </td>
            </tr>
        </table>
        </form>
    </body>
    </html>

<img src="Assets/form.png" alt="Contoh-Form" title="Contoh-Form">

# Character Entities (Tambahan)

Terdapat beberapa character entities pada html, karakter tersebut bisa dilihat pada https://www.w3schools.com/html/html_entities.asp.

# CSS(35-42)

CSS atau Cascading Style Sheet merupakan format untuk tata letak halaman web. CSS mengatur bagaimana elemen HTML ditampilkan di layar, dengan kata lain CSS mengatur <em>style</em> atau gaya pada halaman website. CSS dapat mengatur warna elemen, ukuran elemen, posisi elemen, dan lain-lain.