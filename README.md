<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Crypto FIXED v2</title>

<style>
body{
    margin:0;
    font-family:Arial;
    background:#0b0f1a;
    color:#fff;
}

.container{
    max-width:900px;
    margin:auto;
    padding:20px;
}

.card{
    background:#151c2c;
    padding:15px;
    border-radius:12px;
    margin-bottom:10px;
}

.price{
    font-size:40px;
    color:#00ff99;
    font-weight:bold;
}

button{
    padding:10px;
    margin:5px;
    border:none;
    border-radius:10px;
    cursor:pointer;
    background:#00ff99;
    font-weight:bold;
}
</style>
</head>

<body>

<div class="container">

<h2>💎 Crypto FIXED v2</h2>

<div class="card">
    Цена: <div class="price" id="price">100</div>
</div>

<div class="card">
    💰 Баланс: <span id="money">1000</span><br>
    🪙 Крипта: <span id="coin">0</span><br>
    📊 PnL: <span id="pnl">0</span>
</div>

<div class="card">
    <button onclick="buy()">Купить 1</button>
    <button onclick="sell()">Продать 1</button>
    <button onclick="reset()">Reset</button>
</div>

<div class="card">
    <div id="log">Готово</div>
</div>

</div>

<script>
let price = 100;
let money = 1000;
let coin = 0;

function log(t){
    document.getElementById("log").innerText = t;
}

// 🔥 главное исправление — чёткая логика сделок
function buy(){
    price = Number(price);
    money = Number(money);

    if(money >= price){
        money = money - price;
        coin = coin + 1;
        log("✔ Куплено за " + price.toFixed(2));
    } else {
        log("❌ Не хватает денег");
    }

    update();
}

function sell(){
    price = Number(price);

    if(coin > 0){
        coin = coin - 1;
        money = money + price;
        log("✔ Продано за " + price.toFixed(2));
    } else {
        log("❌ Нет крипты");
    }

    update();
}

function market(){
    // стабильное изменение цены
    let change = (Math.random() - 0.5) * 5;

    price = Math.max(1, price + change);

    update();
}

function update(){
    document.getElementById("price").innerText = price.toFixed(2);
    document.getElementById("money").innerText = money.toFixed(2);
    document.getElementById("coin").innerText = coin;

    let pnl = (coin * price + money) - 1000;
    document.getElementById("pnl").innerText = pnl.toFixed(2);
}

function reset(){
    price = 100;
    money = 1000;
    coin = 0;
    log("🔄 Сброс");
    update();
}

setInterval(market, 1000);
update();
</script>

</body>
</html>
