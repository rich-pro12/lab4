# CODE HTML 
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Layout Sederhana Responsif</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div id="container">
      <header>
        <h1>Layout Sederhana</h1>
      </header>
      <nav>
        <a href="#" class="active">Home</a>
        <a href="#">Artikel</a>
        <a href="#">About</a>
        <a href="#">Kontak</a>
      </nav>

      <section id="hero">
        <h1>Hello World!</h1>
        <p>
          Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum
          lorem elit, iaculis innisl volutpat, malesuada tincidunt arcu. Proin
          in leo fringilla, vestibulum mi porta, faucibus felis. Integer
          pharetra est nunc, nec pretium nunc pretium ac.
        </p>
        <a href="#" class="btn">Learn more &raquo;</a>
      </section>

      <section id="wrapper">
        <section id="main">
          <div class="row">
            <div class="box">
              <div class="image-circle" style="background-color: #e98236;">
                120 x 120
              </div>
              <h3>Heading</h3>
              <p>
                Donec sed odio dui. Etiam porta sem malesuada magna mollis
                euismod.
              </p>
              <a href="#" class="btn">View detail</a>
            </div>
            
            <div class="box">
              <div class="image-circle" style="background-color: #428bca;">
                120 x 120
              </div>
              <h3>Heading</h3>
              <p>
                Donec sed odio dui. Etiam porta sem malesuada magna mollis
                euismod.
              </p>
              <a href="#" class="btn">View detail</a>
            </div>
            
            <div class="box">
              <div class="image-circle" style="background-color: #5cb85c;">
                120 x 120
              </div>
              <h3>Heading</h3>
              <p>
                Donec sed odio dui. Etiam porta sem malesuada magna mollis
                euismod.
              </p>
              <a href="#" class="btn">View detail</a>
            </div>
          </div>
          
          <hr class="divider" />

          <article class="entry">
            <h2>First featurette heading.</h2>
            <img 
              src="https://dummyimage.com/150/7b8a70/fff.png" 
              alt="Featurette Image"
              class="left-img" 
            />
            <p>
              Lorem ipsum dolor sit amet, consectetur adipiscing elit.
              Vestibulum lorem elit, iaculis in nisl volutpat, malesuada
              tincidunt arcu. Proin in leo fringilla, vestibulum mi porta,
              faucibus felis. Integer pharetra est nunc, nec pretium nunc
              pretium ac.
            </p>
            <p>
              Vestibulum lorem elit, iaculis in nisl volutpat, malesuada tincidunt arcu. Proin in leo fringilla, vestibulum mi porta, faucibus felis.
            </p>
          </article>
          
          <hr class="divider" />

          <article class="entry">
            <h2>First featurette heading.</h2>
            <img
              src="https://dummyimage.com/150/7b8a70/fff.png"
              alt="Featurette Image"
              class="right-img"
            />
            <p>
              Lorem ipsum dolor sit amet, consectetur adipiscing elit.
              Vestibulum lorem elit, iaculis in nisl volutpat, malesuada
              tincidunt arcu. Proin in leo fringilla, vestibulum mi porta,
              faucibus felis. Integer pharetra est nunc, nec pretium nunc
              pretium ac.
            </p>
            <p>
              Vestibulum lorem elit, iaculis in nisl volutpat, malesuada tincidunt arcu. Proin in leo fringilla, vestibulum mi porta, faucibus felis.
            </p>
          </article>
        </section>

        <aside id="sidebar">
          <div class="widget-box">
            <h3 class="title">Widget Header</h3>
            <ul>
              <li><a href="#">Widget Link</a></li>
              <li><a href="#">Widget Link</a></li>
              <li><a href="#">Widget Link</a></li>
              <li><a href="#">Widget Link</a></li>
              <li><a href="#">Widget Link</a></li>
            </ul>
          </div>
          <div class="widget-box">
            <h3 class="title">Widget Text</h3>
            <p>
              Vestibulum lorem elit, iaculis in nisl volutpat, malesuada
              tincidunt arcu. Proin in leo fringilla, vestibulum mi porta,
              faucibus felis. Integer pharetra est nunc, nec pretium nunc
              pretium ac.
            </p>
          </div>
        </aside>
      </section>

      <footer>
        <p>&copy; 2021 - Universitas Pelita Bangsa</p>
      </footer>
    </div>
  </body>
</html>

# Layout Sederhana HTML/CSS (Bootstrap-inspired)

Proyek ini adalah implementasi sederhana dari layout dasar web menggunakan HTML murni dan CSS, meniru struktur tiga kolom di atas (*circles*) dan dua *featurette* (gambar dan teks bersebelahan) yang umum ditemukan dalam template modern.

## Struktur Proyek

- **`index.html`**: Berisi struktur halaman, termasuk navigasi, hero section, tiga kolom utama, dua featurette, sidebar, dan footer.
- **`style.css`**: Berisi semua styling, layout menggunakan `float`, *clearfix*, pengaturan font, dan styling elemen-elemen seperti tombol dan widget.

## Fitur Utama

- **Layout Kolom**: Menggunakan teknik `float` dan `box-sizing: border-box` untuk membuat layout dua kolom (`#main` dan `#sidebar`) dan tiga kolom (`.row > .box`).
- **Komponen**: Implementasi widget sidebar, tombol (`.btn`), dan lingkaran (`.image-circle`).
- **Featurettes**: Contoh penggunaan `float: left` dan `float: right` untuk memposisikan gambar di sebelah teks.

