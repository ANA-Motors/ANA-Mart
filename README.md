<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>ANA Mart | Sri Lanka Marketplace</title>
<style>
:root{--green:#087f5b;--dark:#12352b;--mint:#e9f7f1;--line:#e5ece8;--muted:#65756e}
*{box-sizing:border-box}body{margin:0;font-family:Arial,Helvetica,sans-serif;color:#1d2b25;background:#f7faf8}
header{background:white;border-bottom:1px solid var(--line);position:sticky;top:0;z-index:5}
.wrap{max-width:1120px;margin:auto;padding:0 18px}
.top{display:flex;align-items:center;justify-content:space-between;gap:12px;padding:14px 0;flex-wrap:wrap}
.brand{font-size:25px;font-weight:800;color:var(--green);letter-spacing:-1px}.brand span{color:var(--dark)}
nav{display:flex;gap:8px;flex-wrap:wrap}button,.btn{border:0;border-radius:10px;padding:11px 15px;background:var(--green);color:white;font-weight:700;cursor:pointer;text-decoration:none}
button.secondary,.btn.secondary{background:var(--mint);color:var(--dark)}button.outline{background:white;color:var(--green);border:1px solid #b9d9ca}
.hero{padding:42px 0;background:linear-gradient(120deg,#e8f7ef,#f5fbf7)}
.hero h1{font-size:clamp(30px,5vw,48px);margin:0 0 12px;color:var(--dark);max-width:650px}.hero p{color:#4e6258;line-height:1.6;max-width:650px}
.search{display:flex;gap:8px;max-width:620px;margin-top:20px}.search input{flex:1;min-width:0}
input,select,textarea{width:100%;padding:12px;border:1px solid #d5e1da;border-radius:9px;font:inherit;background:white}
section{padding:28px 0}.sectionhead{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap;margin-bottom:16px}
h2{margin:0;color:var(--dark)}.muted{color:var(--muted);font-size:14px}
.categories{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:10px}
.cat{background:white;border:1px solid var(--line);padding:17px 12px;border-radius:13px;text-align:center;font-weight:700;cursor:pointer}
.cat b{display:block;font-size:25px;margin-bottom:8px}
.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:14px}
.product{background:white;border:1px solid var(--line);border-radius:14px;overflow:hidden}
.photo{height:145px;background:var(--mint);display:grid;place-items:center;font-size:48px}
.pbody{padding:13px}.price{font-weight:800;color:var(--green);font-size:18px;margin:8px 0}
.panel{background:white;border:1px solid var(--line);border-radius:15px;padding:18px;margin:12px 0}
.grid2{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:14px}
form{display:grid;gap:10px}.hidden{display:none!important}
footer{padding:28px 0;background:#12352b;color:white;margin-top:30px}
.notice{background:#fff8df;border:1px solid #f0dfa1;padding:12px;border-radius:10px;color:#6a5514;font-size:13px;line-height:1.5}
.pill{display:inline-block;background:var(--mint);color:var(--green);padding:5px 9px;border-radius:99px;font-size:12px;font-weight:700}
@media(max-width:560px){.search{flex-direction:column}.top{align-items:flex-start}.hero{padding:30px 0}}
</style>
</head>
<body>
<header><div class="wrap top">
 <div class="brand">ANA <span>Mart</span></div>
 <nav>
  <button class="secondary" onclick="show('home')">Home</button>
  <button class="secondary" onclick="show('seller')">Become a seller</button>
  <button class="secondary" onclick="show('dashboard')">Seller area</button>
  <button onclick="show('cart')">Cart (<span id="cartCount">0</span>)</button>
 </nav>
</div></header>
<main id="home">
 <div class="hero"><div class="wrap">
  <span class="pill">A marketplace for Sri Lanka</span>
  <h1>Discover and shop from Sri Lankan sellers.</h1>
  <p>Explore products from independent shops across the island. Have products to sell? Create your shop on ANA Mart.</p>
  <div class="search"><input id="search" placeholder="Search products..." oninput="renderProducts()"><button onclick="renderProducts()">Search</button></div>
 </div></div>
 <section class="wrap"><div class="sectionhead"><h2>Shop by category</h2><span class="muted">සිංහල • தமிழ் • English</span></div>
  <div class="categories">
   <div class="cat" onclick="filterCat('Bicycle parts')"><b>🚲</b>Bicycle parts</div>
   <div class="cat" onclick="filterCat('Motor parts')"><b>🏍️</b>Motor parts</div>
   <div class="cat" onclick="filterCat('Electronics')"><b>📱</b>Electronics</div>
   <div class="cat" onclick="filterCat('Fashion')"><b>👕</b>Fashion</div>
   <div class="cat" onclick="filterCat('Home & living')"><b>🏠</b>Home & living</div>
   <div class="cat" onclick="filterCat('Other')"><b>🛍️</b>Other</div>
  </div>
 </section>
 <section class="wrap"><div class="sectionhead"><h2 id="productTitle">Featured products</h2><span class="muted">Sample listings</span></div><div class="products" id="products"></div></section>
 <section class="wrap"><div class="panel grid2"><div><h2>Start selling on ANA Mart</h2><p class="muted">Create a seller profile, list your products and manage customer orders.</p><button onclick="show('seller')">Register as a seller</button></div><div><h2>Simple marketplace commission</h2><p class="price">5% per completed sale</p><p class="muted">Illustration: Rs. 1,000 sale → Rs. 50 commission, before any applicable fees or taxes.</p></div></div></section>
</main>
<section class="wrap hidden" id="seller"><div class="panel"><h2>Seller registration</h2><p class="muted">Demo form only — it does not create a real account yet.</p>
 <form id="sellerForm"><input required placeholder="Shop name"><input required placeholder="Contact person's name"><input required type="email" placeholder="Email address"><input required type="tel" placeholder="Mobile number"><select required><option value="">District</option><option>Colombo</option><option>Gampaha</option><option>Kalutara</option><option>Kandy</option><option>Galle</option><option>Jaffna</option><option>Other district</option></select><button>Create demo seller profile</button></form>
 <p id="sellerMsg" class="muted"></p><div class="notice">For the live marketplace, seller identity checks, account security, privacy terms and payment arrangements must be implemented before public registration.</div></div></section>
<section class="wrap hidden" id="dashboard"><div class="panel"><h2>Seller area (demo)</h2><p class="muted">This preview is not a secure login and saves data only in this browser.</p>
 <form id="productForm"><input id="pname" required placeholder="Product name"><select id="pcat"><option>Bicycle parts</option><option>Motor parts</option><option>Electronics</option><option>Fashion</option><option>Home & living</option><option>Other</option></select><input id="pprice" type="number" min="1" required placeholder="Price (LKR)"><input id="pstock" type="number" min="0" placeholder="Stock quantity"><button>Add sample product</button></form>
 <div id="myProducts" class="muted" style="margin-top:15px"></div></div></section>
<section class="wrap hidden" id="cart"><div class="panel"><h2>Your cart</h2><div id="cartItems" class="muted">Your cart is empty.</div><p id="cartTotal" class="price"></p><div class="notice">Checkout and payment processing will be connected after the secure backend and payment provider are configured.</div></div></section>
<footer><div class="wrap"><strong>ANA Mart</strong><p>One marketplace. Many Sri Lankan shops.</p><small>Prototype preview • Not yet accepting real orders or payments.</small></div></footer>
<script>
const samples=[
 {name:"Bicycle handle grips",cat:"Bicycle parts",price:490,emoji:"🚲"},
 {name:"Motorcycle mirror",cat:"Motor parts",price:1800,emoji:"🏍️"},
 {name:"Wireless earphones",cat:"Electronics",price:2500,emoji:"🎧"},
 {name:"Everyday T-shirt",cat:"Fashion",price:1200,emoji:"👕"},
 {name:"Water bottle",cat:"Other",price:650,emoji:"🥤"}
];
let products=JSON.parse(localStorage.getItem("anaProducts")||"null")||samples;
let cart=[];
function money(n){return "Rs. "+Number(n).toLocaleString("en-LK")}
function renderProducts(){let q=(document.getElementById("search")?.value||"").toLowerCase();let list=products.filter(p=>(p.name+" "+p.cat).toLowerCase().includes(q));document.getElementById("products").innerHTML=list.map((p,i)=>`<article class="product"><div class="photo">${p.emoji||"📦"}</div><div class="pbody"><b>${esc(p.name)}</b><div class="muted">${esc(p.cat)}</div><div class="price">${money(p.price)}</div><button onclick="addCart(${products.indexOf(p)})">Add to cart</button></div></article>`).join("")||"<p>No products found.</p>"}
function esc(s){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function filterCat(cat){document.getElementById("search").value=cat;renderProducts();document.getElementById("productTitle").textContent=cat}
function show(id){["home","seller","dashboard","cart"].forEach(x=>document.getElementById(x).classList.toggle("hidden",x!==id));if(id==="cart")renderCart();if(id==="dashboard")renderMine();window.scrollTo(0,0)}
function addCart(i){cart.push(products[i]);document.getElementById("cartCount").textContent=cart.length}
function renderCart(){let el=document.getElementById("cartItems");el.innerHTML=cart.length?cart.map(p=>`${esc(p.name)} — ${money(p.price)}`).join("<br>"):"Your cart is empty.";document.getElementById("cartTotal").textContent=cart.length?"Total: "+money(cart.reduce((s,p)=>s+Number(p.price),0)):""}
document.getElementById("sellerForm").addEventListener("submit",e=>{e.preventDefault();document.getElementById("sellerMsg").textContent="Demo profile submitted in this preview. A real account system is not connected yet.";e.target.reset()});
document.getElementById("productForm").addEventListener("submit",e=>{e.preventDefault();products.push({name:document.getElementById("pname").value,cat:document.getElementById("pcat").value,price:Number(document.getElementById("pprice").value),stock:Number(document.getElementById("pstock").value||0),emoji:"📦"});localStorage.setItem("anaProducts",JSON.stringify(products));e.target.reset();renderMine();renderProducts()});
function renderMine(){document.getElementById("myProducts").innerHTML=products.slice(samples.length).map(p=>`${esc(p.name)} — ${money(p.price)} — stock ${p.stock}`).join("<br>")||"No demo products added yet."}
renderProducts();
</script>
</body></html>
