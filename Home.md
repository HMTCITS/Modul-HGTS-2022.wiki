Welcome to the Modul-HGTS-2022 wiki!
# Teknologi Informasi (4-8)

<ul type="disc">
    <li>Software Development</li>
    <ul type="circle">
        <li>Apple Development</li>
        <li>Web Development</li>
        <ul type="square">
            <li>Front-End Developer: Bertugas megatur bagian website yang terlihat oleh user, termasuk UX (User Experience) dan UI (User Interface).</li>
            <li>Back-End Developer: Bertugas mengatur elemen dibelakang layar, misalnya server database. Back-end developer biasa nya menggunakan bahasa programming server-side seperti PHP, Ruby, Phyton, Java, dll untuk membangun aplikasi dan tools seperti MySQL, Oracle, dan server SQL.</li>
            <li>Fullstack Developer: Bekerja secara cross-functional yaitu front-end maupun back-end.</li>
            <li>Dev Ops Engineer: Dev ops sendiri memiliki arti serangkaian praktik yang mengotomatisasi proses antara pengembangan aplikasi dan tim pengembang, hal ini dilakukan agar mereka dapat melakukan proses build, test dan release software lebih cepat dan lebih handal. Salah satu tugas dev ops yaitu melakukan update produk yang kecil dan cepat.</li>
        </ul>
        <li>Android Development</li>
        <li>Games Development</li>
        <li>Dekstop Development</li>
        <li>Embeded Development</li>
        <li>Cloud Development</li>
    </ul>
    <li>Games</li>
    <li>Keamanan Siber</li>
    <li>Sistem Informasi</li>
    <li>Bahasa Pemograman</li>
    <li>Jaringan Komputer</li>
    <li>Multimedia</li>
    <li>Algoritma & Teori</li>
    <li>UI & UX</li>
    <li>Internet of Things</li>
    <li>Data Scientist</li>
    <li>Kecerdasan Buatan (AI)</li>
</ul>

# HTML CSS & JS (15)

### HTML (Hyper Text Markup Language)

HTML adalah bahasa markup yang digunakan untuk membuat Halaman web. HTML adalah markup yang digunakan untuk mendefinisikan struktur halaman web. Seperti misalnya membuat elemen paragraf, gambar, link dan lain sebagainya. HTML tersusun atas elemen-elemen HTML. Elemen html didefinisikan dengan tag-tag HTML.

### CSS (Cascading Style Sheet)

CSS adalah bahasa yang digunakan untuk mengatur tampilan elemen-elemen HTML. Dengan CSS, kita dapat memberikan warna background, border, mengatur posisi elemen, ukuran font dan lain sebagainya.

### JS (JavaScript)

Javascript adalah bahasa pemrograman (berjalan pada web browser) yang digunakan untuk membuat halaman web yang lebih interaktif. Beberapa fungsi yang bisa anda tambahkan menggunakan Javascript seperti misalnya menampilkan elemen tertentu hanya pada browser tertentu saja, membuat fitur yang memungkinkan pengguna untuk dapat menyesuaikan ukuran font pada blog, dan lain sebagainya.

# Evolusi Website (16)

#### Youtube

##### 2005

<img src="https://www.versionmuseum.com/images/websites/youtube-website/webp/youtube-website%5E2005%5Ehomepage.webp" alt="Gambar-Youtube-2005" title="Gambar-Youtube-2005" width="700">

##### 2012

<img src="https://www.versionmuseum.com/images/websites/youtube-website/webp/youtube-website%5E2012%5Ehomepage.webp" alt="Gambar-Youtube-2005" title="Gambar-Youtube-2005" width="700">

##### 2019

<img src="https://www.versionmuseum.com/images/websites/youtube-website/webp/youtube-website%5E2019%5Ehomepage.webp" alt="Gambar-Youtube-2005" title="Gambar-Youtube-2005" width="700">

Referensi: https://www.versionmuseum.com/

# Text Editor (18)

Notepad++

<img src="https://notepad-plus-plus.org/images/logo.svg" alt="Gambar-Youtube-2005" title="Gambar-Youtube-2005" width="200">

Visual Studio Code

<img src="https://storage.googleapis.com/kotakode-prod-public/images/8b5b4ffa-a442-40b0-8e98-01a8c967a1bf-vscode.png" alt="Gambar-Youtube-2005" title="Gambar-Youtube-2005" width="200">

Sublime Text

<img src="https://cdn.worldvectorlogo.com/logos/sublime-text.svg" alt="Gambar-Youtube-2005" title="Gambar-Youtube-2005" width="200">

Atom

<img src="https://www.nesabamedia.com/wp-content/uploads/2019/08/Atom-Logo-1.png" alt="Gambar-Youtube-2005" title="Gambar-Youtube-2005" width="200">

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

### Evolusi CSS

- 1994

<img src="https://www.versionmuseum.com/images/websites/microsoft-website/microsoft-website%5E1994%5Ehomepage.gif" alt="Evolusi-CSS" title="Evolusi-CSS" width="500">

- 2002

<img src="https://www.versionmuseum.com/images/websites/microsoft-website/microsoft-website%5E2002%5Ehomepage.jpg" alt="Evolusi-CSS" title="Evolusi-CSS" width="500">

- 2019

<img src="https://www.versionmuseum.com/images/websites/microsoft-website/microsoft-website%5E2019%5Ehomepage.jpg" alt="Evolusi-CSS" title="Evolusi-CSS" width="500">

Source = https://www.versionmuseum.com/

### Fungsi CSS

- Aturan yang digunakan untuk menampilkan elemen atau tag HTML
- Dibuat terpisah dengan file HTML
- Bertujuan untuk memisahkan konten dan style

Satu CSS dapat digunakan untuk banyak halaman HTML.

<img src="Assets/CSS.png" alt="Evolusi-CSS" title="Evolusi-CSS" width="500">

Satu halaman HTML dapat terlihat berbeda jika menggunakan CSS yang berbeda, contohnya dapat dilihat di <em>url</em> berikut: http://www.csszengarden.com/.

### Anatomi CSS

```css
selector {
  property: value;
}
```

Contoh,

```css
h1 {
  color: blue;
}
```

Contoh dengan properti yang lebih banyak,

```css
h1 {
  font-family: "Fredooka One", Arial;
  text-align: center;
  font-size: blue;
  color: red;
}
```

CSS memiliki banyak properti, dan masing-masing properti memiliki banyak value. Berikut ini referensi masing-masing properti dan valuenya: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference.

### Cara Menempatkan CSS
terdapat 3 cara untuk menempatkan CSS untuk HTML kita, antara lain:
1. Embed / Internal <br>
Embed atau internal CSS ini dilakukan dengan menambahkan tag `<style>...</style>` pada bagian `head` HTML. Contoh:
<img width="536" alt="image" src="https://user-images.githubusercontent.com/111165036/190846265-f5923704-be8e-4a88-8467-b75af96ef192.png">

2. Inline <br>
Inline dilakukan dengan menambahkan attribut `style` pada tag HTML yang ingin diberikan CSS. Contoh:
<img width="502" alt="image" src="https://user-images.githubusercontent.com/111165036/190846389-1b19fe0a-07d3-4d7c-acc6-910bcc48565b.png">

3. External <br>
Penambahan CSS pada HTML dengan cara external akan dilakukan dengan mengaitkan file `.css` kita pada file `.html` menggunakan tag `<link>...</link>` pada bagian `head` HTML kita. Contoh:

- isi dari `index.html`
<img width="548" alt="image" src="https://user-images.githubusercontent.com/111165036/190846434-a24435d8-7538-4e78-81b6-9c2d88753831.png">

- isi dari `style.css`
<img width="548" alt="image" src="https://user-images.githubusercontent.com/111165036/190846460-311be2bc-0bff-48a4-a48b-d83de33eac41.png">

> Dalam contoh `external` di atas kita mengaitkan file `index.html` kita pada file `style.css` yang berada pada satu folder

### Font Styling
- Font-Family
Mengatur `jenis` font yang digunakan.<br>
```
    <p style="font-family: 'Courier New', Courier, monospace;">
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
    <p>
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
```
> Hasil:
<img width="727" alt="image" src="https://user-images.githubusercontent.com/111165036/190848002-557a35bf-2398-413d-97fa-0902da8152f6.png">

- Font-Size <br>
Mengatur `ukuran` font. Satuan yang digunakan dalam properti ini adalah px, %, dan em.
```
    <p style="font-size: large;">
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
    <p>
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
```
> Hasil:
<img width="723" alt="image" src="https://user-images.githubusercontent.com/111165036/190848650-06351787-696f-4cf3-a839-af211f35e3e3.png">

- Font-Weight <br>
Mengatur `ketebalan` font. Contoh value yang dapat diisi dalam properti ini adalah lighter, normal, angka 100-900, bold, dan bolder.
```
    <p style="font-weight: 700;">
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
    <p>
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
```
> Hasil:
<img width="717" alt="image" src="https://user-images.githubusercontent.com/111165036/190848159-87004e68-6d8f-466d-b003-68e1106c7cab.png">

- Font-Variant <br>
Mengubah font menjadi `small-caps`. Contoh value dalam properti ini adalah normal dan small-caps
```
    <p style="font-variant: small-caps;">
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
    <p>
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
```
> Hasil:
<img width="703" alt="image" src="https://user-images.githubusercontent.com/111165036/190848246-058a5569-0a79-47b1-b67b-de865cbd8852.png">

- Font-Style<br>
Mengubah font menjadi bercetak `miring`. Contoh value lain yang dapat diisi dalam properti ini adalah normal dan oblique.
```
    <p style="font-style: italic;">
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
    <p>
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
```
> Hasil:
<img width="710" alt="image" src="https://user-images.githubusercontent.com/111165036/190848277-c40c2294-779a-4fa1-b50d-93d4d172fcbf.png">

- Line Height<br>
Mengatur `spasi` antar baris. Selain ditulis dengan angka, kita dapat juga menggunakan value normal, satuan px, dan satuan em.
```
    <p style="line-height: 4;">
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
    <p>
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
```
> Hasil:
<img width="716" alt="image" src="https://user-images.githubusercontent.com/111165036/190848303-af68510f-a745-4fdb-821b-ff53bbcb9de6.png">

### Text Styling
#### Komentar
Pemberian komentar dapat sangat bermanfaat untuk memahami kode yang kita tulis. Kita dapat dengan mudah membuat komentar dengan shortcut `ctrl`+`/`.
```
    <!-- INI JUDUL HALAMAN -->
    <title>Blog Pribadi</title>
```
#### Color
properti color digunakan untuk menspesifikkan warna teks. Terdapat 3 cara untuk menunjukkan warnanya, yakni nama warna (red, yellow, dll), hexadecimal (#ffffff, #ededed), dan RGB (rgb(0,50,175)). Contoh:
```
<h1 style="color: red;">HELLO WORLD!</h1>
```
>Hasil:
<img width="202" alt="image" src="https://user-images.githubusercontent.com/111165036/190849162-5e50841c-a5be-474b-bd1a-0358fd58e17c.png">

#### Text-Align
Digunakan untuk mengatur format paragraf / teks, seperti menjadi rata kiri, kanan, tengah, ataupun kanan-kiri. Contoh:
```
    <p style="text-align: center;">Lorem ipsum dolor sit amet consectetur adipisicing elit. Voluptatibus eaque autem quas! Nam nihil ipsum reprehenderit eum eos officia unde ab, similique tenetur maiores quod odio neque nesciunt, impedit quia optio accusantium necessitatibus nisi corporis quidem deserunt laudantium. Non, ea excepturi? Illo impedit velit adipisci, eaque, ullam doloremque commodi, iure quod voluptatem provident nobis perspiciatis odit distinctio sequi itaque fugiat similique nesciunt quo architecto accus</p>
    <p style="text-align: justify;">Lorem ipsum dolor sit amet consectetur adipisicing elit. Voluptatibus eaque autem quas! Nam nihil ipsum reprehenderit eum eos officia unde ab, similique tenetur maiores quod odio neque nesciunt, impedit quia optio accusantium necessitatibus nisi corporis quidem deserunt laudantium. Non, ea excepturi? Illo impedit velit adipisci, eaque, ullam doloremque commodi, iure quod voluptatem provident nobis perspiciatis odit distinctio sequi itaque fugiat similique nesciunt quo architecto accus</p>
    <p style="text-align: left;">Lorem ipsum dolor sit amet consectetur adipisicing elit. Voluptatibus eaque autem quas! Nam nihil ipsum reprehenderit eum eos officia unde ab, similique tenetur maiores quod odio neque nesciunt, impedit quia optio accusantium necessitatibus nisi corporis quidem deserunt laudantium. Non, ea excepturi? Illo impedit velit adipisci, eaque, ullam doloremque commodi, iure quod voluptatem provident nobis perspiciatis odit distinctio sequi itaque fugiat similique nesciunt quo architecto accus</p>
    <p style="text-align: right;">Lorem ipsum dolor sit amet consectetur adipisicing elit. Voluptatibus eaque autem quas! Nam nihil ipsum reprehenderit eum eos officia unde ab, similique tenetur maiores quod odio neque nesciunt, impedit quia optio accusantium necessitatibus nisi corporis quidem deserunt laudantium. Non, ea excepturi? Illo impedit velit adipisci, eaque, ullam doloremque commodi, iure quod voluptatem provident nobis perspiciatis odit distinctio sequi itaque fugiat similique nesciunt quo architecto accus</p>
```
>Hasil:
<img width="731" alt="image" src="https://user-images.githubusercontent.com/111165036/190849298-fbcef9c5-d290-41d1-968a-f3dacff43808.png">

#### Text-Indent
Digunakan untuk memberi indentasi pada paragraf / teks. Value dalam properti ini bisa dalam satuan px atau %.
```
    <p style="text-indent: 100px;">
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
    <p>
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
```
>Hasil:
<img width="715" alt="image" src="https://user-images.githubusercontent.com/111165036/190849525-515e19a8-f472-4fd7-b6d1-79e7ae77f213.png">

#### Text-Decoration
Mengatur dekorasi pada teks, seperti garis bawah, garis tengah, dll. Contoh:
```
    <p style="text-decoration: underline;">
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
    <p style="text-decoration: line-through;">
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
```
>Hasil:
<img width="718" alt="image" src="https://user-images.githubusercontent.com/111165036/190849487-a5d407ad-2b2d-479b-a983-0d5c31affb1d.png">

#### Text-Transform
Mengubah jenis huruf menjadi huruf kapital / tidak kapital
```
    <p style="text-transform: capitalize;">
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
    <p style="text-transform:lowercase;">
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
```
>Hasil:
<img width="728" alt="image" src="https://user-images.githubusercontent.com/111165036/190849632-e35f59d6-ed15-4b23-83bd-3f0281396abb.png">

#### Letter-Spacing
Mengatur spasi antar huruf. Properti ini dapat diisi dengan value normal ataupun angka dengan satuan px.
```
    <p style="letter-spacing: 10px;">
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
    <p>
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
```
>Hasil:
<img width="724" alt="image" src="https://user-images.githubusercontent.com/111165036/190849694-ec6da650-5e88-4780-9435-e1c0f4e25541.png">

#### Word-Spacing
Mengatur spasi antar kata. Kita dapat menggunakan value normal ataupun angka dengan satuan px, seperti contoh di bawah
```
    <p style="word-spacing: 10px;">
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
    <p>
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
```
>Hasil:
<img width="729" alt="image" src="https://user-images.githubusercontent.com/111165036/190849716-54ff82ed-fc79-4f5d-9632-2450ecc1705b.png">

### CSS Background
#### Background-Color
Mengatur warna pada background.
```
    <p style="background-color: red;">
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
```
>Hasil:
<img width="728" alt="image" src="https://user-images.githubusercontent.com/111165036/190850245-100732ba-874f-48ff-aad8-f804357192c7.png">

#### Background-Image
Mengatur gambar yang akan digunakan pada background. file `background_bahan.jpg` dapat didownload pada file yang terlampir pada modul.
```
    <p style="background-image: url('background_bahan.jpg'); height: 100px;">
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
```
>Hasil:
<img width="726" alt="image" src="https://user-images.githubusercontent.com/111165036/190850375-393c9c0b-6813-43ff-8a69-43422f56ae7b.png">

#### Background-Position
Mengatur posisi gambar pada background
```
    <p style="background-image: url('background_bahan.jpg'); height: 100px; background-position: center;">
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
    <p>
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
```
>Hasil:
<img width="731" alt="image" src="https://user-images.githubusercontent.com/111165036/190850428-e4db7f8b-5717-44f4-93d2-5e73a79e6b81.png">

#### Background-Repeat
Mengatur jenis pengulangan gambar pada background
```
<body  style="background-image: url('background_bahan.jpg'); height: 100px; background-position: center; background-repeat: repeat; color: white;">
    <p">
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>
    <p>
        Lorem ipsum dolor sit amet consectetur, adipisicing elit. Deleniti quae quod ipsa ipsum expedita, sunt velit veniam odio molestiae aliquam nam mollitia consequatur voluptatum, 
    </p>

    <h1 style="text-decoration: underlined;">HELLO WORLD!</h1>
</body>
```
>Hasil:
<img width="728" alt="image" src="https://user-images.githubusercontent.com/111165036/190850522-c602f739-009e-46b3-b105-39a0639e4c0d.png">

### CSS Pseudo Class
Pseudo-class di CSS digunakan untuk mendefinisikan keadaan khusus dari suatu elemen. Pseudo-class ini dapat ditulis dengan sintaks berikut: `selector:pesudo-class { property: value; }`. Terdapat banyak Pesudo-class, yakni link, hover, active, visited, dll. Contoh:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>

    <style>
        div {
            background-color: green;
            color: white;
            padding: 25px;
            text-align: center;
        }
        div:hover {
            background-color: blue;
        }
    </style>
</head>
<body>
    <p>Arahkan mouse ke elemen div di bawah ini untuk mengubah warna backgroung:</p>
    <div>Arahkan mouse padaku</div>
</body>
</html>
```
>Hasil: Apabila mouse berada di luar area div, maka akan berwarna hijau. Sedangkan, apabila di dalam area div, maka akan berwarna biru
<img width="732" alt="image" src="https://user-images.githubusercontent.com/111165036/190851375-57765ea9-9712-4653-b36c-27134bca1ff3.png">
<img width="732" alt="image" src="https://user-images.githubusercontent.com/111165036/190851379-8684efe1-f576-49a4-b2bd-facb636f25e8.png">


### CSS Specificity
Jika ada dua atau lebih aturan CSS yang bertentangan dan mengarah ke elemen yang sama, browser akan mengikuti beberapa aturan untuk menentukan mana yang paling spesifik.

Spesifikasi bisa di anggap seperti skor/peringkat untuk menentukan style mana yang akan diterapkan ke dalam suatu elemen.
```
        h1 {
            background-color: blue;
        }
        h1 {
            background-color: red;
        }
```
> Hasil: CSS diatas mengatur background-color untuk tag h1 dengan 2 warna yang berbeda. Dalam hal ini browser akan menampilkan background-color berwarna merah
<img width="728" alt="image" src="https://user-images.githubusercontent.com/111165036/190851502-0faca1d9-8cb5-47d6-8135-5b7de0eb1a9d.png">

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


# Tailwind (66-69)
Sebelum berkenalan dengan tailwind, kamu perlu mengetahui istilah <b>framework</b>. 
Framework merupakan sebuah kerangka kerja yang digunakan untuk mengembangkan website.
Tailwind css adalah css framework yang menawarkan konsep baru dengan konsep utility first di mana kita tidak perlu lagi memikirkan nama kelas untuk komponen HTMLnya.

### Alasan memilih Tailwind
1. Kekinian
2. Lebih sederhana dibandingkan framework CSS lainnya
3. Responsif
4. Component-friendly
5. Didesain untuk disesuaikan

### Cara menginstall Tailwind
Dokumentasi untuk menginstall tailwind bisa dilihat melalui link berikut ini : [DOKUMENTASI](https://tailwindcss.com/docs/installation)

