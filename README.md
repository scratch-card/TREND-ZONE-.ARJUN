<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Trend Zone.Arjun Scratch Card</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
    body {
        font-family: Arial, sans-serif;
        background: linear-gradient(135deg, #000, #444);
        text-align: center;
        color: white;
        padding: 20px;
    }

    h1 {
        color: gold;
        margin-bottom: 10px;
    }

    .card {
        width: 300px;
        height: 200px;
        margin: 30px auto;
        position: relative;
        border-radius: 15px;
        overflow: hidden;
        box-shadow: 0 0 15px rgba(0,0,0,0.5);
    }

    .reward {
        position: absolute;
        width: 100%;
        height: 100%;
        background: white;
        color: black;
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 20px;
        font-weight: bold;
    }

    .scratch {
        position: absolute;
        width: 100%;
        height: 100%;
        background: linear-gradient(45deg, red, black);
        display: flex;
        align-items: center;
        justify-content: center;
        cursor: pointer;
        font-weight: bold;
        font-size: 18px;
    }

    button {
        padding: 10px 20px;
        border: none;
        background: gold;
        color: black;
        font-size: 16px;
        border-radius: 8px;
        cursor: pointer;
    }

    button:hover {
        background: olivegreen;
    }
</style>
</head>

<body>

<h1>🎉 Trend Zone.Arjun 🎉</h1>
<p>Scratch & Win a Surprise Gift!</p>

<div class="card">
    <div class="reward" id="rewardText">
        🎁 Click to Reveal
    </div>
    <div class="scratch" onclick="revealReward(this)">
        SCRATCH HERE
    </div>
</div>

<button onclick="generateReward()">Get New Card</button>

<script>
    let gifts = [
        "🧦 Free Socks",
        "🧢 Stylish Cap",
        "👕 Under-Shirt",
        "🕶️ Sunglasses",
        "💸 20% OFF"
    ];

    function generateReward() {
        let randomGift = gifts[Math.floor(Math.random() * gifts.length)];
        document.getElementById("rewardText").innerHTML = "🎉 You Won: " + randomGift;
        document.querySelector(".scratch").style.display = "flex";
    }

    function revealReward(element) {
        element.style.display = "none";
    }

    generateReward();
</script>

</body>
</html>
