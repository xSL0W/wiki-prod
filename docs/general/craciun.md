---
outline: false
title: Craciun pe EliteGamers
description: Evenimentul de Craciun de pe EliteGamers RP. Colinde, cadouri pierdute, Caravana de Craciun, sania, Targul si Tombola lui Mos Craciun.
---

<style>
@font-face { font-family: 'Amatic SC'; font-weight: 700; font-display: swap; src: url('/font/amatic-sc-latin-700-normal.woff2') format('woff2'); }
.xms {
  --night: #0c1322;
  --panel: #121b2e;
  --panel2: #18233b;
  --line: #2a3654;
  --cream: #fbf1dc;
  --text: #e9edf5;
  --mute: #aeb7c9;
  --red: #c8322b;
  --red2: #e2574c;
  --gold: #e8b54a;
  --pine: #2f7d55;
  --wood: #3a2418;
  max-width: 1040px;
  margin: 0 auto;
  color: var(--text);
}
.xms *, .xms *::before, .xms *::after { box-sizing: border-box; }
.xms p, .xms li { margin: 0; line-height: 1.65; color: var(--text); }
.xms ul, .xms ol { list-style: none; padding: 0; margin: 0; }
.xms li + li { margin-top: 0; }
.xms b { color: #fff; font-weight: 650; }
.xms img { display: block; max-width: 100%; height: auto; }
.xms a { color: var(--cream); text-decoration: underline; text-decoration-color: var(--gold); text-underline-offset: 3px; }
.xms a:hover { color: #fff; }
.xms a:focus-visible { outline: 3px solid var(--gold); outline-offset: 3px; border-radius: 6px; }
.xms kbd, .xms code {
  display: inline-block; padding: 0.05rem 0.45rem; border-radius: 6px; font: 700 0.85em ui-monospace, Menlo, Consolas, monospace;
  color: var(--cream); background: var(--panel2); border: 1px solid var(--line); border-bottom-width: 3px; white-space: nowrap;
}
.xms code { border-bottom-width: 1px; color: var(--gold); }
.xms .mute { color: var(--mute); }
/* hero */
.xms-hero { position: relative; overflow: hidden; border-radius: 24px; border: 1px solid var(--line); background: var(--night); }
.xms-hero > img { width: 100%; aspect-ratio: 16 / 9; object-fit: cover; }
.xms-hero::after { content: ''; position: absolute; inset: 0; background: linear-gradient(90deg, rgba(8, 12, 24, 0.86) 0%, rgba(8, 12, 24, 0.5) 42%, transparent 70%), linear-gradient(0deg, rgba(8, 12, 24, 0.7), transparent 40%); }
.xms-hero .txt { position: absolute; z-index: 2; left: clamp(1.1rem, 4.5vw, 3rem); bottom: clamp(1.1rem, 4.5vw, 2.6rem); max-width: min(30rem, 62%); }
.xms-hero h1 {
  margin: 0 0 0.4rem; padding: 0; border: 0; font-family: 'Amatic SC', 'Segoe Print', cursive; font-weight: 700; color: var(--cream);
  font-size: clamp(2.6rem, 8.5vw, 5.6rem); line-height: 0.95; letter-spacing: 0.01em; text-shadow: 0 3px 18px rgba(0, 0, 0, 0.55);
}
.xms-hero .when { display: inline-block; margin-bottom: 0.7rem; padding: 0.2rem 0.8rem; border-radius: 999px; background: var(--red); color: #fff; font-weight: 700; font-size: 0.92rem; }
.xms-hero .lede { color: var(--cream); font-size: clamp(0.95rem, 1.6vw, 1.12rem); text-shadow: 0 1px 8px rgba(0, 0, 0, 0.7); }
/* a string of bulbs across the top of the hero */
.xms-bulbs { position: absolute; z-index: 3; top: 0; left: 0; right: 0; height: 40px; pointer-events: none;
  background:
    radial-gradient(circle at 50% 55%, #ffd98a 0 5px, rgba(255, 205, 110, 0.5) 6px, transparent 16px) 0 0 / 168px 40px,
    radial-gradient(circle at 50% 55%, #ff7a6b 0 5px, rgba(255, 110, 95, 0.5) 6px, transparent 16px) 42px 4px / 168px 40px,
    radial-gradient(circle at 50% 55%, #7df0a8 0 5px, rgba(110, 231, 160, 0.45) 6px, transparent 16px) 84px 0 / 168px 40px,
    radial-gradient(circle at 50% 55%, #8cc4ff 0 5px, rgba(124, 184, 255, 0.5) 6px, transparent 16px) 126px 4px / 168px 40px,
    linear-gradient(rgba(255, 255, 255, 0.22), rgba(255, 255, 255, 0.22)) 0 13px / 100% 1px no-repeat;
  animation: xms-twinkle 3.2s ease-in-out infinite alternate;
}
@keyframes xms-twinkle { from { opacity: 0.72; } to { opacity: 1; } }
/* falling snow inside the hero: two slow layers of dots */
.xms-snow { position: absolute; z-index: 1; inset: 0; pointer-events: none; opacity: 0.8;
  background-image: radial-gradient(circle, #fff 0 1.6px, transparent 2px), radial-gradient(circle, rgba(255, 255, 255, 0.8) 0 1.1px, transparent 1.6px), radial-gradient(circle, rgba(255, 255, 255, 0.6) 0 2.2px, transparent 2.8px);
  background-size: 190px 190px, 130px 130px, 310px 310px; background-position: 0 0, 40px 60px, 130px 20px;
  animation: xms-fall 16s linear infinite;
}
@keyframes xms-fall { to { background-position: 60px 380px, 10px 320px, 190px 330px; } }
/* jump links */
.xms-jump { display: flex; flex-wrap: wrap; gap: 0.5rem; margin: 1rem 0 0; }
.xms-jump a { text-decoration: none; padding: 0.4rem 0.9rem; border-radius: 999px; background: var(--panel); border: 1px solid var(--line); color: var(--mute); font-weight: 650; font-size: 0.9rem; }
.xms-jump a:hover { color: #fff; border-color: var(--gold); }
/* headings */
.xms .xms-h2 {
  margin: 3.4rem 0 0.3rem; padding: 0; border: 0; font-family: 'Amatic SC', 'Segoe Print', cursive; font-weight: 700; color: var(--cream);
  font-size: clamp(2.3rem, 6vw, 3.4rem); line-height: 1; letter-spacing: 0.01em; scroll-margin-top: 5rem;
}
.xms .xms-h2 + .xms-sub { color: var(--mute); max-width: 44rem; margin-bottom: 1.3rem; }
.xms .xms-h2::after { content: ''; display: block; width: 7.5rem; height: 12px; margin-top: 0.45rem; background: radial-gradient(circle at 6px 6px, var(--gold) 0 3px, transparent 3.5px) 0 0 / 22px 12px repeat-x; }
.xms .xms-h3 { margin: 0 0 0.45rem; padding: 0; border: 0; font-size: 1.08rem; font-weight: 750; color: #fff; letter-spacing: 0; line-height: 1.3; }
/* three steps of the whole event */
.xms-how { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 250px), 1fr)); gap: 0.9rem; margin-top: 1.2rem; counter-reset: how; }
.xms-how li { counter-increment: how; position: relative; padding: 1.1rem 1.1rem 1.1rem 4rem; background: var(--panel); border: 1px solid var(--line); border-radius: 18px; }
.xms-how li::before { content: counter(how); position: absolute; left: 1rem; top: 1rem; width: 2.2rem; height: 2.2rem; border-radius: 50%; display: grid; place-items: center; background: var(--gold); color: #2a1a05; font-weight: 800; }
.xms-how li p { color: var(--mute); }
/* picture + text rows */
.xms-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 340px), 1fr)); gap: 1.4rem; align-items: center; margin-top: 1.2rem; }
.xms-shot { margin: 0; border-radius: 18px; overflow: hidden; border: 1px solid var(--line); background: var(--night); }
.xms-shot img { width: 100%; }
.xms-shot figcaption { padding: 0.55rem 0.9rem; color: var(--mute); font-size: 0.86rem; background: var(--panel); border-top: 1px solid var(--line); }
.xms-wide { margin-top: 1.2rem; }
/* numbered steps */
.xms-steps { counter-reset: st; display: grid; gap: 0.55rem; }
.xms-steps li { counter-increment: st; position: relative; padding-left: 2.5rem; }
.xms-steps li::before { content: counter(st); position: absolute; left: 0; top: 0.15rem; width: 1.75rem; height: 1.75rem; border-radius: 50%; display: grid; place-items: center; background: var(--red); color: #fff; font-weight: 800; font-size: 0.85rem; }
/* plain facts */
.xms-facts { display: grid; gap: 0.45rem; }
.xms-facts li { position: relative; padding-left: 1.5rem; }
.xms-facts li::before { content: ''; position: absolute; left: 0.15rem; top: 0.55rem; width: 9px; height: 9px; border-radius: 50%; background: var(--gold); box-shadow: 0 0 8px rgba(232, 181, 74, 0.6); }
.xms-note, .xms-warn { margin: 1.1rem 0 0; padding: 0.85rem 1.1rem; border-radius: 14px; background: var(--panel); border: 1px solid var(--line); border-left: 5px solid var(--gold); }
.xms .xms-warn { border-left-color: var(--red2); color: #fff; font-weight: 650; }
.xms-duty { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 280px), 1fr)); gap: 0.9rem; margin-top: 1.2rem; }
.xms-duty div { display: grid; grid-template-columns: auto 1fr; gap: 1rem; align-items: center; padding: 1rem 1.2rem; background: var(--panel); border: 1px solid var(--line); border-radius: 18px; }
.xms-duty b { font-family: 'Amatic SC', 'Segoe Print', cursive; font-size: 3.6rem; line-height: 1; color: var(--gold); }
.xms-duty span { color: var(--text); }
/* the two currencies */
.xms-coins { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 280px), 1fr)); gap: 0.9rem; margin-top: 1.2rem; }
.xms-coin { display: grid; grid-template-columns: 5.5rem 1fr; gap: 1rem; align-items: center; padding: 1.1rem; background: var(--panel); border: 1px solid var(--line); border-radius: 18px; }
.xms-coin img { width: 5.5rem; height: 5.5rem; object-fit: contain; }
.xms-coin .use { display: inline-block; margin-top: 0.4rem; padding: 0.12rem 0.6rem; border-radius: 999px; font-size: 0.82rem; font-weight: 700; color: #2a1a05; background: var(--gold); }
.xms-coin p { color: var(--mute); }
/* table of sources */
.xms-table { width: 100%; margin: 1.2rem 0 0; border-collapse: separate; border-spacing: 0; display: table; border: 1px solid var(--line); border-radius: 18px; overflow: hidden; background: var(--panel); }
.xms-table th, .xms-table td { padding: 0.75rem 0.9rem; text-align: left; border: 0; border-top: 1px solid var(--line); background: transparent; vertical-align: top; }
.xms-table tr { background: transparent; border: 0; }
.xms-table thead th { border-top: 0; color: var(--mute); font-size: 0.82rem; font-weight: 700; background: var(--panel2); }
.xms-table td:first-child { font-weight: 700; color: #fff; }
.xms-table td .eg-item { width: 1.5em; height: 1.5em; }
.xms-table td small { display: block; color: var(--mute); font-weight: 400; font-size: 0.84rem; }
/* caravan hours */
.xms-hours { display: flex; flex-wrap: wrap; gap: 0.4rem; margin: 0.8rem 0 0.2rem; }
.xms-hours li { padding: 0.25rem 0.75rem; border-radius: 10px; background: var(--panel2); border: 1px solid var(--line); font: 700 0.95rem ui-monospace, Menlo, Consolas, monospace; color: var(--cream); }
/* city map with the caravan routes */
.xms-map { position: relative; margin: 1.2rem 0 0; border-radius: 18px; overflow: hidden; border: 1px solid var(--line); }
.xms-map > img { width: 100%; filter: saturate(0.75) brightness(0.72); }
.xms-routes { position: absolute; inset: 0; width: 100%; height: 100%; }
.xms-routes polyline { fill: none; stroke-width: 16; stroke-linejoin: round; stroke-linecap: round; stroke-dasharray: 2 30; opacity: 0.95; }
.xms-routes circle { stroke: #0b1220; stroke-width: 6; }
.xms-pin { position: absolute; transform: translate(-50%, -50%); width: 1.7rem; height: 1.7rem; border-radius: 50%; display: grid; place-items: center; color: #0b1220; font-weight: 800; font-size: 0.85rem; border: 2px solid #0b1220; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.6); }
.xms-legend { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 300px), 1fr)); gap: 0.4rem 1.2rem; margin-top: 0.9rem; }
.xms-legend li { display: grid; grid-template-columns: 1.6rem 1fr; gap: 0.6rem; align-items: start; color: var(--mute); font-size: 0.92rem; }
.xms-legend li span { color: var(--mute); }
.xms-legend .n { width: 1.5rem; height: 1.5rem; border-radius: 50%; display: grid; place-items: center; color: #0b1220; font-weight: 800; font-size: 0.8rem; margin-top: 0.1rem; }
/* the four carol roles */
.xms-roles { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 220px), 1fr)); gap: 0.9rem; margin-top: 1.2rem; }
.xms-role { background: var(--panel); border: 1px solid var(--line); border-radius: 18px; overflow: hidden; }
.xms-role img { width: 100%; aspect-ratio: 1; object-fit: cover; }
.xms-role div { padding: 0.9rem 1rem 1rem; }
.xms-role p { color: var(--mute); font-size: 0.94rem; }
.xms-role .keys { margin-top: 0.5rem; display: flex; flex-wrap: wrap; gap: 0.3rem; }
/* where Laponia is */
.xms-where { display: grid; grid-template-columns: minmax(0, 300px) 1fr; gap: 1.4rem; align-items: center; margin-top: 1.2rem; }
.xms-world { position: relative; border-radius: 18px; overflow: hidden; border: 1px solid var(--line); }
.xms-world img { width: 100%; filter: saturate(0.8) brightness(0.8); }
.xms-world .here { position: absolute; left: 17%; top: 10.8%; transform: translate(-50%, -50%); width: 2.6rem; height: 2.6rem; border-radius: 50%; border: 3px solid var(--gold); box-shadow: 0 0 0 4px rgba(232, 181, 74, 0.25), 0 0 18px rgba(232, 181, 74, 0.8); }
.xms-world .lbl { position: absolute; left: 27%; top: 8.4%; padding: 0.1rem 0.6rem; border-radius: 999px; background: var(--gold); color: #2a1a05; font-weight: 800; font-size: 0.85rem; }
.xms-ferry { position: relative; margin: 1.2rem 0 0; border-radius: 18px; overflow: hidden; border: 1px solid var(--line); }
.xms-ferry > img { width: 100%; filter: saturate(0.85) brightness(0.85); }
.xms-ferry > svg { position: absolute; inset: 0; width: 100%; height: 100%; }
.xms-ferry > svg path { fill: none; stroke: var(--cream); stroke-width: 0.6; stroke-dasharray: 1.6 1.4; stroke-linecap: round; }
.xms-ferry .dock, .xms-ferry .mos { position: absolute; transform: translate(-50%, -50%); width: 2rem; height: 2rem; border-radius: 50%; display: grid; place-items: center; border: 2px solid #0b1220; box-shadow: 0 2px 10px rgba(0, 0, 0, 0.7); }
.xms-ferry .dock { background: #4ea3ff; color: #06203f; }
.xms-ferry .mos { background: var(--gold); color: #2a1a05; }
.xms-ferry .dock svg, .xms-ferry .mos svg { width: 1.2rem; height: 1.2rem; }
.xms-ferry .tag { position: absolute; transform: translate(-50%, 0); padding: 0.1rem 0.6rem; border-radius: 999px; background: rgba(11, 18, 32, 0.88); border: 1px solid var(--line); color: var(--cream); font-weight: 700; font-size: 0.82rem; white-space: nowrap; }
/* the market stall: a striped awning over the price shelves */
.xms-stall { margin-top: 1.4rem; border-radius: 20px; overflow: hidden; border: 1px solid #5a3a26; background: var(--wood); }
.xms-awning { height: 58px; background: repeating-linear-gradient(90deg, var(--red) 0 44px, var(--cream) 44px 88px);
  -webkit-mask: radial-gradient(circle at 22px calc(100% - 22px), #000 21.5px, transparent 22px) 0 0 / 44px 100% repeat-x, linear-gradient(#000, #000) 0 0 / 100% calc(100% - 22px) no-repeat;
  mask: radial-gradient(circle at 22px calc(100% - 22px), #000 21.5px, transparent 22px) 0 0 / 44px 100% repeat-x, linear-gradient(#000, #000) 0 0 / 100% calc(100% - 22px) no-repeat;
}
.xms-stall .in { padding: 0.4rem clamp(0.8rem, 2.5vw, 1.4rem) 1.3rem; display: grid; gap: 1.2rem; }
.xms .xms-shelf .xms-h3 { font-family: 'Amatic SC', 'Segoe Print', cursive; font-size: 1.9rem; color: var(--cream); letter-spacing: 0.02em; margin-bottom: 0.5rem; }
.xms-shelf ul { display: grid; grid-template-columns: repeat(auto-fill, minmax(min(100%, 210px), 1fr)); gap: 0.6rem; }
.xms-shelf li { display: grid; grid-template-columns: 3rem 1fr; grid-template-areas: 'pic nm' 'pic pr' 'pic ch'; column-gap: 0.75rem; align-items: center; padding: 0.7rem 0.8rem; background: #1b2a26; border: 2px solid #8a6744; border-radius: 10px; }
.xms-shelf .pic { grid-area: pic; width: 3rem; height: 3rem; display: grid; place-items: center; color: var(--cream); }
.xms-shelf .pic img { max-width: 3rem; max-height: 3rem; object-fit: contain; }
.xms-shelf .pic svg { width: 2.2rem; height: 2.2rem; }
.xms-shelf .nm { grid-area: nm; color: #fff; font-weight: 650; font-size: 0.92rem; line-height: 1.25; }
.xms-shelf .pr { grid-area: pr; color: var(--mute); font-size: 0.85rem; }
.xms-shelf .pr b { font-family: 'Amatic SC', 'Segoe Print', cursive; font-size: 1.9rem; color: var(--gold); line-height: 1; margin-right: 0.2rem; }
.xms-shelf .ch { grid-area: ch; color: var(--mute); font-size: 0.8rem; }
.xms-shelf .ch::before { content: 'la tombola: '; }
/* the three prize cars */
.xms-cars { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 250px), 1fr)); gap: 0.9rem; margin-top: 1.2rem; }
.xms-car { position: relative; padding: 1rem 1rem 1.1rem; text-align: center; background: radial-gradient(90% 70% at 50% 60%, rgba(232, 181, 74, 0.16), transparent 70%), var(--panel); border: 1px solid var(--line); border-radius: 18px; }
.xms-car img { width: 100%; aspect-ratio: 16 / 9; object-fit: contain; }
.xms-car .rank { display: inline-block; padding: 0.1rem 0.7rem; border-radius: 999px; background: var(--gold); color: #2a1a05; font-weight: 800; font-size: 0.82rem; }
.xms-car b { display: block; margin-top: 0.3rem; font-size: 1.1rem; }
.xms-car span.p { color: var(--mute); font-size: 0.9rem; }
/* rarity bars of the raffle */
.xms-odds { display: grid; gap: 0.5rem; margin-top: 0.9rem; }
.xms-odds li { display: grid; grid-template-columns: 7.2rem 1fr 3.6rem; gap: 0.7rem; align-items: center; font-size: 0.92rem; }
.xms-odds .bar { height: 0.7rem; border-radius: 999px; background: var(--panel2); overflow: hidden; }
.xms-odds .bar i { display: block; height: 100%; border-radius: 999px; }
.xms-odds b { text-align: right; font-variant-numeric: tabular-nums; }
/* questions */
.xms-faq { display: grid; gap: 0.6rem; margin-top: 1.2rem; }
.xms-faq details { background: var(--panel); border: 1px solid var(--line); border-radius: 14px; padding: 0.2rem 1rem; }
.xms-faq summary { cursor: pointer; padding: 0.65rem 0; font-weight: 700; color: #fff; }
.xms-faq details p { padding: 0 0 0.85rem; color: var(--mute); }
.xms-foot { margin-top: 3rem; padding: 1.4rem; border-radius: 18px; text-align: center; background: var(--panel); border: 1px dashed var(--line); font-family: 'Amatic SC', 'Segoe Print', cursive; font-size: 2rem; color: var(--cream); line-height: 1.1; }
@media (max-width: 640px) {
  .xms-hero > img { aspect-ratio: 4 / 5; }
  .xms-hero .txt { max-width: 88%; }
  .xms-hero::after { background: linear-gradient(0deg, rgba(8, 12, 24, 0.92) 0%, rgba(8, 12, 24, 0.55) 55%, transparent 85%); }
  .xms-where { grid-template-columns: 1fr; }
  .xms-world { max-width: 260px; }
  .xms-table th, .xms-table td { padding: 0.6rem 0.55rem; font-size: 0.9rem; }
  .xms-pin { width: 1.3rem; height: 1.3rem; font-size: 0.7rem; }
}
@media (prefers-reduced-motion: reduce) { .xms-bulbs, .xms-snow { animation: none; } }
</style>
<div class="xms">
<section class="xms-hero">
<img src="/craciun/caravana.webp" alt="Camionul rosu al lui Mos Craciun, plin de luminite, pe un drum inzapezit, cu cadouri cazute in urma lui" width="1600" height="900">
<div class="xms-snow"></div>
<div class="xms-bulbs"></div>
<div class="txt">
<span class="when">19 decembrie - 2 ianuarie</span>
<h1>Craciun pe EliteGamers</h1>
<p class="lede">Ninge peste tot orasul. Mos Craciun trece cu caravana, la usi se canta colinde, iar in Laponia te asteapta targul si tombola.</p>
</div>
</section>
<nav class="xms-jump" aria-label="Sari la">
<a href="#moneda">Cadouri si Globuri</a>
<a href="#premiul-zilei">Premiul zilei</a>
<a href="#caravana">Caravana</a>
<a href="#colindat">Colindat</a>
<a href="#cadouri-pierdute">Cadourile pierdute</a>
<a href="#in-serviciu">Politie si SMIR</a>
<a href="#laponia">Laponia</a>
<a href="#targ">Targul</a>
<a href="#tombola">Tombola</a>
<a href="#sania">Sania</a>
</nav>
<h2 class="xms-h2" id="pe-scurt">Cum merge</h2>
<ol class="xms-how">
<li><h3 class="xms-h3">Aduni cadouri si globuri</h3><p>Colinzi, cauti cadourile pierdute, te tii dupa caravana sau doar joci 30 de minute pe zi.</p></li>
<li><h3 class="xms-h3">Mergi la Mos Craciun</h3><p>Il gasesti in Laponia, insula din nord-vestul hartii. Ajungi cu feribotul.</p></li>
<li><h3 class="xms-h3">Iti alegi premiul</h3><p>Cu cadourile cumperi din targ. Cu un glob invarti tombola.</p></li>
</ol>
<h2 class="xms-h2" id="moneda">Cadouri si Globuri</h2>
<p class="xms-sub">Evenimentul are doua obiecte. Pe amandoua le primesti din aceleasi activitati, dar le folosesti diferit.</p>
<figure class="xms-shot xms-wide"><img src="/craciun/moneda.webp" alt="Un cadou rosu cu funda aurie si un glob rosu de Craciun, in zapada" width="1600" height="900" loading="lazy"></figure>
<div class="xms-coins">
<div class="xms-coin"><img src="/items/xmas_gift.webp" alt=""><div><h3 class="xms-h3">Cadou de Craciun</h3><p>Banii evenimentului. Cu ei cumperi premii din Targul de Craciun.</p><span class="use">Il cheltui la targ</span></div></div>
<div class="xms-coin"><img src="/items/xmas_ornament.webp" alt=""><div><h3 class="xms-h3">Glob de Craciun</h3><p>Biletul de tombola. Un glob inseamna o invartire.</p><span class="use">1 glob = 1 invartire</span></div></div>
</div>
<ul class="xms-facts" style="margin-top:1.1rem">
<li>Nu cantaresc nimic, dar ai nevoie de un loc liber in inventar ca sa le primesti.</li>
<li>Sunt ale tale: le poti da altui jucator, le poti vinde in Piata sau le poti pune in depozit, in portbagaj si in torpedou.</li>
<li>Alt jucator nu ti le poate lua din buzunare.</li>
</ul>
<p class="xms-warn">Furatul de cadouri/globuri este interzis si se pedepseste.</p>
<table class="xms-table">
<thead><tr><th>De unde le iei</th><th><img class="eg-item" src="/items/xmas_gift.webp" alt="">Cadouri</th><th><img class="eg-item" src="/items/xmas_ornament.webp" alt="">Globuri</th></tr></thead>
<tbody>
<tr><td><a href="#premiul-zilei">Premiul zilei</a><small>30 de minute jucate</small></td><td>5 pe zi</td><td>cate 1 pe 25 decembrie si pe 1 ianuarie<small>in locul cadourilor din ziua aceea</small></td></tr>
<tr><td><a href="#caravana">Caravana de Craciun</a><small>de 8 ori pe zi</small></td><td>1 pentru fiecare cadou ridicat</td><td>1 pentru primii 5 jucatori ai fiecarei curse</td></tr>
<tr><td><a href="#colindat">Colindat</a><small>in echipa de 2-10 jucatori</small></td><td>5 pentru fiecare colind</td><td>1 la fiecare 20 de colinde</td></tr>
<tr><td><a href="#cadouri-pierdute">Cadourile pierdute</a><small>500 ascunse pe harta</small></td><td>1 pentru fiecare cadou gasit</td><td>1 la fiecare 100 de cadouri gasite</td></tr>
<tr><td><a href="#in-serviciu">Politie si SMIR</a><small>in serviciu</small></td><td>32 pe ora</td><td>1 la fiecare 3 ore</td></tr>
</tbody>
</table>
<h2 class="xms-h2" id="premiul-zilei">Premiul zilei</h2>
<p class="xms-sub">Cel mai simplu premiu: il primesti doar pentru ca joci.</p>
<ul class="xms-facts">
<li>Daca joci <b>30 de minute</b> intr-o zi, primesti <b>5 Cadouri de Craciun</b>.</li>
<li>Pe ecran ai cronometrul <b>Premiul zilei</b>, care iti arata cat mai ai.</li>
<li>Timpul in care esti AFK sau dormi nu se numara.</li>
<li>Pe <b>25 decembrie</b> si pe <b>1 ianuarie</b> primesti un <b>Glob de Craciun</b> in locul cadourilor.</li>
</ul>
<h2 class="xms-h2" id="caravana">Caravana de Craciun</h2>
<p class="xms-sub">Mos Craciun trece prin oras cu camionul si lasa cadouri in urma remorcii. Tu te tii dupa el si le ridici.</p>
<div class="xms-row">
<div>
<h3 class="xms-h3">Cand vine</h3>
<p>In fiecare zi, la ora fixa:</p>
<ul class="xms-hours"><li>16:00</li><li>17:00</li><li>18:00</li><li>19:00</li><li>20:00</li><li>21:00</li><li>22:00</li><li>23:00</li></ul>
<p class="mute">In chat scrie din ce cartier pleaca. Caravana apare cand ajunge primul jucator acolo, sta 2 minute pe loc, apoi porneste. Daca in 20 de minute nu vine nimeni, cursa nu se mai face.</p>
</div>
<ol class="xms-steps">
<li>Cauta pe harta <b>cercul verde</b>. Se misca odata cu camionul.</li>
<li>Mergi pe jos in spatele remorcii. Camionul merge incet, cu 10 km/h.</li>
<li>Apasa <kbd>E</kbd> langa un cadou si asteapta 5 secunde. Din masina nu poti.</li>
<li>La sfarsit, <b>primii 5</b> jucatori cu cele mai multe cadouri ridicate primesc cate un Glob.</li>
</ol>
</div>
<ul class="xms-facts" style="margin-top:1.1rem">
<li>O cursa are <b>5 opriri</b> si lasa <b>400 de cadouri</b>: cate 80 pana la fiecare oprire.</li>
<li>Un cadou sta pe jos 2 minute. Dupa aceea dispare.</li>
<li>Cat timp ridica cineva un cadou, alt jucator nu il poate lua.</li>
<li>Cadourile ramase pe drum se impart la sfarsit in parti egale intre jucatorii care au ridicat macar unul si sunt la cel mult 100 m de camion.</li>
<li>La ultima oprire caravana sta 90 de secunde, ca sa ai timp sa ajungi langa ea.</li>
<li>Traseul se alege la intamplare dintre cele 8 de mai jos. Numarul arata de unde pleaca.</li>
</ul>
<div class="xms-map">
<img src="/craciun/harta-oras.webp" alt="Harta orasului cu cele 8 trasee ale Caravanei de Craciun" width="1600" height="1222" loading="lazy">
<svg class="xms-routes" viewBox="-2100 -600 3800 2900" preserveAspectRatio="none" aria-hidden="true">
<polyline points="825,1547 763,2034 460,2025 307,1874 438,1619 298,1530" stroke="#f87171"/>
<circle cx="763" cy="2034" r="20" fill="#f87171"/>
<circle cx="460" cy="2025" r="20" fill="#f87171"/>
<circle cx="307" cy="1874" r="20" fill="#f87171"/>
<circle cx="438" cy="1619" r="20" fill="#f87171"/>
<circle cx="298" cy="1530" r="20" fill="#f87171"/>
<polyline points="-98,1537 -187,1658 44,1892 151,1800 -30,1360 -384,1682" stroke="#fbbf24"/>
<circle cx="-187" cy="1658" r="20" fill="#fbbf24"/>
<circle cx="44" cy="1892" r="20" fill="#fbbf24"/>
<circle cx="151" cy="1800" r="20" fill="#fbbf24"/>
<circle cx="-30" cy="1360" r="20" fill="#fbbf24"/>
<circle cx="-384" cy="1682" r="20" fill="#fbbf24"/>
<polyline points="-963,1240 -1010,1110 -1159,948 -1139,803 -1457,968 -1161,1481" stroke="#34d399"/>
<circle cx="-1010" cy="1110" r="20" fill="#34d399"/>
<circle cx="-1159" cy="948" r="20" fill="#34d399"/>
<circle cx="-1139" cy="803" r="20" fill="#34d399"/>
<circle cx="-1457" cy="968" r="20" fill="#34d399"/>
<circle cx="-1161" cy="1481" r="20" fill="#34d399"/>
<polyline points="-533,1116 -609,834 -190,929 -217,521 -111,224 -356,199" stroke="#60a5fa"/>
<circle cx="-609" cy="834" r="20" fill="#60a5fa"/>
<circle cx="-190" cy="929" r="20" fill="#60a5fa"/>
<circle cx="-217" cy="521" r="20" fill="#60a5fa"/>
<circle cx="-111" cy="224" r="20" fill="#60a5fa"/>
<circle cx="-356" cy="199" r="20" fill="#60a5fa"/>
<polyline points="948,1001 1114,833 1174,762 1179,663 1180,541 949,151" stroke="#f472b6"/>
<circle cx="1114" cy="833" r="20" fill="#f472b6"/>
<circle cx="1174" cy="762" r="20" fill="#f472b6"/>
<circle cx="1179" cy="663" r="20" fill="#f472b6"/>
<circle cx="1180" cy="541" r="20" fill="#f472b6"/>
<circle cx="949" cy="151" r="20" fill="#f472b6"/>
<polyline points="944,576 785,729 614,1027 181,1014 356,1334 234,1633" stroke="#a78bfa"/>
<circle cx="785" cy="729" r="20" fill="#a78bfa"/>
<circle cx="614" cy="1027" r="20" fill="#a78bfa"/>
<circle cx="181" cy="1014" r="20" fill="#a78bfa"/>
<circle cx="356" cy="1334" r="20" fill="#a78bfa"/>
<circle cx="234" cy="1633" r="20" fill="#a78bfa"/>
<polyline points="467,-108 244,-193 -6,-249 41,158 269,360 69,708" stroke="#fb923c"/>
<circle cx="244" cy="-193" r="20" fill="#fb923c"/>
<circle cx="-6" cy="-249" r="20" fill="#fb923c"/>
<circle cx="41" cy="158" r="20" fill="#fb923c"/>
<circle cx="269" cy="360" r="20" fill="#fb923c"/>
<circle cx="69" cy="708" r="20" fill="#fb923c"/>
<polyline points="-1719,-6 -1103,746 -661,666 -66,937 48,1114 -495,861" stroke="#2dd4bf"/>
<circle cx="-1103" cy="746" r="20" fill="#2dd4bf"/>
<circle cx="-661" cy="666" r="20" fill="#2dd4bf"/>
<circle cx="-66" cy="937" r="20" fill="#2dd4bf"/>
<circle cx="48" cy="1114" r="20" fill="#2dd4bf"/>
<circle cx="-495" cy="861" r="20" fill="#2dd4bf"/>
</svg>
<span class="xms-pin" style="left:76.97%;top:74.03%;background:#f87171">1</span>
<span class="xms-pin" style="left:52.69%;top:73.69%;background:#fbbf24">2</span>
<span class="xms-pin" style="left:29.93%;top:63.46%;background:#34d399">3</span>
<span class="xms-pin" style="left:41.23%;top:59.18%;background:#60a5fa">4</span>
<span class="xms-pin" style="left:80.22%;top:55.20%;background:#f472b6">5</span>
<span class="xms-pin" style="left:80.11%;top:40.55%;background:#a78bfa">6</span>
<span class="xms-pin" style="left:67.56%;top:16.95%;background:#fb923c">7</span>
<span class="xms-pin" style="left:10.03%;top:20.47%;background:#2dd4bf">8</span>
</div>
<ul class="xms-legend">
<li><span class="n" style="background:#f87171">1</span><span><b>La Mesa</b> → Cypress Flats, Rancho, Davis</span></li>
<li><span class="n" style="background:#fbbf24">2</span><span><b>Senora Fwy</b> → Chamberlain Hills, Davis, Strawberry, La Puerta</span></li>
<li><span class="n" style="background:#34d399">3</span><span><b>La Puerta</b> → Vespucci Canals, Del Perro Beach, Vespucci Beach</span></li>
<li><span class="n" style="background:#60a5fa">4</span><span><b>Little Seoul</b> → Little Seoul, Pillbox Hill, Downtown, Burton</span></li>
<li><span class="n" style="background:#f472b6">5</span><span><b>Murrieta Heights</b> → Murrieta Heights, Mirror Park, East Vinewood</span></li>
<li><span class="n" style="background:#a78bfa">6</span><span><b>Mirror Park</b> → La Mesa, Pillbox Hill, Strawberry, Davis</span></li>
<li><span class="n" style="background:#fb923c">7</span><span><b>Downtown Vinewood</b> → Downtown Vinewood, West Vinewood, Hawick, Alta, Pillbox Hill</span></li>
<li><span class="n" style="background:#2dd4bf">8</span><span><b>Richman</b> → Vespucci Canals, Little Seoul, Pillbox Hill, Little Seoul</span></li>
</ul>
<h2 class="xms-h2" id="colindat">Colindat</h2>
<p class="xms-sub">Iti strangi echipa, mergeti la o casa si cantati un colind. Fiecare are rolul lui si isi canta partea.</p>
<p class="xms-note"><b>La un colind canta intre 2 si 10 jucatori.</b> Singur nu poti incepe colindul. Daca sunteti mai multi de 10 la usa, canta doar 10.</p>
<figure class="xms-shot xms-wide"><img src="/craciun/colinde.webp" alt="Veranda unei case impodobite de Craciun, cu o chitara si un pupitru in fata usii" width="1600" height="900" loading="lazy"></figure>
<div class="xms-row" style="align-items:start">
<ol class="xms-steps">
<li>Scrie <code>/quest</code> si alege <b>Colindat</b>.</li>
<li>Deschide din nou <code>/quest</code> si deschide <b>Echipa de colindatori</b>. Aveti nevoie de <b>2 pana la 10</b> jucatori.</li>
<li>Tot din <code>/quest</code>, la <b>Rolurile colindatorilor</b>, alege rolul fiecaruia.</li>
<li>Mergeti la casa marcata pe harta. Aveti si traseu pe GPS.</li>
<li>Stati toti langa usa si apasati <kbd>E</kbd> pe <b>Incepe colindul</b>.</li>
<li>Cantati colindul pana la capat.</li>
</ol>
<ul class="xms-facts">
<li>Cine ia cel putin <b>40%</b> la colind primeste <b>5 Cadouri</b>.</li>
<li>La fiecare <b>20 de colinde</b> primesti un <b>Glob</b>.</li>
<li>Echipa are nevoie de cel putin <b>3 roluri diferite</b>. Daca sunteti doar doi, ajung 2 roluri.</li>
<li>Rolurile alese raman si la urmatoarele colinde. Cine nu are rol ales primeste la usa unul pe care nu-l are nimeni.</li>
<li>Canta doar colegii de echipa aflati langa usa.</li>
</ul>
</div>
<div class="xms-roles">
<article class="xms-role"><img src="/craciun/joc-singer.webp" alt="Ecranul solistului: versul colindului si microfonul deschis" width="720" height="720" loading="lazy"><div><h3 class="xms-h3">Solist</h3><p>Canti la microfon, cu vocea ta. Canta doar cat timp scrie CANTA pe ecran.</p></div></article>
<article class="xms-role"><img src="/craciun/joc-guitar.webp" alt="Ecranul chitaristului: note care coboara pe patru coloane" width="720" height="720" loading="lazy"><div><h3 class="xms-h3">Chitarist</h3><p>Apasa sageata cand nota ajunge pe linia rosie.</p><p class="keys"><kbd>←</kbd><kbd>↑</kbd><kbd>↓</kbd><kbd>→</kbd></p></div></article>
<article class="xms-role"><img src="/craciun/joc-bongos.webp" alt="Ecranul tobosarului: doua tobe, stanga si dreapta" width="720" height="720" loading="lazy"><div><h3 class="xms-h3">Tobosar</h3><p>Ai doua tobe. Loveste cand cercul se strange pe toba.</p><p class="keys"><kbd>←</kbd><kbd>→</kbd> sau <kbd>Q</kbd><kbd>E</kbd></p></div></article>
<article class="xms-role"><img src="/craciun/joc-dancer.webp" alt="Ecranul dansatorului: sageti care urca spre randul de sus" width="720" height="720" loading="lazy"><div><h3 class="xms-h3">Dansator</h3><p>Apasa sageata cand ajunge sus. Cu cat nimeresti mai multe la rand, cu atat dansezi mai tare.</p><p class="keys"><kbd>←</kbd><kbd>↑</kbd><kbd>↓</kbd><kbd>→</kbd> sau <kbd>W</kbd><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd></p></div></article>
</div>
<h2 class="xms-h2" id="cadouri-pierdute">Cadourile pierdute</h2>
<p class="xms-sub">Mos Craciun a pierdut 500 de cadouri pe toata harta. Gaseste-le.</p>
<div class="xms-row">
<figure class="xms-shot"><img src="/craciun/cadouri-pierdute.webp" alt="Un cadou in zapada, sub o raza de lumina, intre brazi" width="1600" height="900" loading="lazy"></figure>
<ol class="xms-steps">
<li>Scrie <code>/quest</code> si alege <b>Gaseste cadourile pierdute</b>.</li>
<li>Pe harta apar <b>cercuri verzi</b>. Cadoul e undeva in cerc, nu fix in mijloc.</li>
<li>Cauta in zona. De aproape, cadoul are un semn deasupra.</li>
<li>Apasa <kbd>E</kbd> langa el si asteapta 3 secunde.</li>
</ol>
</div>
<ul class="xms-facts" style="margin-top:1.1rem">
<li>Fiecare cadou gasit iti da <b>1 Cadou de Craciun</b>.</li>
<li>La fiecare <b>100 de cadouri</b> gasite primesti un <b>Glob</b>. In total, 5 globuri.</li>
<li>Cele 500 de cadouri sunt doar ale tale. Nu ti le poate lua altcineva.</li>
<li>Pe ecran vezi cate ai gasit. Daca opresti questul, numaratoarea ramane.</li>
<li>Poti avea un singur quest pornit: ori colindat, ori cadourile pierdute. Il schimbi din <code>/quest</code>.</li>
</ul>
<h2 class="xms-h2" id="in-serviciu">Politie si SMIR</h2>
<p class="xms-sub">Politistii si medicii SMIR primesc cadouri si globuri cat sunt in serviciu. Asa pot ramane la post si ajuta cetatenii fara sa piarda evenimentul.</p>
<figure class="xms-shot xms-wide"><img src="/craciun/in-serviciu.webp" alt="O masina de politie si o ambulanta SMIR in zapada, cu girofarurile aprinse si cu cadouri si globuri in fata lor" width="1600" height="900" loading="lazy"></figure>
<div class="xms-duty">
<div><b>32</b><span><img class="eg-item" src="/items/xmas_gift.webp" alt="">Cadouri de Craciun pentru fiecare ora in serviciu</span></div>
<div><b>1</b><span><img class="eg-item" src="/items/xmas_ornament.webp" alt="">Glob de Craciun la fiecare a treia ora in serviciu</span></div>
</div>
<ul class="xms-facts" style="margin-top:1.1rem">
<li>Le primesti si daca esti politist, si daca esti medic SMIR.</li>
<li>Ora se numara doar cat esti in serviciu si joci. Daca esti AFK sau dormi, nu se numara.</li>
<li>Cadourile de la caravana le poti ridica doar cand nu esti in serviciu si au trecut cel putin 20 de minute de cand ai iesit.</li>
<li>Cat esti in serviciu nu poti ridica nici cadourile pierdute.</li>
<li>Cand iesi din serviciu poti colinda si poti cauta cadourile pierdute, ca orice jucator.</li>
</ul>
<h2 class="xms-h2" id="laponia">Laponia</h2>
<p class="xms-sub">Oraselul lui Mos Craciun. Aici iti schimbi cadourile si globurile pe premii.</p>
<!--LAPONIA-->
<div class="xms-where">
<div class="xms-world"><img src="/craciun/harta.webp" alt="Harta: Laponia este insula mica din nord-vest" width="900" height="1350" loading="lazy"><span class="here"></span><span class="lbl">Laponia</span></div>
<ol class="xms-steps">
<li>Laponia e insula mica din <b>nord-vestul hartii</b>, la vest de Paleto Bay. Ajungi acolo <a href="#feribot">cu feribotul</a>.</li>
<li>Pe harta, Mos Craciun are un <b>trofeu galben</b>: «Eveniment de Craciun».</li>
<li>Mergi la el si apasa <kbd>E</kbd>.</li>
<li>Alege <b>Magazin</b> pentru targ sau <b>Tombola</b>.</li>
</ol>
</div>
<h3 class="xms-h3" id="feribot" style="margin-top:2rem">Cum ajungi: cu feribotul</h3>
<p class="xms-note"><b>In Laponia ajungi cu feribotul.</b> Traversarea este gratuita si dureaza 15 secunde.</p>
<div class="xms-ferry">
<img src="/craciun/harta-feribot.webp" alt="Harta coastei de nord-vest: debarcaderul de pe continent, debarcaderul de pe insula si Mos Craciun, cu traseul feribotului intre ele" width="1092" height="1092" loading="lazy">
<svg viewBox="0 0 100 100" preserveAspectRatio="none" aria-hidden="true"><path d="M70.4 87 Q48 62 37.7 21.4"/></svg>
<span class="dock" style="left:70.4%;top:87%"><svg viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M6 6h12v9.96L12 18l-6-2.04zm3-2V1h6v3zM3.94 19H4c1.6 0 3.02-.88 4-2c.98 1.12 2.4 2 4 2s3.02-.88 4-2c.98 1.12 2.4 2 4 2h.05l1.9-6.68c.11-.37.04-1.06-.66-1.28L20 10.62V6c0-1.1-.9-2-2-2h-3v2h3v3.97L12 8L6 9.97V6h3V4H6c-1.1 0-2 .9-2 2v4.62l-1.29.42c-.63.19-.81.84-.66 1.28zM20 21c-1.39 0-2.78-.47-4-1.32c-2.44 1.71-5.56 1.71-8 0C6.78 20.53 5.39 21 4 21H2v2h2c1.38 0 2.74-.35 4-.99c2.52 1.29 5.48 1.29 8 0c1.26.65 2.62.99 4 .99h2v-2z"/></svg></span>
<span class="tag" style="left:70.4%;top:91.5%">Feribot: continent</span>
<span class="dock" style="left:37.7%;top:21.4%"><svg viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M6 6h12v9.96L12 18l-6-2.04zm3-2V1h6v3zM3.94 19H4c1.6 0 3.02-.88 4-2c.98 1.12 2.4 2 4 2s3.02-.88 4-2c.98 1.12 2.4 2 4 2h.05l1.9-6.68c.11-.37.04-1.06-.66-1.28L20 10.62V6c0-1.1-.9-2-2-2h-3v2h3v3.97L12 8L6 9.97V6h3V4H6c-1.1 0-2 .9-2 2v4.62l-1.29.42c-.63.19-.81.84-.66 1.28zM20 21c-1.39 0-2.78-.47-4-1.32c-2.44 1.71-5.56 1.71-8 0C6.78 20.53 5.39 21 4 21H2v2h2c1.38 0 2.74-.35 4-.99c2.52 1.29 5.48 1.29 8 0c1.26.65 2.62.99 4 .99h2v-2z"/></svg></span>
<span class="tag" style="left:47%;top:24.5%">Feribot: insula</span>
<span class="mos" style="left:28.9%;top:17%"><svg viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M18 2c-.9 0-2 1-2 2H8c0-1-1.1-2-2-2H2v9c0 1 1 2 2 2h2.2c.4 2 1.7 3.700 3.800 4v2.080C8 19.540 8 22 8 22h8s0-2.460-2-2.920V17c2.100-.300 3.400-2 3.800-4H20c1 0 2-1 2-2V2zM6 11H4V4h2zm14 0h-2V4h2z"/></svg></span>
<span class="tag" style="left:20%;top:9.5%">Mos Craciun</span>
</div>
<div class="xms-row" style="align-items:start">
<ol class="xms-steps">
<li>Mergi la <b>debarcaderul de pe continent</b>, pe coasta de la nord de padurea Paleto. Pe harta are o barca albastra: «Feribot».</li>
<li>Intra pe jos in cercul rosu de la debarcader si apasa <kbd>E</kbd>.</li>
<li>Alege <b>Debarcader pe insula</b>. Dupa 15 secunde esti in Laponia.</li>
<li>La intoarcere faci la fel din debarcaderul de pe insula si alegi <b>Debarcader pe continent</b>.</li>
</ol>
<ul class="xms-facts">
<li>Feribotul te duce doar pe tine, fara masina.</li>
<li>Langa fiecare debarcader este un garaj personal de vehicule.</li>
<li>Nu poti lua feribotul cat esti mort, incatusat sau inchis.</li>
</ul>
</div>
<h2 class="xms-h2" id="targ">Targul de Craciun</h2>
<p class="xms-sub">La targ platesti cu Cadouri de Craciun. Premiile pe care nu ti le permiti inca apar estompate.</p>
<figure class="xms-shot xms-wide"><img src="/craciun/targ.webp" alt="Taraba lui Mos Craciun, cu acoperis in dungi rosii si albe, luminite si rafturi cu cadouri" width="1600" height="900" loading="lazy"></figure>
<figure class="xms-shot xms-wide"><img src="/craciun/ui-targ.webp" alt="Fereastra targului: premiile din categoria Obiecte Premium, cu pretul in cadouri" width="1600" height="900" loading="lazy"><figcaption>Asa arata targul in joc. Sus in dreapta vezi cate cadouri ai.</figcaption></figure>
<div class="xms-stall">
<div class="xms-awning"></div>
<div class="in">
<div class="xms-shelf"><h3 class="xms-h3">Bani</h3><ul>
<li><span class="pic"><img src="/items/money.webp" alt="" loading="lazy"></span><span class="nm">€30,000</span><span class="pr"><b>20</b> de cadouri</span><span class="ch">29,0%</span></li>
<li><span class="pic"><img src="/items/money.webp" alt="" loading="lazy"></span><span class="nm">€60,000</span><span class="pr"><b>40</b> de cadouri</span><span class="ch">14,5%</span></li>
<li><span class="pic"><img src="/items/money.webp" alt="" loading="lazy"></span><span class="nm">€120,000</span><span class="pr"><b>80</b> de cadouri</span><span class="ch">7,2%</span></li>
<li><span class="pic"><img src="/items/money.webp" alt="" loading="lazy"></span><span class="nm">€240,000</span><span class="pr"><b>160</b> de cadouri</span><span class="ch">3,6%</span></li>
<li><span class="pic"><img src="/items/money.webp" alt="" loading="lazy"></span><span class="nm">€600,000</span><span class="pr"><b>400</b> de cadouri</span><span class="ch">1,4%</span></li>
<li><span class="pic"><img src="/items/money.webp" alt="" loading="lazy"></span><span class="nm">€1,200,000</span><span class="pr"><b>800</b> de cadouri</span><span class="ch">0,72%</span></li>
</ul></div>
<div class="xms-shelf"><h3 class="xms-h3">Arme</h3><ul>
<li><span class="pic"><img src="/items/WEAPON_COMBATPISTOL.webp" alt="" loading="lazy"></span><span class="nm">Combat Pistol</span><span class="pr"><b>150</b> de cadouri</span><span class="ch">3,9%</span></li>
<li><span class="pic"><img src="/items/WEAPON_MACHINEPISTOL.webp" alt="" loading="lazy"></span><span class="nm">Machine Pistol</span><span class="pr"><b>200</b> de cadouri</span><span class="ch">2,9%</span></li>
<li><span class="pic"><img src="/items/WEAPON_MICROSMG.webp" alt="" loading="lazy"></span><span class="nm">Micro SMG</span><span class="pr"><b>225</b> de cadouri</span><span class="ch">2,6%</span></li>
<li><span class="pic"><img src="/items/WEAPON_COMPACTRIFLE.webp" alt="" loading="lazy"></span><span class="nm">Compact Rifle</span><span class="pr"><b>250</b> de cadouri</span><span class="ch">2,3%</span></li>
<li><span class="pic"><img src="/items/WEAPON_ASSAULTRIFLE.webp" alt="" loading="lazy"></span><span class="nm">Assault Rifle</span><span class="pr"><b>300</b> de cadouri</span><span class="ch">1,9%</span></li>
<li><span class="pic"><img src="/items/WEAPON_TACTICALRIFLE.webp" alt="" loading="lazy"></span><span class="nm">Tactical Rifle</span><span class="pr"><b>350</b> de cadouri</span><span class="ch">1,7%</span></li>
</ul></div>
<div class="xms-shelf"><h3 class="xms-h3">Obiecte Premium</h3><ul>
<li><span class="pic"><img src="/items/eg_coin.webp" alt="" loading="lazy"></span><span class="nm">1x EG Coin</span><span class="pr"><b>150</b> de cadouri</span><span class="ch">3,9%</span></li>
<li><span class="pic"><img src="/items/premium_backpack.webp" alt="" loading="lazy"></span><span class="nm">Ghiozdan Premium (2 saptamani)</span><span class="pr"><b>325</b> de cadouri</span><span class="ch">1,8%</span></li>
<li><span class="pic"><img src="/items/sledge.webp" alt="" loading="lazy"></span><span class="nm">Sanie Pliabila</span><span class="pr"><b>60</b> de cadouri</span><span class="ch">9,7%</span></li>
<li><span class="pic"><img src="/items/antilag.webp" alt="" loading="lazy"></span><span class="nm">Antilag</span><span class="pr"><b>475</b> de cadouri</span><span class="ch">1,2%</span></li>
<li><span class="pic"><img src="/items/document.webp" alt="" loading="lazy"></span><span class="nm">Licenta operator drone (30 de zile)</span><span class="pr"><b>475</b> de cadouri</span><span class="ch">1,2%</span></li>
<li><span class="pic"><svg viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M20.57 14.86 22 13.43 20.57 12 17 15.57 8.43 7 12 3.43 10.57 2 9.14 3.43 7.71 2 5.57 4.14 4.14 2.71 2.71 4.14l1.43 1.43L2 7.71l1.43 1.43L2 10.57 3.43 12 7 8.43 15.57 17 12 20.57 13.43 22l1.43-1.43L16.29 22l2.14-2.14 1.43 1.43 1.43-1.43-1.43-1.43L22 16.29z"/></svg></span><span class="nm">Sala: stamina si putere la maxim</span><span class="pr"><b>575</b> de cadouri</span><span class="ch">1,0%</span></li>
<li><span class="pic"><img src="/items/sistem_audio.webp" alt="" loading="lazy"></span><span class="nm">Sistem Audio (CarPlay)</span><span class="pr"><b>325</b> de cadouri</span><span class="ch">1,8%</span></li>
<li><span class="pic"><img src="/items/jante_premium_a.webp" alt="" loading="lazy"></span><span class="nm">Jante Premium A</span><span class="pr"><b>475</b> de cadouri</span><span class="ch">1,2%</span></li>
<li><span class="pic"><img src="/items/jante_premium_b.webp" alt="" loading="lazy"></span><span class="nm">Jante Premium B</span><span class="pr"><b>475</b> de cadouri</span><span class="ch">1,2%</span></li>
<li><span class="pic"><svg viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M22 9v11h-2v-9H4v9H2V9l10-4zm-3 4H5v2h14zm0 3H5v2h14zm0 3H5v1h14z"/></svg></span><span class="nm">+1 Slot Garaj (Permanent)</span><span class="pr"><b>475</b> de cadouri</span><span class="ch">1,2%</span></li>
</ul></div>
<div class="xms-shelf"><h3 class="xms-h3">VIP</h3><ul>
<li><span class="pic"><svg viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M5 16 3 5l5.5 5L12 4l3.5 6L21 5l-2 11zm14 3a1 1 0 0 1-1 1H6a1 1 0 0 1-1-1v-1h14z"/></svg></span><span class="nm">VIP Silver (1 luna)</span><span class="pr"><b>475</b> de cadouri</span><span class="ch">1,2%</span></li>
<li><span class="pic"><svg viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M5 16 3 5l5.5 5L12 4l3.5 6L21 5l-2 11zm14 3a1 1 0 0 1-1 1H6a1 1 0 0 1-1-1v-1h14z"/></svg></span><span class="nm">VIP Gold (1 luna)</span><span class="pr"><b>575</b> de cadouri</span><span class="ch">1,0%</span></li>
<li><span class="pic"><svg viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M5 16 3 5l5.5 5L12 4l3.5 6L21 5l-2 11zm14 3a1 1 0 0 1-1 1H6a1 1 0 0 1-1-1v-1h14z"/></svg></span><span class="nm">VIP Platinum (1 luna)</span><span class="pr"><b>825</b> de cadouri</span><span class="ch">0,70%</span></li>
</ul></div>
<div class="xms-shelf"><h3 class="xms-h3">Vehicule</h3><ul>
<li><span class="pic"><img src="/craciun/masina-d73cs.webp" alt="" loading="lazy"></span><span class="nm">Obey 3 CS</span><span class="pr"><b>1400</b> de cadouri</span><span class="ch">0,41%</span></li>
<li><span class="pic"><img src="/craciun/masina-ubmw4.webp" alt="" loading="lazy"></span><span class="nm">Ubermacht W4</span><span class="pr"><b>1700</b> de cadouri</span><span class="ch">0,34%</span></li>
<li><span class="pic"><img src="/craciun/masina-t20gtr.webp" alt="" loading="lazy"></span><span class="nm">Progen T20 GTR</span><span class="pr"><b>2000</b> de cadouri</span><span class="ch">0,29%</span></li>
</ul></div>
</div>
</div>
<p class="mute" style="margin-top:0.7rem">Preturile se pot schimba in timpul evenimentului. Cele din joc sunt cele bune.</p>
<h3 class="xms-h3" style="margin-top:2rem">Cele trei masini de Craciun</h3>
<div class="xms-cars">
<div class="xms-car"><img src="/craciun/masina-t20gtr.webp" alt="Progen T20 GTR rosu" width="720" height="405" loading="lazy"><span class="rank">Premiul 1</span><b>Progen T20 GTR</b><span class="p">2000 de cadouri</span></div>
<div class="xms-car"><img src="/craciun/masina-ubmw4.webp" alt="Ubermacht W4" width="720" height="405" loading="lazy"><span class="rank">Premiul 2</span><b>Ubermacht W4</b><span class="p">1700 de cadouri</span></div>
<div class="xms-car"><img src="/craciun/masina-d73cs.webp" alt="Obey 3 CS" width="720" height="405" loading="lazy"><span class="rank">Premiul 3</span><b>Obey 3 CS</b><span class="p">1400 de cadouri</span></div>
</div>
<p class="mute" style="margin-top:0.7rem">Le poti cumpara din targ sau castiga la tombola.</p>
<h2 class="xms-h2" id="tombola">Tombola de Craciun</h2>
<p class="xms-sub">O invartire costa un Glob de Craciun. Castigi mereu ceva.</p>
<figure class="xms-shot xms-wide"><img src="/craciun/ui-tombola.webp" alt="Fereastra tombolei: banda cu premii, butonul Invarte si lista cu ce poti castiga" width="1600" height="900" loading="lazy"><figcaption>In dreapta ai lista cu toate premiile si sansa fiecaruia.</figcaption></figure>
<div class="xms-row" style="align-items:start">
<ul class="xms-facts">
<li>Tot ce se vinde la targ se poate castiga si la tombola.</li>
<li>Cu cat un premiu e mai scump la targ, cu atat il castigi mai rar.</li>
<li>Mai mult de jumatate din invartiri dau bani: de la 30.000 € la 1.200.000 €.</li>
<li>Sansa fiecarui premiu o vezi mai sus, in lista de la targ.</li>
</ul>
<ul class="xms-odds">
<li><span>Comun</span><span class="bar"><i style="width:43.5%;background:#9ca3af"></i></span><b>43,5%</b></li>
<li><span>Neobisnuit</span><span class="bar"><i style="width:31.2%;background:#34d399"></i></span><b>31,2%</b></li>
<li><span>Rar</span><span class="bar"><i style="width:13.5%;background:#60a5fa"></i></span><b>13,5%</b></li>
<li><span>Epic</span><span class="bar"><i style="width:9.3%;background:#a78bfa"></i></span><b>9,3%</b></li>
<li><span>Legendar</span><span class="bar"><i style="width:2.5%;background:#fbbf24"></i></span><b>2,5%</b></li>
</ul>
</div>
<h2 class="xms-h2" id="sania">Sania pliabila</h2>
<p class="xms-sub">O sanie pe care o tii in inventar si o scoti oriunde e zapada. Costa 60 de cadouri la targ.</p>
<div class="xms-row">
<figure class="xms-shot"><img src="/craciun/sanie.webp" alt="O sanie cu cadre de metal si scanduri de lemn, in zapada, cu doua cadouri pe ea" width="1600" height="900" loading="lazy"></figure>
<ol class="xms-steps">
<li>Coboara din masina si foloseste <b><img class="eg-item" src="/items/sledge.webp" alt="">Sania Pliabila</b> din inventar.</li>
<li>Sania apare in fata ta. Urca pe ea ca pe orice vehicul si da-i drumul.</li>
<li>Cand ai terminat, uita-te la sanie, apasa <kbd>G</kbd> si alege <b>Strange sania</b>. Se intoarce in inventar.</li>
</ol>
</div>
<ul class="xms-facts" style="margin-top:1.1rem">
<li>Merge doar pe zapada. Fara zapada abia se taraste.</li>
<li>Nu o poti strange cat sta cineva pe ea.</li>
</ul>
<h2 class="xms-h2" id="intrebari">Intrebari</h2>
<div class="xms-faq">
<details><summary>Pot face mai multe activitati in aceeasi zi?</summary><p>Da. Premiul zilei si caravana se aduna cu restul. Dintre colindat si cadourile pierdute poti avea pornit unul singur, dar il schimbi din /quest de cate ori vrei.</p></details>
<details><summary>Nu am primit cadourile. De ce?</summary><p>Cel mai des, nu aveai loc in inventar. Cadourile nu cantaresc nimic, dar le trebuie un loc liber. La colindat trebuie sa iei si cel putin 40%.</p></details>
<details><summary>Pot colinda singur?</summary><p>Nu. La usa trebuie sa fiti cel putin doi din aceeasi echipa.</p></details>
<details><summary>Ce fac cu cadourile daca nu vreau nimic de la targ?</summary><p>Le poti vinde altor jucatori in Piata sau le poti schimba la targ pe bani.</p></details>
</div>
<p class="xms-foot">Craciun fericit si sarbatori cu bine!</p>
</div>
