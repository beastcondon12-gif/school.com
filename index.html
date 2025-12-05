# Generate a combined Movies + Games static website with placeholder images for deployment

import zipfile
from pathlib import Path

site_dir = Path("/mnt/data/movies_games_site")
assets_dir = site_dir / "assets"
site_dir.mkdir(parents=True, exist_ok=True)
assets_dir.mkdir(parents=True, exist_ok=True)

# Placeholder image (tiny PNG)
placeholder_path = assets_dir / "placeholder.png"
placeholder_path.write_bytes(b"\x89PNG\r\n\x1a\n\x00\x00\x00\rIHDR\x00\x00\x00\x10"
                            b"\x00\x00\x00\x10\x08\x06\x00\x00\x00\x1f\xf3\xffa"
                            b"\x00\x00\x00\x0bIDATx\x9ccddbf\xa0\x040Q\xa4\x81"
                            b"\x81\x81\x01\x00\x0c\xfc\x02\xfe\x95\xf1\xdc\xc3"
                            b"\x00\x00\x00\x00IEND\xaeB`\x82")

# List of movies (from user input)
movies_list = [
    "Fast & Furious Presents: Hobbs & Shaw","Home Alone","John Wick","John Wick: Chapter 2",
    "John Wick: Chapter 3","John Wick: Chapter 4","The Fast and the Furious","The Nightmare Before Christmas",
    "Top Gun","Spider-Man","The Amazing Spider-Man 2","Spider-Man: Homecoming","Spider-Man: Far from Home",
    "Spider-Man: No Way Home","The Mask","Kingdom of the Planet of the Apes","The Outsiders",
    "Godzilla vs. Kong","Godzilla: King of the Monsters","Zootopia","Deadpool & Wolverine",
    "Godzilla x Kong: The New Empire","Spider-Man 2","Spider-Man 3","Beavis & Butt-Head Do America",
    "Beavis & Butt-Head Do The Universe","Thor: Ragnarok","The Wild Robot","The Santa Clause 3",
    "Frosty the Snowman","Full Fight Ripped From Netflix Jake Paul vs. Mike Tyson"
]

# List of games (100+ popular games from previous step)
games_list = [
    "Minecraft","Fortnite","Roblox","GTA V","Call of Duty","PUBG","Valorant","Rocket League","Halo Infinite",
    "Fall Guys","Apex Legends","League of Legends","Dota 2","Overwatch","Cyberpunk 2077","Elden Ring","The Witcher 3",
    "Assassin’s Creed","Zelda: Breath of the Wild","Super Mario Odyssey","Animal Crossing","Among Us","Dead by Daylight",
    "The Sims 4","Stardew Valley","Terraria","Diablo IV","God of War","Horizon Forbidden West","Spider-Man PS4",
    "Resident Evil Village","Call of Duty: Warzone","Battlefield 2042","FIFA 24","NBA 2K24","Madden 24","Genshin Impact",
    "Pokemon Scarlet/Violet","Metroid Dread","Splatoon 3","Hollow Knight","Celeste","Hades","Dark Souls III","Sekiro",
    "Forza Horizon 5","Gran Turismo 7","Mario Kart 8 Deluxe","Valorant","League of Legends: Wild Rift","Warframe",
    "Destiny 2","The Legend of Zelda: Twilight Princess","Super Smash Bros. Ultimate","Monster Hunter Rise","Final Fantasy VII Remake",
    "Elder Scrolls V: Skyrim","BioShock Infinite","Fallout 4","Dead Space","Borderlands 3","Far Cry 6","The Last of Us Part II",
    "Control","Ghost of Tsushima","Ratchet & Clank: Rift Apart","It Takes Two","Little Nightmares","Bloodborne","Cuphead",
    "Ori and the Will of the Wisps","Super Mario 3D World","Fire Emblem: Three Houses","Xenoblade Chronicles 3","Tekken 7",
    "Street Fighter V","Mortal Kombat 11","Persona 5 Royal","Yakuza: Like a Dragon","Dying Light 2","Sifu","The Outer Worlds",
    "No Man's Sky","Star Wars Jedi: Fallen Order","FIFA 23","Call of Duty: Modern Warfare II","Red Dead Redemption 2",
    "Halo 5: Guardians","Sea of Thieves","The Division 2","Monster Hunter World","Tetris Effect","Beat Saber","Among Us VR",
    "Overcooked! All You Can Eat","Gang Beasts","Valheim","Rust","ARK: Survival Evolved"
]

# Styles.css
styles_css = """body{font-family:sans-serif;margin:0;padding:0;background:#111;color:#eee}
header{padding:10px;background:#222;text-align:center}
header nav a{color:#eee;text-decoration:none;margin:0 5px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(180px,1fr));gap:12px;margin:20px}
.card{background:#222;padding:10px;border-radius:6px;text-align:center}
.card img{width:100%;height:120px;object-fit:cover;border-radius:4px}
footer{text-align:center;padding:12px;background:#222;margin-top:20px}
"""

# Create main pages: index.html, movies.html, games.html, news.html, gallery.html, contact.html
index_html = """<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Ultimate Entertainment Hub</title>
<link rel="stylesheet" href="styles.css">
</head>
<body>
<header>
<h1>Ultimate Entertainment Hub</h1>
<nav>
<a href="index.html">Home</a> |
<a href="movies.html">Movies</a> |
<a href="games.html">Games</a> |
<a href="news.html">News</a> |
<a href="gallery.html">Gallery</a> |
<a href="contact.html">Contact</a>
</nav>
</header>
<main>
<h2>Featured Movies & Games</h2>
<p>Explore our collection of movies and games!</p>
<div class="grid">
<!-- Featured cards could go here -->
</div>
</main>
<footer><p>© Ultimate Entertainment Hub 2025</p></footer>
</body>
</html>
"""

# Movies page
movies_html = """<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Movies - Ultimate Entertainment Hub</title>
<link rel="stylesheet" href="styles.css">
</head>
<body>
<header>
<h1>Movies</h1>
<nav>
<a href="index.html">Home</a> |
<a href="movies.html">Movies</a> |
<a href="games.html">Games</a> |
<a href="news.html">News</a> |
<a href="gallery.html">Gallery</a> |
<a href="contact.html">Contact</a>
</nav>
</header>
<main>
<h2>All Movies</h2>
<div class="grid">
"""

for movie in movies_list:
    safe_name = movie.replace(" ","_").replace("&","and")
    movies_html += f"""<div class="card">
<img src="assets/placeholder.png" alt="{movie}">
<h3>{movie}</h3>
<p>Release Year: 2000+</p>
<a href="movie_{safe_name}.html">View Details</a>
</div>
"""

movies_html += "</div></main><footer><p>© Ultimate Entertainment Hub 2025</p></footer></body></html>"

# Games page
games_html = """<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Games - Ultimate Entertainment Hub</title>
<link rel="stylesheet" href="styles.css">
</head>
<body>
<header>
<h1>Games</h1>
<nav>
<a href="index.html">Home</a> |
<a href="movies.html">Movies</a> |
<a href="games.html">Games</a> |
<a href="news.html">News</a> |
<a href="gallery.html">Gallery</a> |
<a href="contact.html">Contact</a>
</nav>
</header>
<main>
<h2>All Games</h2>
<div class="grid">
"""

for game in games_list:
    safe_name = game.replace(" ","_").replace("&","and")
    games_html += f"""<div class="card">
<img src="assets/placeholder.png" alt="{game}">
<h3>{game}</h3>
<p>Platform: Various | Year: 2020+</p>
<a href="game_{safe_name}.html">View Details</a>
</div>
"""

games_html += "</div></main><footer><p>© Ultimate Entertainment Hub 2025</p></footer></body></html>"

# Create individual movie pages
for movie in movies_list:
    safe_name = movie.replace(" ","_").replace("&","and")
    page_html = f"""<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>{movie} - Ultimate Entertainment Hub</title>
<link rel="stylesheet" href="styles.css">
</head>
<body>
<header>
<h1>{movie}</h1>
<nav>
<a href="index.html">Home</a> |
<a href="movies.html">Movies</a> |
<a href="games.html">Games</a> |
<a href="news.html">News</a> |
<a href="gallery.html">Gallery</a> |
<a href="contact.html">Contact</a>
</nav>
</header>
<main>
<h2>{movie}</h2>
<img src="assets/placeholder.png" alt="{movie}">
<p>Release Year: 2000+</p>
<p>Description: Placeholder synopsis for {movie}. Fill in actual details later.</p>
</main>
<footer><p>© Ultimate Entertainment Hub 2025</p></footer>
</body></html>
"""
    (site_dir / f"movie_{safe_name}.html").write_text(page_html, encoding='utf-8')

# Create individual game pages
for game in games_list:
    safe_name = game.replace(" ","_").replace("&","and")
    page_html = f"""<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>{game} - Ultimate Entertainment Hub</title>
<link rel="stylesheet" href="styles.css">
</head>
<body>
<header>
<h1>{game}</h1>
<nav>
<a href="index.html">Home</a> |
<a href="movies.html">Movies</a> |
<a href="games.html">Games</a> |
<a href="news.html">News</a> |
<a href="gallery.html">Gallery</a> |
<a href="contact.html">Contact</a>
</nav>
</header>
<main>
<h2>{game}</h2>
<img src="assets/placeholder.png" alt="{game}">
<p>Platform: Various</p>
<p>Release Year: 2020+</p>
<p>Description: Placeholder description for {game}. Fill in actual details later.</p>
</main>
<footer><p>© Ultimate Entertainment Hub 2025</p></footer>
</body></html>
"""
    (site_dir / f"game_{safe_name}.html").write_text(page_html, encoding='utf-8')

# Other pages: news, gallery, contact (simple placeholders)
for page in ["news.html","gallery.html","contact.html"]:
    (site_dir / page).write_text(index_html.replace("Featured Movies & Games", page.split(".")[0].capitalize()), encoding="utf-8")

# Write main pages
(site_dir / "index.html").write_text(index_html, encoding="utf-8")
(site_dir / "movies.html").write_text(movies_html, encoding="utf-8")
(site_dir / "games.html").write_text(games_html, encoding="utf-8")
(site_dir / "styles.css").write_text(styles_css, encoding="utf-8")

# Create zip
zip_path = Path("/mnt/data/movies_games_site.zip")
with zipfile.ZipFile(zip_path, 'w', zipfile.ZIP_DEFLATED) as zf:
    for path in site_dir.rglob("*"):
        zf.write(path, path.relative_to(site_dir))

zip_path
