# ramadan-site
ramadan-site
index.html
<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>Ramadan Page</title>

<style>
    body {
        margin: 0;
        overflow: hidden;
        font-family: Arial, sans-serif;
        background: linear-gradient(to top, #fdf6e3, #fdebd0);
    }

    .center-text {
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        font-size: 40px;
        color: #d35400;
        font-weight: bold;
        text-align: center;
    }

    .ramadan {
        font-size: 25px;
        color: #27ae60;
    }

    .moon {
        position: absolute;
        top: 50px;
        right: 80px;
        width: 80px;
        height: 80px;
        background: #fff8dc;
        border-radius: 50%;
        box-shadow: -20px 0 0 0 #fdebd0;
    }

    .lantern {
        position: absolute;
        width: 40px;
        height: 60px;
        background: #f1c40f;
        border-radius: 10px;
        animation: swing 3s infinite ease-in-out;
    }

    .lantern::before {
        content: '';
        position: absolute;
        top: -20px;
        left: 50%;
        width: 2px;
        height: 20px;
        background: #555;
        transform: translateX(-50%);
    }

    @keyframes swing {
        0% { transform: rotate(5deg); }
        50% { transform: rotate(-5deg); }
        100% { transform: rotate(5deg); }
    }
</style>
</head>

<body>

<!-- 🎵 موسيقى -->
<audio autoplay loop>
    <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
</audio>

<div class="moon"></div>

<div class="center-text">
    توبو ايها الاوباش <br>
    <span class="ramadan">رمضان كريم 🌙</span>
</div>

<div class="lantern" style="left: 10%; top: 0;"></div>
<div class="lantern" style="left: 30%; top: 0; animation-delay: 1s;"></div>
<div class="lantern" style="left: 50%; top: 0; animation-delay: 2s;"></div>
<div class="lantern" style="left: 70%; top: 0; animation-delay: 1.5s;"></div>
<div class="lantern" style="left: 90%; top: 0; animation-delay: 0.5s;"></div>

</body>
</html>
