<!DOCTYPE html>
<html lang="id">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Tisya's Little Universe</title>

    <style>

        /* PENGATURAN DASAR */
        body {
            font-family: Arial, sans-serif;
            background-color: #F8F4F8;
            color: #554B5D;
            margin: 0;
            padding: 0;
            line-height: 1.7;
        }

        /* MENU NAVIGASI */
        nav {
            background-color: #E9DFF0;
            padding: 18px;
            text-align: center;
        }

        nav a {
            color: #695675;
            text-decoration: none;
            margin: 10px;
            font-weight: bold;
        }

        /* KONTEN WEBSITE */
        .container {
            max-width: 950px;
            margin: auto;
            padding: 25px;
        }

        .card {
            background-color: white;
            padding: 25px;
            margin-bottom: 25px;
            border-radius: 16px;
            box-shadow: 0 3px 12px #DDD2E0;
        }

        h1, h2 {
            color: #90769F;
        }

        h3 {
            color: #AA91B3;
        }

        /* TOMBOL */
        .button {
            display: inline-block;
            background-color: #DCCCE7;
            color: #554B5D;
            padding: 10px 22px;
            border-radius: 25px;
            text-decoration: none;
        }

        /* GALERI FOTO */
        .gallery {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }

        .gallery img {
            width: 30%;
            min-width: 180px;
            height: 200px;
            object-fit: cover;
            border-radius: 13px;
        }

        /* DAFTAR */
        li {
            margin-bottom: 8px;
        }

        /* TABEL */
        table {
            width: 100%;
            border-collapse: collapse;
        }

        th, td {
            border: 1px solid #E5DCEB;
            padding: 12px;
            text-align: left;
        }

        th {
            background-color: #EDE5F1;
            color: #655574;
        }

        /* MEDIA SOSIAL */
        .social a {
            display: inline-block;
            background-color: #F0E8F2;
            color: #695675;
            text-decoration: none;
            padding: 9px 16px;
            border-radius: 20px;
            margin: 5px;
        }

        /* FORMULIR */
        input, textarea {
            width: 100%;
            padding: 12px;
            margin: 8px 0 15px;
            border: 1px solid #DCCFE2;
            border-radius: 8px;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        button {
            background-color: #BBA6CA;
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 10px;
            cursor: pointer;
        }

        /* BAGIAN BAWAH */
        footer {
            background-color: #E9DFF0;
            text-align: center;
            padding: 20px;
            color: #655574;
        }

        /* TAMPILAN HP */
        @media (max-width: 600px) {

            .container {
                padding: 12px;
            }

            .gallery img {
                width: 100%;
            }

            nav a {
                display: inline-block;
            }
        }

    </style>
</head>

<body>

    <!-- MENU UTAMA -->
    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#gallery">Gallery</a>
        <a href="#portfolio">Portfolio</a>
        <a href="#contact">Contact</a>
    </nav>

    <div class="container">

        <!-- HALAMAN PEMBUKA -->
        <div class="card" id="home">

            <p>WELCOME TO MY LITTLE WORLD ♡</p>

            <h1>Hello, I'm Tisya!</h1>

            <h3>A Student, A Dreamer, A Future Technologist.</h3>

            <p>
                Welcome to my personal space!
                Tempat saya berbagi cerita, perjalanan belajar,
                kreativitas, dan ketertarikan terhadap dunia teknologi.
            </p>

            <a href="#about" class="button">
                Discover More
            </a>

        </div>


        <!-- PROFIL PRIBADI -->
        <div class="card" id="about">

            <h2>About Me ♡</h2>

            <p>
                Halo! Nama saya Victory Annisa Albatrizya.
               ga panas ga dingin UIN
            </p>

            <p>
                Saya suka semua hal dan belajar walaupun masih oon hehe
            </p>

            <p><b>Nama:</b> Victory Annisa Albatrizya</p>

            <p><b>NIM:</b> 60200126175</p>

            <p><b>Kelas:</b> E</p>

            <p><b>Program Studi:</b> Teknik Informatika</p>

            <p><b>Universitas:</b> UIN Alauddin Makassar</p>

        </div>


        <!-- GALERI FOTO -->
        <div class="card" id="gallery">

            <h2>My Little Gallery ✿</h2>

            <p>
                Three little pieces of my world.
                Belajar, berkarya, dan terus berkembang.
            </p>

            <div class="gallery">

                <img
                src="c:\Users\THINKPAD\OneDrive\Pictures\WhatsApp Image 2026-12-07 at 10.05.06 PM.jpeg"
                alt="Workspace teknologi">

                <img
                src="c:\Users\THINKPAD\OneDrive\Pictures\WhatsApp Image 2026-12-07 at 9.54.14 PM.jpeg"
                alt="Buku dan kegiatan menulis">

                <img
                src="c:\Users\THINKPAD\OneDrive\Pictures\WhatsApp Image 2026-12-07 at 9.54.14 PM (1).jpeg"
                alt="Teknologi dan pembelajaran digital">

            </div>

        </div>


        <!-- AKTIVITAS DAN MINAT -->
        <div class="card">

            <h2>My Interests & Activities</h2>

            <p>
                Beberapa bidang yang ingin saya pelajari
                dan kembangkan:
            </p>

            <ul>

                <li>Traveling & Exploring New Places</li>

                <li> Game Ml & Roblox</li>

                <li>Sleep & Relaxation</li>
                   
                <li>Reading</li>

                <li>Chess</li>

            </ul>

        </div>


        <!-- PORTOFOLIO -->
        <div class="card" id="portfolio">

            <h2>My Learning Journey</h2>

            <p>
                Perjalanan saya dalam mempelajari
                berbagai bidang pengetahuan dan teknologi.
            </p>

            <table>

                <tr>
                    <th>No.</th>
                    <th>Kesukaan</th>
                    <th>Tujuan</th>
                </tr>

                <tr>
                    <td>1</td>
                    <td>Good Pizza Great Pizza</td>
                    <td>Lvl 100%</td>
                </tr>

                <tr>
                    <td>2</td>
                    <td>Roblox</td>
                    <td>Pro Player Hengker</td>
                </tr>

                <tr>
                    <td>3</td>
                    <td>Mobile Legend</td>
                    <td>mauu imoo, Masih Honor tp jago</td>
                </tr>

                <tr>
                    <td>4</td>
                    <td>English</td>
                    <td>Meningkatkan kemampuan bahasa karena aku suka meme</td>
                </tr>

            </table>

        </div>


        <!-- MEDIA SOSIAL -->
        <div class="card">

            <h2>Find Me Around The Internet ♡</h2>

            <p>
                Let's connect, share ideas, and grow together!
            </p>

            <div class="social">

                <a href="https://www.instagram.com/tisyaaah/"
                target="_blank">Instagram</a>

                <a href="https://www.tiktok.com/@tisyaahh"
                target="_blank">TikTok</a>

                <a href="https://bump.app/p/pIICRU6QoMygZ"
                target="_blank">Bump</a>

                 <a href="https://www.roblox.com/@tsyhzky_cans"
                target="_blank">Roblox</a>
            
            </div>

        </div>


        <!-- FORMULIR KONTAK -->
        <div class="card" id="contact">

            <h2>Let's Connect ♡</h2>

            <p>
                Have something to share?
                Silakan isi formulir ya ntikku.
            </p>

            <form>

                <div>

                    <label>Nama:</label>

                    <input
                    type="text"
                    name="nama"
                    placeholder="Masukkan nama">

                </div>

                <div>

                    <label>NIM:</label>

                    <input
                    type="text"
                    name="nim"
                    placeholder="Masukkan NIM">

                </div>

                <div>

                    <label>Kelas:</label>

                    <input
                    type="text"
                    name="kelas"
                    placeholder="Masukkan kelas">

                </div>

                <div>

                    <label>Pesan:</label>

                    <textarea
                    name="pesan cinta"
                    rows="5"
                    placeholder="Tuliskan pesan di sini..."></textarea>

                </div>

                <button type="submit">
                    Send Message ♡
                </button>

            </form>

        </div>

    </div>


    <!-- FOOTER -->
    <footer>

        <p>Made with love by Tisya ♡</p>

        <p>
            © 2026 Tisya's Little Universe.
            All Rights Reserved.
        </p>

        <p>Keep Learning, Keep Growing.</p>

    </footer>

</body>
</html>
