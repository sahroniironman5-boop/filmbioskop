<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>BIOSKOP ID - Pro Mobile</title>
    
    <meta name="theme-color" content="#e50914">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-capable" content="yes">

    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;600&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --primary: #e50914;
            --bg: #0a0a0a;
            --card-bg: #1a1a1a;
        }

        * { 
            margin:0; padding:0; box-sizing:border-box; 
            font-family:'Poppins', sans-serif; 
            -webkit-tap-highlight-color: transparent; 
        }

        body { 
            background: var(--bg); 
            color: #fff; 
            padding-bottom: 80px; 
            overflow-x: hidden;
        }

        header {
            position: fixed; top: 0; width: 100%;
            display: flex; align-items: center;
            padding: 15px 20px; background: rgba(10, 10, 10, 0.95);
            backdrop-filter: blur(15px); z-index: 1000;
            border-bottom: 1px solid #222;
        }
        .logo { color: var(--primary); font-weight: bold; font-size: 1.4rem; margin-right: 15px; cursor: pointer; }

        .search-container { flex: 1; position: relative; }
        .search-container input {
            width: 100%; background: #222; border: none;
            padding: 10px 15px; border-radius: 12px;
            color: #fff; outline: none; font-size: 0.9rem;
            transition: 0.3s;
        }
        .search-container input:focus { background: #333; box-shadow: 0 0 0 2px var(--primary); }

        .hero {
            width: 100%; height: 55vh; margin-top: 60px;
            background: linear-gradient(to top, var(--bg), transparent), 
                        url('https://wallpaperaccess.com/full/329583.jpg') center/cover;
            display: flex; flex-direction: column; justify-content: flex-end;
            padding: 25px; transition: 0.5s;
        }
        .hero h1 { font-size: 1.8rem; margin-bottom: 5px; }

        .container { padding: 20px; }
        .section-header { margin-bottom: 15px; }
        .section-header h2 { font-size: 1.1rem; border-left: 4px solid var(--primary); padding-left: 10px; }

        .movie-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
            gap: 15px;
        }

        .card {
            background: var(--card-bg); border-radius: 15px; 
            overflow: hidden; transition: 0.3s;
        }
        .card-title {
    /* ... kode lainnya ... */
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
    /* Tambahan standar (opsional) */
    line-clamp: 2; 
}
        .btn-play {
            width: 100%; background: var(--primary); color: #fff;
            border: none; padding: 8px; border-radius: 8px;
            font-weight: bold; cursor: pointer; font-size: 0.8rem;
        }

        .player-modal {
            position: fixed; top:0; left:0; width:100%; height:100%;
            background: #000; z-index: 2000; display: none;
            flex-direction: column;
        }
        .player-header { padding: 15px; display: flex; align-items: center; background: #111; }
        .back-btn { font-size: 1.2rem; cursor: pointer; margin-right: 15px; }
        iframe { width: 100%; flex: 1; border: none; }

        .bottom-nav {
            position: fixed; bottom: 0; width: 100%;
            background: rgba(20, 20, 20, 0.98); border-top: 1px solid #333;
            display: flex; justify-content: space-around; padding: 12px 0;
            z-index: 1000;
        }
        .nav-item { color: #777; text-align: center; font-size: 0.7rem; cursor: pointer; }
        .nav-item.active { color: var(--primary); }
        .nav-item span { font-size: 1.3rem; display: block; }

        #loader { text-align: center; padding: 20px; display: none; }
        .spinner {
            width: 40px; height: 40px; border: 4px solid #333;
            border-top: 4px solid var(--primary); border-radius: 50%;
            animation: spin 1s linear infinite; margin: auto;
        }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

        @media (min-width: 768px) {
            .movie-grid { grid-template-columns: repeat(auto-fill, minmax(180px, 1fr)); }
        }
    </style>
</head>
<body>

<header>
    <div class="logo" onclick="refreshPage()">BIOSKOP.ID</div>
    <div class="search-container">
        <input type="text" id="searchInput" placeholder="Cari film atau genre...">
    </div>
</header>

<div id="homeView">
    <div class="hero" id="heroBanner">
        <div id="heroContent" style="background: rgba(0,0,0,0.6); padding: 15px; border-radius: 15px; backdrop-filter: blur(5px); width: fit-content; display:none;">
            <p style="font-size: 0.8rem; color: var(--primary);">Trending Sekarang</p>
            <h1 id="heroTitle">Memuat...</h1>
            <button id="heroBtn" class="btn-play" style="width: 120px; margin-top: 10px;">Tonton</button>
        </div>
    </div>

    <div class="container">
        <div class="section-header">
            <h2 id="sectionTitle">Semua Film</h2>
        </div>
        
        <div id="loader"><div class="spinner"></div><p style="margin-top:10px">Narik data dari Google Sheets...</p></div>
        <div class="movie-grid" id="movieList"></div>
    </div>
</div>

<div class="player-modal" id="playerModal">
    <div class="player-header">
        <span class="back-btn" onclick="closePlayer()">← Kembali</span>
        <span id="videoTitle" style="font-weight: 600; font-size: 0.9rem;">Memutar Video</span>
    </div>
    <iframe id="mainVideo" src="" allowfullscreen></iframe>
</div>

<div class="bottom-nav">
    <div class="nav-item active" onclick="refreshPage()">
        <span>🏠</span>Beranda
    </div>
    <div class="nav-item" onclick="filterGenre('action', event)">
        <span>🎬</span>Action
    </div>
    <div class="nav-item" onclick="filterGenre('horror', event)">
        <span>👻</span>Horror
    </div>
    <div class="nav-item" onclick="alert('Segera Hadir!')">
        <span>👤</span>Profil
    </div>
</div>

<script>
    let database = [];
    // LINK CSV GOOGLE SHEETS LO
    const scriptURL = "https://docs.google.com/spreadsheets/d/e/2PACX-1vTVswbMW-2vgDrt6IqCKaYWO2RUNxy-sncQfPm5YKUIKFgKMwPcBeUsfhSCJS3o6rnMqvCnkxcK6c61/pub?output=csv"; 

    const movieList = document.getElementById('movieList');
    const searchInput = document.getElementById('searchInput');
    const sectionTitle = document.getElementById('sectionTitle');
    const heroBanner = document.getElementById('heroBanner');
    const loader = document.getElementById('loader');

    // FUNGSI KONVERSI CSV KE JSON (Karena link lo formatnya CSV)
    function csvToJSON(csv) {
        const lines = csv.split("\n");
        const result = [];
        const headers = lines[0].split(",");

        for (let i = 1; i < lines.length; i++) {
            if (!lines[i]) continue;
            const obj = {};
            const currentline = lines[i].split(",");

            headers.forEach((header, s) => {
                obj[header.trim()] = currentline[s].trim();
            });
            result.push(obj);
        }
        return result;
    }

    async function loadData() {
        try {
            loader.style.display = "block";
            const response = await fetch(scriptURL);
            const csvText = await response.text();
            database = csvToJSON(csvText);
            
            loader.style.display = "none";
            render(database);
            
            if(database.length > 0) {
                document.getElementById('heroContent').style.display = "block";
                document.getElementById('heroTitle').innerText = database[0].title;
                document.getElementById('heroBanner').style.backgroundImage = `linear-gradient(to top, var(--bg), transparent), url('${database[0].img}')`;
                document.getElementById('heroBtn').onclick = () => openPlayer(database[0].url, database[0].title);
            }
        } catch (err) {
            loader.style.display = "none";
            sectionTitle.innerText = "Gagal Ambil Data CSV, Bre!";
            console.error(err);
        }
    }

    function render(data) {
        movieList.innerHTML = "";
        if (data.length === 0) {
            movieList.innerHTML = "<p style='grid-column: 1/-1; text-align: center; padding: 20px; opacity: 0.5;'>Film gak ketemu...</p>";
            return;
        }
        data.forEach(m => {
            movieList.innerHTML += `
                <div class="card">
                    <img src="${m.img}" alt="${m.title}" onerror="this.src='https://via.placeholder.com/150x210?text=Poster+Error'">
                    <div class="card-info">
                        <div class="card-title">${m.title}</div>
                        <button class="btn-play" onclick="openPlayer('${m.url}', '${m.title}')">TONTON</button>
                    </div>
                </div>
            `;
        });
    }

    searchInput.addEventListener('input', (e) => {
        const query = e.target.value.toLowerCase();
        const filtered = database.filter(f => 
            f.title.toLowerCase().includes(query) || 
            (f.genre && f.genre.toLowerCase().includes(query))
        );
        
        heroBanner.style.display = query !== "" ? "none" : "flex";
        sectionTitle.innerText = query !== "" ? "Hasil Cari: " + query : "Semua Film";
        render(filtered);
    });

    function filterGenre(g, e) {
        const filtered = database.filter(f => f.genre && f.genre.toLowerCase().trim() === g.toLowerCase());
        heroBanner.style.display = "none";
        sectionTitle.innerText = "Genre: " + g.toUpperCase();
        render(filtered);
        window.scrollTo({top: 0, behavior: 'smooth'});
        
        document.querySelectorAll('.nav-item').forEach(el => el.classList.remove('active'));
        if(e) e.currentTarget.classList.add('active');
    }

    function openPlayer(url, title) {
        const playerModal = document.getElementById('playerModal');
        const mainVideo = document.getElementById('mainVideo');
        playerModal.style.display = "flex";
        mainVideo.src = url;
        document.getElementById('videoTitle').innerText = title;
        document.body.style.overflow = "hidden";
    }

    function closePlayer() {
        document.getElementById('playerModal').style.display = "none";
        document.getElementById('mainVideo').src = "";
        document.body.style.overflow = "auto";
    }

    function refreshPage() {
        location.reload();
    }

    loadData();
</script>

</body>
</html>
