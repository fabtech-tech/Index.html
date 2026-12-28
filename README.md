
README.md

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FAB E BIKES | Official Store</title>

<style>
:root {
  --bg:#080d16;
  --panel:#111b2b;
  --blue:#12b8ff;
  --cyan:#62e5ff;
  --white:#f5f9ff;
  --muted:#9aabc0;
  --gold:#ffd36b;
}
* {box-sizing:border-box}
html {scroll-behavior:smooth}
body {
  margin:0;
  font-family:Arial,sans-serif;
  background:var(--bg);
  color:var(--white);
}
header {
  position:sticky;
  top:0;
  z-index:10;
  background:#080d16f5;
  border-bottom:1px solid #20344b;
  padding:15px 5%;
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:15px;
  flex-wrap:wrap;
}
.logo {
  font-size:24px;
  font-weight:900;
  color:var(--cyan);
}
nav {display:flex;gap:16px;flex-wrap:wrap}
nav a {
  color:white;
  text-decoration:none;
  font-size:13px;
  font-weight:bold;
}
nav a:hover {color:var(--cyan)}
.hero {
  padding:75px 6%;
  min-height:390px;
  background:radial-gradient(ellipse at 80% 30%,#07517c 0%,transparent 45%),linear-gradient(120deg,#101e32,#080d16);
  display:flex;
  flex-direction:column;
  justify-content:center;
}
.hero h1 {
  font-size:clamp(40px,7vw,70px);
  margin:0 0 15px;
  font-weight:900;
}
.hero h1 span,.section h2 span {color:var(--cyan)}
.hero p {color:var(--muted);max-width:570px;line-height:1.7}
.btn {
  display:inline-block;
  border:0;
  border-radius:8px;
  padding:14px 20px;
  background:var(--blue);
  color:#00111c;
  font-weight:900;
  text-decoration:none;
  cursor:pointer;
  margin-top:12px;
}
.section {padding:48px 5%}
.section-head {
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:15px;
  flex-wrap:wrap;
  margin-bottom:22px;
}
.section h2 {font-size:30px;font-weight:900;margin:0}
.note {color:var(--muted);font-size:13px;line-height:1.6}
.filters {display:flex;gap:10px;flex-wrap:wrap;margin-bottom:20px}
input,select {
  background:#111b2b;
  color:white;
  border:1px solid #30445c;
  padding:13px;
  border-radius:8px;
}
.grid {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:18px;
}
.card {
  background:var(--panel);
  border:1px solid #20344b;
  border-radius:14px;
  overflow:hidden;
  transition:.2s;
}
.card:hover {transform:translateY(-5px);border-color:var(--blue)}
.bike-image {
  width:100%;
  height:230px;
  object-fit:cover;
  background:#e9edf2;
  display:block;
}
.card-body {padding:17px}
.card h3 {margin:0 0 9px;font-size:19px}
.price {font-size:19px;font-weight:900;color:var(--cyan)}
.tag {
  display:inline-block;
  background:#123b32;
  color:#72ffc5;
  border-radius:5px;
  padding:6px 9px;
  font-size:11px;
  font-weight:900;
  margin-bottom:10px;
}
.sale-tag {background:#48221c;color:#ffb49d}
.card .btn {width:100%;text-align:center}
.christmas {
  overflow:hidden;
  margin:15px 4%;
  padding:48px 5%;
  border:2px solid var(--gold);
  border-radius:22px;
  background:radial-gradient(circle at 90% 15%,#ffcf6a55,transparent 25%),linear-gradient(125deg,#780e19,#bd1825 48%,#103e2a);
}
.christmas h2 {
  text-align:center;
  font-size:clamp(32px,6vw,58px);
  color:#fff;
  margin:0 0 12px;
}
.christmas .sub {
  text-align:center;
  color:#ffe8b4;
  font-size:18px;
  font-weight:bold;
  line-height:1.6;
}
.gift-stamp {
  width:105px;
  height:105px;
  border:3px dashed var(--gold);
  border-radius:50%;
  display:flex;
  align-items:center;
  justify-content:center;
  margin:24px auto;
  background:#9e101c;
  font-size:37px;
}
.christmas .delivery {
  text-align:center;
  color:#fff;
  font-weight:900;
  font-size:18px;
  margin:15px 0;
}
.christmas .gift-button {
  display:block;
  width:max-content;
  max-width:100%;
  margin:20px auto 0;
  background:var(--gold);
  color:#50100c;
  padding:16px 27px;
}
.christmas .fine {
  text-align:center;
  color:#ffe8b4;
  font-size:12px;
  margin-top:17px;
}
.sale-banner {
  background:linear-gradient(120deg,#50100d,#a51c16,#24100e);
  border:1px solid #ffad65;
  border-radius:15px;
  padding:25px;
  text-align:center;
  margin-bottom:22px;
}
.sale-banner h3 {font-size:clamp(25px,5vw,40px);color:#ffd36b;margin:0 0 8px}
.detail {
  display:none;
  padding:35px 5%;
  background:#0d1725;
  border-top:1px solid #29415a;
}
.detail-content {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
  gap:25px;
  align-items:center;
}
.detail img {
  width:100%;
  max-height:420px;
  object-fit:contain;
  background:#e9edf2;
  border-radius:12px;
}
.color-choice {display:flex;gap:10px;flex-wrap:wrap;margin:15px 0}
.color-choice button {
  border:1px solid #52657b;
  background:#17263a;
  color:white;
  padding:10px 14px;
  border-radius:7px;
  cursor:pointer;
}
.color-choice button.selected {
  border-color:var(--cyan);
  background:#12405b;
}
footer {
  padding:35px 5%;
  background:#050910;
  color:var(--muted);
  text-align:center;
  line-height:1.8;
}
footer a {color:var(--cyan)}
@media(max-width:600px) {
  header {align-items:flex-start}
  nav {gap:12px}
  .hero {padding-top:55px}
  .christmas {margin:10px 3%;padding:35px 17px}
}
</style>
</head>

<body>

<header>
  <div class="logo">FAB E BIKES</div>
  <nav>
    <a href="#home">HOME</a>
    <a href="#shop">BIKES</a>
    <a href="#free">🎁 FREE GIFTS</a>
    <a href="#sale">SALE</a>
    <a href="#about">ABOUT</a>
    <a href="#contact">CONTACT</a>
  </nav>
</header>

<section class="hero" id="home">
  <h1>RIDE THE <span>FUTURE.</span></h1>
  <p>Welcome to FAB E BIKES. Explore electric dirt bikes, discover your favourite models and check out our special gift and sale offers.</p>
  <a class="btn" href="#shop">EXPLORE OUR BIKES</a>
</section>

<section class="section" id="shop">
  <div class="section-head">
    <h2>OUR <span>E-BIKES</span></h2>
    <span class="note">Explore the full collection</span>
  </div>

  <div class="filters">
    <input id="search" type="search" placeholder="Search for a bike...">
    <select id="brand">
      <option value="all">All brands</option>
      <option value="Sur-Ron">Sur-Ron</option>
      <option value="Talaria">Talaria</option>
      <option value="Yozma">Yozma</option>
      <option value="Segway">Segway</option>
      <option value="E Ride Pro">E Ride Pro</option>
      <option value="Other">Other</option>
    </select>
  </div>
  <div class="grid" id="shopGrid"></div>
</section>

<section class="christmas" id="free">
  <h2>🎁 CHRISTMAS GIFT GIVEAWAY 🎁</h2>
  <p class="sub">MAKE THIS SEASON UNFORGETTABLE!</p>
  <div class="gift-stamp">🎄🎁</div>
  <p class="sub">YOUR NEXT ELECTRIC RIDE COULD BE A GIFT!</p>
  <div class="delivery">FREE BIKE OFFER • $50 DELIVERY FEE</div>
  <a href="#freeBikes" class="btn gift-button">🎁 VIEW FREE E-BIKES</a>
  <p class="fine">Promotional offers are subject to confirmation, availability and delivery terms.</p>
</section>

<section class="section" id="freeBikes">
  <div class="section-head">
    <h2>🎁 <span>FREE E-BIKES</span></h2>
    <span class="note">Christmas gift collection</span>
  </div>
  <p class="note">Selected promotional bikes are listed here. Delivery fee is $50. Confirm the offer and delivery details before placing an order.</p>
  <div class="grid" id="freeGrid"></div>
</section>

<section class="section" id="sale">
  <div class="sale-banner">
    <h3>🔥 CHRISTMAS MEGA SALE 🔥</h3>
    <p>Find your next ride and check out our special bike offers!</p>
  </div>
  <div class="section-head">
    <h2>BIKES ON <span>SALE</span></h2>
    <span class="note">Special promotional collection</span>
  </div>
  <div class="grid" id="saleGrid"></div>
</section>

<section class="detail" id="productDetail">
  <button class="btn" onclick="closeDetail()">← BACK TO BIKES</button>
  <div class="detail-content">
    <div id="detailImage"></div>
    <div>
      <h2 id="detailName"></h2>
      <p id="detailPrice" class="price"></p>
      <p id="detailDescription"></p>
      <strong>CHOOSE YOUR COLOUR:</strong>
      <div class="color-choice" id="colors"></div>
      <p class="note" id="deliveryInfo"></p>
      <button class="btn" onclick="orderBike()">ORDER BY EMAIL</button>
    </div>
  </div>
</section>

<section class="section" id="about">
  <h2>ABOUT <span>FAB E BIKES</span></h2>
  <p class="note">Explore electric bike models, browse promotional offers and contact us for product information and availability.</p>
</section>

<footer id="contact">
  <h2 style="color:#62e5ff">FAB E BIKES</h2>
  <p>Electric rides. Powerful adventures.</p>
  <p>Contact our sales team for prices, product availability and delivery enquiries.</p>
  <p>Email: <a href="mailto:fabebikes@gmail.com">fabebikes@gmail.com</a></p>
  <a class="btn" href="mailto:fabebikes@gmail.com?subject=FAB%20E%20BIKES%20Enquiry">CONTACT US BY EMAIL</a>
  <p>© 2026 FAB E BIKES. All rights reserved.</p>
</footer>

<script>
const bikes = [
  {
    name:"Electric Dirt Bike - Black & Blue",
    brand:"Other",
    price:"Contact for price",
    image:"images/bike-1.jpg",
    description:"Black electric off-road bike with blue accents, as pictured.",
    colors:["Black","Blue"]
  },
  {
    name:"Electric Dirt Bike - Blue & Yellow",
    brand:"Other",
    price:"Contact for price",
    image:"images/bike-2.jpg",
    description:"Blue and yellow electric off-road bike, as pictured.",
    colors:["Blue","Yellow"]
  },
  {
    name:"Electric Dirt Bike - Black & Gold",
    brand:"Other",
    price:"Contact for price",
    image:"images/bike-3.jpg",
    description:"Black and gold electric off-road bike, as pictured.",
    colors:["Black","Gold"]
  },
  {
    name:"VARUN Electric Bike",
    brand:"Other",
    price:"Contact for price",
    image:"images/bike-4.jpg",
    description:"VARUN electric bike, as pictured.",
    colors:["Black"]
  },
  {
    name:"Yellow Electric Dirt Bike",
    brand:"Other",
    price:"Contact for price",
    image:"images/bike-5.jpg",
    description:"Yellow electric dirt bike, as pictured.",
    colors:["Yellow","Black"]
  }
];

const freeBikeNames = ["VARUN Electric Bike"];

const saleNames = [
  "Electric Dirt Bike - Black & Blue",
  "Electric Dirt Bike - Blue & Yellow",
  "Yellow Electric Dirt Bike"
];

let selectedBike = null;
let selectedColor = "Black";
let selectedOfferType = "shop";

function safeImage(bike) {
  return `<img class="bike-image" src="${bike.image}" alt="${bike.name}">`;
}

function card(bike,type="shop") {
  let tag="",price="";

  if(type==="free") {
    tag='<span class="tag">🎁 FREE GIFT OFFER</span>';
    price='<div class="price">FREE</div><p class="note">Delivery fee: $50</p>';
  } else if(type==="sale") {
    tag='<span class="tag sale-tag">🔥 SALE OFFER</span>';
    price='<div class="price">Contact us for sale price</div>';
  } else {
    price=`<div class="price">${bike.price}</div>`;
  }

  return `<article class="card">
    ${safeImage(bike)}
    <div class="card-body">
      ${tag}
      <h3>${bike.name}</h3>
      <p class="note">${bike.brand}</p>
      ${price}
      <button class="btn" onclick="openDetail('${bike.name.replace(/'/g,"\\'")}','${type}')">VIEW PRODUCT</button>
    </div>
  </article>`;
}

function renderAll() {
  const query=document.getElementById("search").value.toLowerCase();
  const brand=document.getElementById("brand").value;

  const filtered=bikes.filter(b =>
    b.name.toLowerCase().includes(query) &&
    (brand==="all" || b.brand===brand)
  );

  document.getElementById("shopGrid").innerHTML =
    filtered.map(b=>card(b)).join("") || "<p>No bikes found.</p>";

  document.getElementById("freeGrid").innerHTML =
    bikes.filter(b=>freeBikeNames.includes(b.name))
    .map(b=>card(b,"free")).join("");

  document.getElementById("saleGrid").innerHTML =
    bikes.filter(b=>saleNames.includes(b.name))
    .map(b=>card(b,"sale")).join("");
}

function openDetail(name,type) {
  const bike=bikes.find(b=>b.name===name);
  if(!bike)return;

  selectedBike=bike;
  selectedOfferType=type;
  selectedColor=bike.colors[0];

  document.getElementById("detailName").textContent=bike.name;
  document.getElementById("detailDescription").textContent=bike.description;
  document.getElementById("detailImage").innerHTML=safeImage(bike);

  document.getElementById("detailPrice").textContent =
    type==="free" ? "FREE — $50 delivery fee" :
    type==="sale" ? "Sale price: Contact us" :
    bike.price;

  document.getElementById("deliveryInfo").textContent =
    type==="free"
    ? "Free-bike offer: $50 delivery fee. Confirm availability and delivery terms."
    : "Please confirm product price and delivery charges before ordering.";

  document.getElementById("colors").innerHTML =
    bike.colors.map(c=>`<button class="${c===selectedColor?'selected':''}" onclick="chooseColor('${c}',this)">${c}</button>`).join("");

  document.getElementById("productDetail").style.display="block";
  document.getElementById("productDetail").scrollIntoView({behavior:"smooth"});
}

function chooseColor(color,button) {
  selectedColor=color;
  document.querySelectorAll("#colors button")
    .forEach(b=>b.classList.remove("selected"));
  button.classList.add("selected");
}

function closeDetail() {
  document.getElementById("productDetail").style.display="none";
}

function orderBike() {
  if(!selectedBike)return;

  const subject="FAB E BIKES - Product Enquiry";

  const message =
    "Hello FAB E BIKES,\n\n" +
    "I am interested in: "+selectedBike.name+"\n" +
    "Colour: "+selectedColor+"\n" +
    "Offer: "+selectedOfferType+"\n\n" +
    "Please send me the price and delivery information.\n\n" +
    "Thank you.";

  window.location.href =
    "mailto:fabebikes@gmail.com?subject=" +
    encodeURIComponent(subject) +
    "&body=" + encodeURIComponent(message);
}

document.getElementById("search").addEventListener("input",renderAll);
document.getElementById("brand").addEventListener("change",renderAll);

renderAll();
</script>

</body>
</html>
