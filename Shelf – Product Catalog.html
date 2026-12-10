<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Shelf – Product Catalog</title>
<meta name="claude:search" content="A product catalog website for a small home-goods shop. Visitors search products by name or category, filter by category, price and stock, sort, and page through results. An admin toggle lets you add and remove products. Looks like a clean catalogue index; similar to an online inventory or storefront browser.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@500;700&family=Figtree:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#F2F5F7;--surface:#FFFFFF;--ink:#14212B;--muted:#5B6B78;--line:#D5DCE2;--accent:#1F4FFF;--on-accent:#FFFFFF;--ok:#12805C;--warn:#B45309;--bad:#B42318;
  --display:"Bricolage Grotesque","Segoe UI",system-ui,sans-serif;--body:"Figtree","Segoe UI",system-ui,sans-serif;
  color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0F1519;--surface:#172027;--ink:#E8EEF2;--muted:#93A3B0;--line:#2A3640;--accent:#8AA4FF;--on-accent:#0F1519;--ok:#4CC9A0;--warn:#F0B35A;--bad:#FF8A7A;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0F1519;--surface:#172027;--ink:#E8EEF2;--muted:#93A3B0;--line:#2A3640;--accent:#8AA4FF;--on-accent:#0F1519;--ok:#4CC9A0;--warn:#F0B35A;--bad:#FF8A7A;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*,*::before,*::after{box-sizing:inherit}
body{margin:0;background:var(--bg);color:var(--ink);font:400 16px/1.5 var(--body)}
button,input,select{font:inherit;color:inherit}
:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.wrap{max-width:1080px;margin:0 auto;padding:28px 20px 48px}
header{display:flex;flex-wrap:wrap;align-items:flex-end;justify-content:space-between;gap:16px;margin-bottom:24px}
h1{font:700 clamp(2.4rem,7vw,4rem)/.95 var(--display);letter-spacing:-.03em;margin:0}
.sub{color:var(--muted);margin:8px 0 0;max-width:46ch}
.toggle{display:flex;align-items:center;gap:8px;color:var(--muted);font-size:.9rem;cursor:pointer}
.toggle input{accent-color:var(--accent);width:18px;height:18px}
.layout{display:grid;grid-template-columns:220px 1fr;gap:28px;align-items:start}
@media (max-width:760px){.layout{grid-template-columns:1fr}}
aside h2{font:600 .95rem var(--body);margin:0 0 8px}
.cats{list-style:none;margin:0 0 20px;padding:0;display:flex;flex-wrap:wrap;gap:6px}
@media (min-width:761px){.cats{flex-direction:column;flex-wrap:nowrap;gap:2px}}
.cats button{width:100%;display:flex;justify-content:space-between;gap:12px;background:none;border:1px solid transparent;border-radius:8px;padding:7px 10px;cursor:pointer;text-align:left}
.cats button:hover{background:var(--surface)}
.cats button[aria-pressed="true"]{background:var(--ink);color:var(--bg)}
.cats .n{opacity:.65;font-variant-numeric:tabular-nums}
.field{display:flex;flex-direction:column;gap:4px;margin-bottom:14px;font-size:.9rem}
.field span{color:var(--muted)}
.range{display:flex;gap:8px}
input[type=text],input[type=search],input[type=number],select{background:var(--surface);border:1px solid var(--line);border-radius:8px;padding:9px 11px;width:100%}
.bar{display:flex;flex-wrap:wrap;gap:10px;margin-bottom:12px}
.bar input[type=search]{flex:1 1 220px}
.bar select{width:auto}
.meta{color:var(--muted);font-size:.9rem;margin:0 0 8px}
.list{border-top:2px solid var(--ink);margin:0;padding:0;list-style:none}
.row{display:grid;grid-template-columns:44px 1fr auto;gap:4px 14px;align-items:center;padding:12px 2px;border-bottom:1px solid var(--line)}
.sw{grid-row:span 2;width:44px;height:44px;border-radius:6px;display:grid;place-items:center;font:700 1.15rem var(--display);color:#fff}
.name{font-weight:600}
.price{font:700 1.1rem var(--display);text-align:right;font-variant-numeric:tabular-nums}
.info{grid-column:2/4;display:flex;flex-wrap:wrap;gap:4px 14px;color:var(--muted);font-size:.85rem;align-items:center}
.ok{color:var(--ok)}.low{color:var(--warn)}.out{color:var(--bad)}
.del{margin-left:auto;background:none;border:1px solid var(--line);border-radius:6px;padding:2px 10px;cursor:pointer;font-size:.8rem;color:var(--bad)}
.del.armed{background:var(--bad);color:var(--bg);border-color:var(--bad)}
.empty{padding:36px 0;color:var(--muted)}
.pager{display:flex;flex-wrap:wrap;align-items:center;gap:6px;margin-top:18px}
.pager button,.btn{background:var(--surface);border:1px solid var(--line);border-radius:8px;padding:7px 12px;cursor:pointer;min-width:38px}
.pager button[aria-current="page"]{background:var(--accent);color:var(--on-accent);border-color:var(--accent)}
.pager button:disabled{opacity:.4;cursor:default}
.pager .sp{flex:1}
.btn.primary{background:var(--accent);color:var(--on-accent);border-color:var(--accent);font-weight:600}
form.add{display:none;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px;align-items:end;background:var(--surface);border:1px solid var(--line);border-radius:10px;padding:14px;margin-bottom:16px}
form.add.on{display:grid}
form.add .field{margin:0}
.err{grid-column:1/-1;color:var(--bad);font-size:.9rem;margin:0}
@media (prefers-reduced-motion:no-preference){.sw{transition:transform .15s}.row:hover .sw{transform:scale(1.06)}}
</style>
</head>
<body>
<div class="wrap">
  <header>
    <div>
      <h1>Shelf</h1>
      <p class="sub">Everything we stock for the kitchen, desk and garden. Search by name or category.</p>
    </div>
    <label class="toggle"><input type="checkbox" id="admin"> Admin mode</label>
  </header>

  <div class="layout">
    <aside aria-label="Filters">
      <h2>Category</h2>
      <ul class="cats" id="cats"></ul>
      <div class="field"><span>Price range</span>
        <div class="range"><input type="number" id="min" min="0" placeholder="Min" aria-label="Minimum price"><input type="number" id="max" min="0" placeholder="Max" aria-label="Maximum price"></div>
      </div>
      <label class="toggle"><input type="checkbox" id="stock"> In stock only</label>
    </aside>

    <main>
      <form class="add" id="add" novalidate>
        <label class="field"><span>Name</span><input type="text" id="f-name" maxlength="80" required></label>
        <label class="field"><span>Category</span><input type="text" id="f-cat" list="catlist" maxlength="30" required><datalist id="catlist"></datalist></label>
        <label class="field"><span>Price ($)</span><input type="number" id="f-price" min="0" step="0.01" required></label>
        <label class="field"><span>Stock</span><input type="number" id="f-stock" min="0" step="1" value="0" required></label>
        <button class="btn primary" type="submit">Add product</button>
        <p class="err" id="err" role="alert"></p>
      </form>

      <div class="bar">
        <input type="search" id="q" placeholder="Search products or categories" aria-label="Search products or categories">
        <select id="sort" aria-label="Sort by">
          <option value="name-asc">Name A–Z</option>
          <option value="price-asc">Price: low to high</option>
          <option value="price-desc">Price: high to low</option>
          <option value="new">Newest first</option>
        </select>
        <select id="size" aria-label="Products per page"><option>6</option><option selected>8</option><option>12</option></select>
      </div>
      <p class="meta" id="meta" aria-live="polite"></p>
      <ul class="list" id="list"></ul>
      <nav class="pager" id="pager" aria-label="Pagination"></nav>
    </main>
  </div>
</div>

<script>
(function(){
  var SEED=[["Stoneware pour-over set","Kitchen",48,14],["Carbon steel pan, 26 cm","Kitchen",62,9],["Walnut chopping board","Kitchen",39,22],["Enamel kettle","Kitchen",54,0],["Ceramic spice jars (set of 4)","Kitchen",34,31],["Glass storage tins","Kitchen",28,17],
  ["Brass desk lamp","Lighting",89,6],["Paper pendant shade","Lighting",42,18],["Clip-on reading light","Lighting",26,40],["Ceramic table lamp","Lighting",115,3],["Linen lampshade","Lighting",36,12],
  ["Oak monitor riser","Desk",72,11],["Leather desk mat","Desk",58,25],["Cork pen tray","Desk",19,50],["Felt cable organiser","Desk",15,64],["Standing desk footrest","Desk",44,2],["Notebook, dot grid","Desk",12,80],
  ["Waffle cotton towel","Textiles",24,37],["Wool throw blanket","Textiles",98,8],["Linen napkins (set of 6)","Textiles",32,29],["Quilted cushion cover","Textiles",27,0],["Hemp doormat","Textiles",30,16],
  ["Galvanised watering can","Outdoor",33,21],["Teak plant stand","Outdoor",65,7],["Terracotta planter, large","Outdoor",41,13],["Folding garden stool","Outdoor",52,1],["Copper hose nozzle","Outdoor",22,45],["Seed-starting tray set","Outdoor",18,33],["Bamboo trellis","Outdoor",21,26],["Solar path lights (4)","Outdoor",46,0]];
  var HUES={};
  function hue(c){if(!(c in HUES)){var h=0;for(var i=0;i<c.length;i++)h=(h*31+c.charCodeAt(i))%360;HUES[c]=h}return HUES[c]}
  function esc(s){return String(s).replace(/[&<>"']/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]})}
  function money(n){return"$"+Number(n).toFixed(2)}
  var items=null;
  try{var raw=localStorage.getItem("shelf-items");if(raw){var p=JSON.parse(raw);if(Array.isArray(p)&&p.length)items=p}}catch(e){}
  if(!items)items=SEED.map(function(r,i){return{id:i+1,name:r[0],cat:r[1],price:r[2],stock:r[3],sku:"SH-"+String(1000+i)}});
  function save(){try{localStorage.setItem("shelf-items",JSON.stringify(items))}catch(e){}}
  var nextId=items.reduce(function(m,x){return Math.max(m,x.id)},0)+1;
  var S={q:"",cat:"",stock:false,min:null,max:null,sort:"name-asc",page:1,size:8,admin:false,armed:null};
  var $=function(id){return document.getElementById(id)};

  function matches(x,ignoreCat){
    var q=S.q.toLowerCase();
    if(q&&x.name.toLowerCase().indexOf(q)<0&&x.cat.toLowerCase().indexOf(q)<0)return false;
    if(!ignoreCat&&S.cat&&x.cat!==S.cat)return false;
    if(S.stock&&x.stock<=0)return false;
    if(S.min!==null&&x.price<S.min)return false;
    if(S.max!==null&&x.price>S.max)return false;
    return true;
  }
  function render(){
    var cats={},total=0;
    items.forEach(function(x){if(matches(x,true)){cats[x.cat]=(cats[x.cat]||0)+1;total++}});
    var allCats=Array.from(new Set(items.map(function(x){return x.cat}))).sort();
    $("cats").innerHTML='<li><button type="button" data-cat="" aria-pressed="'+(S.cat===""?"true":"false")+'"><span>All</span><span class="n">'+total+'</span></button></li>'+
      allCats.map(function(c){return'<li><button type="button" data-cat="'+esc(c)+'" aria-pressed="'+(S.cat===c?"true":"false")+'"><span>'+esc(c)+'</span><span class="n">'+(cats[c]||0)+'</span></button></li>'}).join("");
    $("catlist").innerHTML=allCats.map(function(c){return'<option value="'+esc(c)+'">'}).join("");

    var res=items.filter(function(x){return matches(x,false)});
    var s=S.sort;
    res.sort(function(a,b){
      if(s==="price-asc")return a.price-b.price||a.id-b.id;
      if(s==="price-desc")return b.price-a.price||a.id-b.id;
      if(s==="new")return b.id-a.id;
      return a.name.localeCompare(b.name);
    });
    var pages=Math.max(1,Math.ceil(res.length/S.size));
    if(S.page>pages)S.page=pages;
    var start=(S.page-1)*S.size,view=res.slice(start,start+S.size);
    $("meta").textContent=res.length?("Showing "+(start+1)+"–"+(start+view.length)+" of "+res.length+" products"):"";
    $("list").innerHTML=view.length?view.map(function(x){
      var st=x.stock<=0?'<span class="out">Out of stock</span>':x.stock<=5?'<span class="low">Only '+x.stock+' left</span>':'<span class="ok">In stock ('+x.stock+')</span>';
      var del=S.admin?'<button type="button" class="del'+(S.armed===x.id?" armed":"")+'" data-del="'+x.id+'">'+(S.armed===x.id?"Confirm delete":"Delete")+'</button>':"";
      return'<li class="row"><div class="sw" style="background:hsl('+hue(x.cat)+' 45% 38%)" aria-hidden="true">'+esc(x.name.charAt(0))+'</div><div class="name">'+esc(x.name)+'</div><div class="price">'+money(x.price)+'</div><div class="info"><span>'+esc(x.cat)+'</span><span>'+esc(x.sku)+'</span>'+st+del+'</div></li>';
    }).join(""):'<li class="empty">No products match. Try a different search or clear the filters.</li>';

    var h='<button type="button" data-p="'+(S.page-1)+'"'+(S.page<=1?" disabled":"")+'>Previous</button>';
    for(var i=1;i<=pages;i++)h+='<button type="button" data-p="'+i+'"'+(i===S.page?' aria-current="page"':"")+'>'+i+'</button>';
    h+='<button type="button" data-p="'+(S.page+1)+'"'+(S.page>=pages?" disabled":"")+'>Next</button>';
    $("pager").innerHTML=res.length?h:"";
  }
  function num(v){return v===""?null:Math.max(0,parseFloat(v)||0)}
  $("q").addEventListener("input",function(e){S.q=e.target.value.trim();S.page=1;render()});
  $("sort").addEventListener("change",function(e){S.sort=e.target.value;S.page=1;render()});
  $("size").addEventListener("change",function(e){S.size=parseInt(e.target.value,10);S.page=1;render()});
  $("stock").addEventListener("change",function(e){S.stock=e.target.checked;S.page=1;render()});
  $("min").addEventListener("input",function(e){S.min=num(e.target.value);S.page=1;render()});
  $("max").addEventListener("input",function(e){S.max=num(e.target.value);S.page=1;render()});
  $("cats").addEventListener("click",function(e){var b=e.target.closest("button");if(!b)return;S.cat=b.getAttribute("data-cat");S.page=1;render()});
  $("pager").addEventListener("click",function(e){var b=e.target.closest("button");if(!b||b.disabled)return;S.page=parseInt(b.getAttribute("data-p"),10);render()});
  $("admin").addEventListener("change",function(e){S.admin=e.target.checked;S.armed=null;$("add").classList.toggle("on",S.admin);render()});
  $("list").addEventListener("click",function(e){
    var b=e.target.closest("[data-del]");if(!b)return;
    var id=parseInt(b.getAttribute("data-del"),10);
    if(S.armed===id){items=items.filter(function(x){return x.id!==id});S.armed=null;save()}else S.armed=id;
    render();
  });
  $("add").addEventListener("submit",function(e){
    e.preventDefault();
    var name=$("f-name").value.trim(),cat=$("f-cat").value.trim(),price=parseFloat($("f-price").value),stock=parseInt($("f-stock").value,10);
    var err="";
    if(name.length<2)err="Enter a product name of at least 2 characters.";
    else if(cat.length<2)err="Enter a category.";
    else if(!(price>=0))err="Enter a price of 0 or more.";
    else if(!(stock>=0))err="Enter a stock count of 0 or more.";
    $("err").textContent=err;
    if(err)return;
    items.push({id:nextId,name:name,cat:cat,price:Math.round(price*100)/100,stock:stock,sku:"SH-"+(1000+nextId-1)});
    nextId++;save();
    $("add").reset();$("f-stock").value=0;
    S.sort="new";$("sort").value="new";S.page=1;render();
  });
  render();
})();
</script>
</body>
</html>
