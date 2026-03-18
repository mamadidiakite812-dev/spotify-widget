<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Spotify Widget</title>
<style>
body {
    margin: 0;
    background: transparent;
    font-family: Arial, sans-serif;
}

.widget {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 10px 15px;
    border-radius: 15px;
    background: rgba(0,0,0,0.6);
    backdrop-filter: blur(10px);
    color: white;
    width: 300px;
    animation: fadeIn 0.5s ease;
}

.cover {
    width: 50px;
    height: 50px;
    border-radius: 10px;
    background-size: cover;
    background-position: center;
}

.text {
    overflow: hidden;
}

.title {
    font-weight: bold;
    font-size: 14px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}

.artist {
    font-size: 12px;
    opacity: 0.7;
}

.bar {
    height: 3px;
    width: 100%;
    background: rgba(255,255,255,0.2);
    margin-top: 5px;
    border-radius: 5px;
    overflow: hidden;
}

.progress {
    height: 100%;
    width: 50%;
    background: #1DB954;
    animation: move 5s linear infinite;
}

@keyframes move {
    from { width: 0; }
    to { width: 100%; }
}

@keyframes fadeIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
}
</style>
</head>

<body>
<div class="widget">
    <div class="cover" id="cover"></div>
    <div class="text">
        <div class="title" id="title">Titre du son</div>
        <div class="artist" id="artist">Artiste</div>
        <div class="bar"><div class="progress"></div></div>
    </div>
</div>

<script>
// ⚠️ Simulation (remplace avec API Spotify ou Snip)
const demo = {
    title: "Blinding Lights",
    artist: "The Weeknd",
    cover: "https://i.scdn.co/image/ab67616d0000b2730f4b2a..."
};

document.getElementById("title").innerText = demo.title;
document.getElementById("artist").innerText = demo.artist;
document.getElementById("cover").style.backgroundImage = `url(${demo.cover})`;
</script>
</body>
</html>
