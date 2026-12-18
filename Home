#!/usr/bin/env bash
set -euo pipefail

# 1. Сайт
cat > index.html <<'EOF'
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Домашний уют — товары для дома</title>
<style>
  :root{--bg:#f5f2ec;--card:#fff;--ink:#2b2620;--muted:#7a736a;--accent:#b3541e;--accent-soft:#f3e3d8;--line:#e4ddd3}
  *{box-sizing:border-box}
  body{margin:0;font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;background:var(--bg);color:var(--ink)}
  header{position:sticky;top:0;z-index:20;background:#fff;border-bottom:1px solid var(--line);padding:14px 20px;display:flex;align-items:center;gap:16px;flex-wrap:wrap}
  header h1{margin:0;font-size:20px}
  .search{flex:1;min-width:180px;display:flex;gap:8px}
  .search input{flex:1;padding:9px 12px;border:1px solid var(--line);border-radius:8px;font-size:15px}
  .cart-btn{position:relative;background:var(--accent);color:#fff;border:none;border-radius:8px;padding:9px 16px;font-size:15px;cursor:pointer}
  .cart-btn .count{position:absolute;top:-6px;right:-6px;background:#2b2620;color:#fff;border-radius:50%;min-width:20px;height:20px;font-size:12px;display:flex;align-items:center;justify-content:center;padding:0 4px}
  nav{display:flex;gap:8px;padding:12px 20px;flex-wrap:wrap;background:#fff;border-bottom:1px solid var(--line)}
  nav button{padding:7px 14px;border:1px solid var(--line);background:#fff;border-radius:20px;font-size:14px;cursor:pointer}
  nav button.active{background:var(--accent);border-color:var(--accent);color:#fff}
  main{max-width:1100px;margin:0 auto;padding:24px 20px 60px}
  .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:18px}
  .card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:16px;display:flex;flex-direction:column;gap:10px}
  .card .img{height:150px;border-radius:10px;background:var(--accent-soft);display:flex;align-items:center;justify-content:center;font-size:38px}
  .card h3{margin:0;font-size:16px}
  .card .cat{color:var(--muted);font-size:13px;text-transform:uppercase;letter-spacing:.4px}
  .card .price{font-weight:700;font-size:17px}
  .card .price s{color:var(--muted);font-weight:400;font-size:14px;margin-right:6px}
  .card .desc{color:var(--muted);font-size:13.5px;line-height:1.45;flex:1}
  .card .add{background:var(--accent);color:#fff;border:none;border-radius:8px;padding:9px;font-size:14px;cursor:pointer}
  .card .add:disabled{background:var(--line);color:var(--muted);cursor:not-allowed}
  .empty{text-align:center;color:var(--muted);padding:60px 20px;grid-column:1/-1}
  aside{position:fixed;right:-340px;top:0;width:320px;height:100vh;background:#fff;border-left:1px solid var(--line);padding:20px;overflow-y:auto;transition:right .25s;z-index:30}
  aside.open{right:0}
  aside h2{margin-top:0;font-size:18px}
  aside .item{display:flex;justify-content:space-between;gap:10px;padding:9px 0;border-bottom:1px solid var(--line);font-size:14px}
  aside .x{background:none;border:none;color:var(--muted);cursor:pointer;font-size:16px}
  aside .total{font-weight:700;font-size:17px;margin:14px 0}
  aside .checkout{width:100%;background:var(--accent);color:#fff;border:none;border-radius:8px;padding:12px;font-size:15px;cursor:pointer}
  aside .close{background:none;border:none;font-size:22px;cursor:pointer;float:right}
  .overlay{position:fixed;inset:0;background:rgba(43,38,32,.35);display:none;z-index:25}
  .overlay.show{display:block}
  @media(max-width:640px){aside{width:100%;right:-100%} .search{flex-direction:column}}
</style>
</head>
<body>
<header>
  <h1>Домашний уют</h1>
  <div class="search"><input id="q" type="search" placeholder="Поиск: плед, кружка, лампа…"></div>
  <button class="cart-btn" id="cartToggle">🛒 Корзина <span class="count" id="cartCount">0</span></button>
</header>
<nav id="filters"></nav>
<main><div class="grid" id="grid"></div></main>
<div class="overlay" id="overlay"></div>
<aside id="cartPanel"><button class="close" id="cartClose">×</button><h2>Корзина</h2><div id="cartLines"></div><div class="total" id="cartTotal"></div><button class="checkout" id="checkout">Оформить заказ</button></aside>
<script>
const PRODUCTS=[
  {id:1,name:"Плед из мягкого хлопка",cat:"Текстиль",price:2490,old:3190,emoji:"🧺",desc:"Хлопок 220 г/м², 140×200 см."},
  {id:2,name:"Кружка с двойными стенками",cat:"Посуда",price:990,old:1290,emoji:"☕",desc:"350 мл, посудомойка — можно."},
  {id:3,name:"Настольная лампа LED",cat:"Свет",price:3290,old:0,emoji:"💡",desc:"3 уровня яркости, USB-C."},
