---
outline: false
---

<style>
.pt {
  --deep: #071318;
  --hull: #0e1f26;
  --rail: #16303a;
  --line: #24434f;
  --text: #e6f0f2;
  --mute: #93abb2;
  --crude: #1b1410;
  --flare: #ff7a1a;
  --flare-soft: rgba(255, 122, 26, 0.13);
  --fuel: #3ddc97;
  --fuel-soft: rgba(61, 220, 151, 0.12);
  --sea: #0f3a4a;
  --warn: #ff4d5e;
  --mono: ui-monospace, 'SFMono-Regular', 'Cascadia Mono', Consolas, monospace;
  max-width: 960px;
  margin: 0 auto;
  color: var(--text);
  font-family: system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
}
.pt *, .pt *::before, .pt *::after { box-sizing: border-box; }
.pt p, .pt li { line-height: 1.6; color: var(--text); margin: 0; }
.pt ul, .pt ol { list-style: none; padding: 0; margin: 0; }
.pt h1, .pt h2, .pt h3 { border: 0; padding: 0; }
.pt b { color: #fff; font-weight: 650; }
.pt a { color: #fff; text-decoration: underline; text-decoration-color: var(--flare); text-underline-offset: 3px; }
.pt a:focus-visible { outline: 3px solid var(--flare); outline-offset: 2px; }
.pt code { font-family: var(--mono); }
.pt kbd {
  font-family: var(--mono); font-size: 0.85em; font-weight: 700; color: var(--deep); background: var(--flare);
  border-radius: 5px; padding: 0.05rem 0.45rem; box-shadow: 0 2px 0 #a84c08;
}

/* hero: the whole chain, rig to pump, moving */
.pt-hero {
  position: relative; overflow: hidden;
  background: radial-gradient(120% 90% at 0% 0%, #12323d 0%, var(--deep) 60%);
  border: 1px solid var(--line); border-radius: 18px;
  padding: clamp(1.2rem, 4vw, 2.4rem);
}
.pt-tag {
  display: flex; flex-wrap: wrap; gap: 0.5rem; font-family: var(--mono); font-size: 0.74rem;
  letter-spacing: 0.14em; text-transform: uppercase; color: var(--mute);
}
.pt-tag span { border: 1px solid var(--line); border-radius: 999px; padding: 0.15rem 0.7rem; }
.pt-tag span:first-child { color: var(--flare); border-color: var(--flare); }
.pt-hero h1 {
  margin: 1rem 0 0.6rem; font-size: clamp(2.1rem, 7vw, 3.6rem); line-height: 1.05; font-weight: 850;
  letter-spacing: -0.035em; color: #fff;
}
.pt-hours {
  display: inline-block; font-family: var(--mono); font-size: 0.5em; font-weight: 700; letter-spacing: 0;
  color: var(--deep); background: var(--flare); border-radius: 10px; padding: 0.12em 0.45em; vertical-align: 0.4em;
}
.pt-hero > p { max-width: 60ch; color: var(--mute); font-size: 1.05rem; }
.pt-scene { display: block; width: 100%; height: auto; margin-top: 1.4rem; }
.pt-scene .sea { fill: var(--sea); }
.pt-scene .wave { fill: none; stroke: #2a6c80; stroke-width: 2; stroke-dasharray: 14 10; animation: pt-wave 2.4s linear infinite; }
.pt-scene .land { fill: #13262d; }
.pt-scene .road { stroke: #2f4c57; stroke-width: 10; stroke-linecap: round; }
.pt-scene .lane { stroke: var(--flare); stroke-width: 2; stroke-dasharray: 12 12; animation: pt-wave 1s linear infinite; }
.pt-scene .steel { fill: #2b4652; stroke: #4d6f7c; stroke-width: 1.5; }
.pt-scene .dark { fill: #0b171c; }
.pt-scene .flame { fill: var(--flare); transform-origin: 70px 40px; animation: pt-flicker 0.9s ease-in-out infinite alternate; }
.pt-scene .ship { animation: pt-sail 9s ease-in-out infinite; }
.pt-scene .hullc { fill: #c94a2a; }
.pt-scene .barrel { fill: var(--crude); stroke: var(--flare); stroke-width: 1.2; }
.pt-scene .truck { animation: pt-drive 7s linear infinite; }
.pt-scene .tank { fill: #c9d6da; stroke: #7f9aa3; stroke-width: 1.5; }
.pt-scene .cab { fill: var(--fuel); }
.pt-scene .wheel { fill: var(--deep); stroke: #7f9aa3; stroke-width: 1.5; }
.pt-scene .smoke { fill: #5d7a84; opacity: 0; transform-box: fill-box; transform-origin: center; animation: pt-smoke 3.6s ease-out infinite; }
.pt-scene .smoke.b { animation-delay: 1.2s; }
.pt-scene .smoke.c { animation-delay: 2.4s; }
.pt-scene .pump { fill: var(--fuel); }
.pt-scene .split { stroke: var(--line); stroke-width: 2; stroke-dasharray: 6 6; }
.pt-scene .tagbox rect { stroke-width: 1.5; }
.pt-scene .tagbox text { font: 700 13px var(--mono); letter-spacing: 0.1em; text-anchor: middle; }
.pt-scene .sea-tag rect { fill: var(--flare-soft); stroke: var(--flare); }
.pt-scene .sea-tag text { fill: var(--flare); }
.pt-scene .road-tag rect { fill: var(--fuel-soft); stroke: var(--fuel); }
.pt-scene .road-tag text { fill: var(--fuel); }
.pt-scene text { fill: var(--mute); font: 600 11px var(--mono); letter-spacing: 0.08em; }
@keyframes pt-wave { to { stroke-dashoffset: -48; } }
@keyframes pt-flicker { from { transform: scale(0.85, 0.8); } to { transform: scale(1.1, 1.15); } }
@keyframes pt-sail { 0%, 100% { transform: translateX(0); } 50% { transform: translateX(105px); } }
@keyframes pt-drive { from { transform: translateX(0); } to { transform: translateX(250px); } }
@keyframes pt-smoke { 0% { opacity: 0.7; transform: translateY(0) scale(0.6); } 100% { opacity: 0; transform: translateY(-34px) scale(1.4); } }

.pt-facts {
  display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  border: 1px solid var(--line); border-radius: 12px; margin-top: 1.4rem; overflow: hidden;
}
.pt-facts div { padding: 0.75rem 1rem; border-right: 1px solid var(--line); border-bottom: 1px solid var(--line); margin: 0 -1px -1px 0; }
.pt-facts dt { font-family: var(--mono); font-size: 0.72rem; letter-spacing: 0.12em; text-transform: uppercase; color: var(--flare); }
.pt-facts dd { margin: 0.2rem 0 0; font-size: 0.95rem; line-height: 1.45; }

/* animated section headers: a flow line runs under the title */
.pt h2 {
  position: relative; display: flex; flex-wrap: wrap; align-items: baseline; gap: 0.2rem 0.7rem;
  margin: 3rem 0 1.1rem; padding-bottom: 0.55rem;
  font-size: 1.5rem; font-weight: 780; letter-spacing: -0.015em; color: #fff;
}
.pt h2::after {
  content: ''; position: absolute; left: 0; right: 0; bottom: 0; height: 3px; border-radius: 3px;
  background: repeating-linear-gradient(90deg, var(--flare) 0 18px, transparent 18px 30px);
  background-size: 60px 3px; opacity: 0.75; animation: pt-flow 1.6s linear infinite;
}
.pt h2 span { font-family: var(--mono); font-size: 0.8rem; font-weight: 600; color: var(--flare); letter-spacing: 0.1em; }
@keyframes pt-flow { to { background-position: 60px 0; } }
.pt h3 { margin: 0 0 0.35rem; font-size: 1.1rem; color: #fff; }
.pt .pt-sub { color: var(--mute); margin-bottom: 1rem; max-width: 70ch; }

/* roles */
.pt-roles { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1rem; }
.pt-role { background: var(--hull); border: 1px solid var(--line); border-radius: 16px; padding: 1.1rem 1.2rem 1.2rem; }
.pt-role.sea { border-top: 4px solid var(--flare); }
.pt-role.road { border-top: 4px solid var(--fuel); }
.pt-role .who { display: flex; align-items: center; justify-content: space-between; gap: 0.5rem; margin-bottom: 0.4rem; }
.pt-role .who em {
  font-style: normal; font-family: var(--mono); font-size: 0.8rem; font-weight: 700; border-radius: 8px; padding: 0.1rem 0.5rem;
  color: var(--deep); background: var(--flare);
}
.pt-role.road .who em { background: var(--fuel); }
.pt-role ul { display: grid; gap: 0.35rem; margin-top: 0.6rem; }
.pt-role li { padding-left: 1.1rem; position: relative; color: var(--mute); font-size: 0.95rem; }
.pt-role li::before { content: ''; position: absolute; left: 0; top: 0.62em; width: 6px; height: 6px; border-radius: 50%; background: var(--flare); }
.pt-role.road li::before { background: var(--fuel); }

/* the chain: five stations joined by a moving pipe */
.pt-chain { display: grid; grid-template-columns: repeat(5, minmax(0, 1fr)); gap: 0.7rem; position: relative; }
.pt-chain::before {
  content: ''; position: absolute; left: 6%; right: 6%; top: 34px; height: 6px; border-radius: 6px;
  background: repeating-linear-gradient(90deg, var(--crude) 0 16px, var(--flare) 16px 22px);
  background-size: 44px 6px; animation: pt-flow 1.2s linear infinite; opacity: 0.9;
}
.pt-node { position: relative; text-align: center; }
.pt-node .dot {
  width: 74px; height: 74px; margin: 0 auto 0.6rem; border-radius: 50%; display: grid; place-items: center;
  background: var(--hull); border: 2px solid var(--line); position: relative;
}
.pt-node .dot svg { width: 36px; height: 36px; }
.pt-node .dot svg * { fill: none; stroke: var(--text); stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }
.pt-node.sea .dot { border-color: var(--flare); box-shadow: 0 0 0 6px var(--flare-soft); }
.pt-node.road .dot { border-color: var(--fuel); box-shadow: 0 0 0 6px var(--fuel-soft); }
.pt-node b { display: block; font-size: 1rem; }
.pt-node p { color: var(--mute); font-size: 0.88rem; line-height: 1.45; }
.pt-node .chip {
  display: inline-block; margin-top: 0.45rem; font-family: var(--mono); font-size: 0.7rem; letter-spacing: 0.08em;
  text-transform: uppercase; border-radius: 6px; padding: 0.1rem 0.45rem; border: 1px solid var(--line); color: var(--mute);
}
.pt-node.sea .chip { color: var(--flare); border-color: rgba(255, 122, 26, 0.5); }
.pt-node.road .chip { color: var(--fuel); border-color: rgba(61, 220, 151, 0.5); }
@media (max-width: 760px) {
  .pt-chain { grid-template-columns: minmax(0, 1fr); gap: 0; }
  .pt-chain::before { left: 36px; right: auto; top: 20px; bottom: 20px; width: 6px; height: auto;
    background: repeating-linear-gradient(180deg, var(--crude) 0 16px, var(--flare) 16px 22px); background-size: 6px 44px;
    animation-name: pt-flow-v; }
  .pt-node { display: grid; grid-template-columns: 74px minmax(0, 1fr); gap: 0 1rem; text-align: left; padding: 0.5rem 0; }
  .pt-node .dot { margin: 0; grid-row: span 3; }
}
@keyframes pt-flow-v { to { background-position: 0 44px; } }

/* the price band */
.pt-price { display: grid; grid-template-columns: minmax(0, 1.4fr) minmax(0, 1fr); gap: 1.2rem; align-items: center; }
.pt-chart { background: var(--hull); border: 1px solid var(--line); border-radius: 16px; padding: 0.8rem; }
.pt-chart svg { display: block; width: 100%; height: auto; }
.pt-chart .band { fill: var(--flare-soft); }
.pt-chart .edge { stroke: var(--flare); stroke-width: 1; stroke-dasharray: 4 5; opacity: 0.7; }
.pt-chart .base { stroke: var(--mute); stroke-width: 1; opacity: 0.5; }
.pt-chart .curve { fill: none; stroke: var(--flare); stroke-width: 3; stroke-linejoin: round; stroke-dasharray: 900; stroke-dashoffset: 900; animation: pt-draw 4s ease-out forwards infinite; }
.pt-chart text { fill: var(--mute); font: 600 11px var(--mono); }
@keyframes pt-draw { 70%, 100% { stroke-dashoffset: 0; } }
.pt-rules { display: grid; gap: 0.6rem; }
.pt-rules li { background: var(--hull); border: 1px solid var(--line); border-radius: 12px; padding: 0.7rem 0.9rem; }
.pt-rules li b { display: block; font-family: var(--mono); color: var(--flare); font-size: 1.15rem; }
@media (max-width: 700px) { .pt-price { grid-template-columns: minmax(0, 1fr); } }

/* step logs */
.pt-log { counter-reset: leg; border-top: 1px solid var(--line); }
.pt-log li {
  counter-increment: leg; display: grid; grid-template-columns: 3.2rem 1fr; gap: 1rem;
  padding: 1rem 0; border-bottom: 1px solid var(--line);
}
.pt-log li::before {
  content: counter(leg, decimal-leading-zero); font-family: var(--mono); font-weight: 700; font-size: 1.05rem;
  color: var(--flare); border: 1px solid var(--line); border-radius: 8px; text-align: center; padding: 0.35rem 0; height: fit-content;
}
.pt-log.road li::before { color: var(--fuel); }
.pt-log li > p { padding-top: calc((2.38rem + 2px - 1.6em) / 2); }
.pt .pt-log > li + li { margin-top: 0; }

/* the broker's four moves */
.pt-moves { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 0.8rem; }
.pt-moves li { background: var(--hull); border: 1px solid var(--line); border-radius: 14px; padding: 0.9rem 1rem; }
.pt-moves .arrow { display: flex; align-items: center; gap: 0.45rem; font-family: var(--mono); font-size: 0.75rem; letter-spacing: 0.08em; text-transform: uppercase; color: var(--mute); margin-bottom: 0.4rem; }
.pt-moves .arrow i { flex: 1; height: 2px; background: repeating-linear-gradient(90deg, var(--flare) 0 6px, transparent 6px 10px); background-size: 20px 2px; animation: pt-flow 0.8s linear infinite; }
.pt-moves p { color: var(--mute); font-size: 0.93rem; }

/* tanker gauge */
.pt-gauge { background: var(--hull); border: 1px solid var(--line); border-radius: 16px; padding: 1rem 1.1rem; }
.pt-gauge svg { display: block; width: 100%; height: auto; }
.pt-gauge .shell { fill: #0a1418; stroke: #7f9aa3; stroke-width: 2; }
.pt-gauge .fill { fill: var(--fuel); animation: pt-fill 5s ease-in-out infinite; transform-origin: 30px 0; transform-box: view-box; }
.pt-gauge .over { fill: url(#pt-hatch); }
.pt-gauge .mark { stroke: #fff; stroke-width: 2; stroke-dasharray: 5 4; }
.pt-gauge text { fill: var(--mute); font: 600 12px var(--mono); }
.pt-gauge .hot { fill: var(--warn); }
@keyframes pt-fill { 0% { transform: scaleX(0.05); } 55%, 80% { transform: scaleX(1); } 100% { transform: scaleX(0.05); } }

/* hose */
.pt-hose { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 0.8rem; counter-reset: hose; }
.pt-hose li { counter-increment: hose; background: linear-gradient(160deg, var(--fuel-soft), var(--hull) 60%); border: 1px solid var(--line); border-radius: 14px; padding: 0.9rem 1rem; }
.pt-hose li::before { content: counter(hose); display: inline-grid; place-items: center; width: 1.7rem; height: 1.7rem; border-radius: 50%; background: var(--fuel); color: var(--deep); font: 700 0.9rem var(--mono); margin-bottom: 0.5rem; }
.pt-hose p { color: var(--mute); font-size: 0.93rem; }

/* money map */
.pt-money { display: grid; gap: 0.6rem; }
.pt-money li {
  display: grid; grid-template-columns: minmax(0, 1fr) 2.4rem minmax(0, 1fr); align-items: center; gap: 0.6rem;
  background: var(--hull); border: 1px solid var(--line); border-radius: 12px; padding: 0.7rem 0.9rem;
}
.pt-money .from, .pt-money .to { font-size: 0.95rem; }
.pt-money .to { text-align: right; }
.pt-money .coin { width: 2.4rem; height: 2.4rem; border-radius: 50%; display: grid; place-items: center; background: var(--flare-soft); border: 1px solid var(--flare); color: var(--flare); font: 800 1rem var(--mono); animation: pt-coin 2.4s ease-in-out infinite; }
.pt-money .new .coin { background: var(--fuel-soft); border-color: var(--fuel); color: var(--fuel); }
.pt-money small { display: block; color: var(--mute); font-size: 0.82rem; }
@keyframes pt-coin { 50% { transform: translateX(6px); } }

.pt-tips { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 0.8rem; }
.pt-tips li { background: linear-gradient(160deg, var(--flare-soft), var(--hull) 55%); border: 1px solid var(--line); border-left: 4px solid var(--flare); border-radius: 12px; padding: 0.9rem 1.1rem; }

@media (prefers-reduced-motion: reduce) {
  .pt *, .pt *::before, .pt *::after { animation: none !important; }
  .pt-chart .curve { stroke-dashoffset: 0; }
}
</style>

<div class="pt">

<section class="pt-hero">
<div class="pt-tag"><span>Job legal</span><span>Mare · Port · Rafinarie · Benzinarii</span></div>
<h1>Petrolist</h1>
<p>Titeiul pleaca de pe platforma petroliera din larg, ajunge cu nava in Portul Los Santos, merge cu cisterna la rafinarie iar de acolo benzina ajunge la pompele din oras. Petrolistul aduce titeiul pe mare, soferul de cisterna il duce pe drum. Poti face o singura parte sau tot lantul.</p>
<svg class="pt-scene" viewBox="0 -44 720 254" role="img" aria-label="Doua parti: pe mare petrolistul, cu 600 de ore jucate, aduce titeiul de la platforma la port; pe drum soferul de cisterna, cu 300 de ore jucate, duce marfa de la port la rafinarie si la benzinarii">
<line class="split" x1="330" y1="-40" x2="330" y2="210"/>
<g class="tagbox sea-tag"><rect x="62" y="-38" width="206" height="30" rx="15"/><text x="165" y="-18">PETROLIST · 600H</text></g>
<g class="tagbox road-tag"><rect x="408" y="-38" width="236" height="30" rx="15"/><text x="526" y="-18">SOFER DE CISTERNA · 300H</text></g>
<rect class="sea" x="0" y="140" width="330" height="70"/>
<path class="wave" d="M0 152 H330 M0 172 H330 M0 192 H330"/>
<path class="land" d="M330 140 H720 V210 H330 Z"/>
<line class="road" x1="345" y1="160" x2="705" y2="160"/>
<line class="lane" x1="345" y1="160" x2="705" y2="160"/>
<g>
<rect class="steel" x="30" y="70" width="80" height="16" rx="2"/>
<rect class="steel" x="38" y="86" width="8" height="64"/>
<rect class="steel" x="94" y="86" width="8" height="64"/>
<path class="steel" d="M50 70 L60 30 L70 70 Z"/>
<rect class="dark" x="78" y="54" width="24" height="16"/>
<path class="flame" d="M70 40 c-6 -8 -2 -16 2 -22 c2 8 8 10 6 18 c-1 4 -6 6 -8 4 z"/>
</g>
<g class="ship">
<path class="hullc" d="M120 140 h80 l-10 14 h-62 z"/>
<rect class="steel" x="176" y="124" width="18" height="16" rx="2"/>
<rect class="barrel" x="134" y="128" width="10" height="12" rx="2"/>
<rect class="barrel" x="148" y="128" width="10" height="12" rx="2"/>
<rect class="barrel" x="162" y="128" width="10" height="12" rx="2"/>
</g>
<g>
<rect class="steel" x="342" y="60" width="8" height="80"/>
<rect class="steel" x="280" y="56" width="74" height="8"/>
<line x1="292" y1="64" x2="292" y2="96" stroke="#4d6f7c" stroke-width="2"/>
<rect class="barrel" x="286" y="96" width="12" height="12" rx="2"/>
</g>
<g class="truck">
<rect class="tank" x="380" y="134" width="64" height="20" rx="10"/>
<rect class="cab" x="448" y="132" width="24" height="22" rx="4"/>
<circle class="wheel" cx="392" cy="157" r="5"/>
<circle class="wheel" cx="432" cy="157" r="5"/>
<circle class="wheel" cx="462" cy="157" r="5"/>
</g>
<g>
<rect class="steel" x="560" y="60" width="18" height="80"/>
<rect class="steel" x="584" y="80" width="26" height="60" rx="3"/>
<rect class="steel" x="540" y="96" width="16" height="44"/>
<circle class="smoke" cx="569" cy="54" r="8"/>
<circle class="smoke b" cx="569" cy="54" r="8"/>
<circle class="smoke c" cx="569" cy="54" r="8"/>
</g>
<g>
<rect class="steel" x="660" y="96" width="40" height="6" rx="2"/>
<rect class="pump" x="672" y="104" width="16" height="36" rx="3"/>
<rect class="dark" x="676" y="108" width="8" height="7" rx="1"/>
</g>
<text x="24" y="204">PLATFORMA</text>
<text x="340" y="204">PORT</text>
<text x="528" y="204">RAFINARIE</text>
<text x="640" y="204">BENZINARIE</text>
</svg>
<dl class="pt-facts">
<div><dt>Petrolist</dt><dd>600 de ore jucate, nava proprie (Tug)</dd></div>
<div><dt>Sofer de cisterna</dt><dd>Tirist de grad 3, 300 de ore, camion si cisterna proprii</dd></div>
<div><dt>Plata</dt><dd>In contul bancar, la finalul fiecarui transfer</dd></div>
<div><dt>Pretul</dt><dd>Toate sumele se iau dupa pretul titeiului de la platforma</dd></div>
</dl>
</section>

<h2>Doua meserii, un singur lant <span>/ ROLURI</span></h2>
<div class="pt-roles">
<div class="pt-role sea">
<div class="who"><h3>Petrolist</h3><em>600h</em></div>
<p>Lucreaza pe mare. Cumpara titei, il incarca in nava la platforma si il aduce in port.</p>
<ul>
<li>Te angajezi la seful petrolistilor din port (il vezi pe harta) sau de pe platforma.</li>
<li>Ai nevoie de nava ta: <b>Tug</b>.</li>
<li>In port vinzi titeiul unui sofer de cisterna sau statului.</li>
</ul>
</div>
<div class="pt-role road">
<div class="who"><h3>Sofer de cisterna</h3><em>Tirist grad 3</em></div>
<p>Lucreaza pe drum. Ia titeiul din port, il duce la rafinarie si livreaza benzina la benzinarii.</p>
<ul>
<li>Esti <a href="/joburi/tirist">tirist</a> de grad 3: la 300 de ore jucate urci in grad de la seful tiristilor.</li>
<li>Ai nevoie de camionul tau si de o cisterna cuplata la el.</li>
<li>Esti platit abia la benzinarie, pentru benzina descarcata.</li>
</ul>
</div>
</div>

<h2>Drumul titeiului <span>/ LANTUL</span></h2>
<p class="pt-sub">Cinci opriri, de la telefon pana la pompa. Portocaliu e partea petrolistului, verde e partea soferului de cisterna.</p>
<ol class="pt-chain">
<li class="pt-node sea"><div class="dot"><svg viewBox="0 0 24 24" aria-hidden="true"><rect x="6" y="2" width="12" height="20" rx="2"/><path d="M9 14l2-3 2 2 2-4"/></svg></div><b>Bursa Petrol</b><p>Cumperi titei din aplicatia de telefon.</p><span class="chip">Platesti</span></li>
<li class="pt-node sea"><div class="dot"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 21V9h16v12M8 9l4-6 4 6M7 21v-6M17 21v-6"/></svg></div><b>Platforma</b><p>Macaraua incarca titeiul in nava ta.</p><span class="chip">Incarci</span></li>
<li class="pt-node sea"><div class="dot"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 17h18l-3 4H6zM6 17V9h4v8M14 17V5h4v12"/></svg></div><b>Port</b><p>Vinzi titeiul la bursa sau il torni in cisterna.</p><span class="chip">Incasezi</span></li>
<li class="pt-node road"><div class="dot"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 21V8l5 3V8l5 3V4h6v17zM8 17h2M14 17h2"/></svg></div><b>Rafinarie</b><p>Titeiul devine benzina, pe numele tau.</p><span class="chip">Rafinezi</span></li>
<li class="pt-node road"><div class="dot"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5 21V4h9v17M3 21h13M14 9h3l2 2v6a1.5 1.5 0 0 0 3 0V8l-3-3M8 8h3"/></svg></div><b>Benzinarie</b><p>Descarci benzina la pompa si esti platit.</p><span class="chip">Incasezi</span></li>
</ol>

<h2>Pretul titeiului <span>/ BURSA PETROL</span></h2>
<div class="pt-price">
<div class="pt-chart">
<svg viewBox="0 0 420 200" role="img" aria-label="Graficul pretului titeiului: urca si coboara in fiecare ora, dar ramane in banda de plus minus 10 la suta">
<rect class="band" x="30" y="40" width="380" height="120"/>
<line class="edge" x1="30" y1="40" x2="410" y2="40"/>
<line class="edge" x1="30" y1="160" x2="410" y2="160"/>
<line class="base" x1="30" y1="100" x2="410" y2="100"/>
<path class="curve" d="M30 100 L55 92 L80 98 L105 84 L130 76 L155 82 L180 66 L205 58 L230 64 L255 80 L280 96 L305 112 L330 104 L355 124 L380 132 L410 118"/>
<text x="0" y="44">+10%</text>
<text x="4" y="104">baza</text>
<text x="0" y="164">-10%</text>
<text x="30" y="190">48 de ore in aplicatie</text>
</svg>
</div>
<ul class="pt-rules">
<li><b>o data pe ora</b>Pretul se schimba la fiecare ora fixa, cu cel mult 3% din pretul de baza.</li>
<li><b>±10%</b>Nu iese niciodata din banda de 10% in jurul pretului de baza.</li>
<li><b>tot lantul</b>Ce plateste statul, ce primesti la benzinarie si pretul de la pompa urca si coboara odata cu titeiul.</li>
</ul>
</div>
<p class="pt-note pt-sub" style="margin-top:1rem">Aplicatia <b>Bursa Petrol</b> o instalezi din App Store. Iti arata pretul de acum si istoricul pe ultimele 48 de ore. Statul te plateste la pretul din ora in care se termina transferul, nu la cel din momentul in care ai cumparat.</p>

<h2>Pe mare, pas cu pas <span>/ PETROLIST</span></h2>
<ol class="pt-log">
<li><p><b>Cumpara titei</b> din aplicatia <b>Bursa Petrol</b>. Toti petrolistii cumpara din acelasi stoc al platformei. Cand stocul se termina, astepti ora urmatoare, cand platforma produce din nou.</p></li>
<li><p><b>Du nava la platforma</b> si opreste-o in zona de incarcare, sub platforma.</p></li>
<li><p><b>Urca pe platforma</b> si vorbeste cu operatorul macaralei. Alegi nava din lista: ale tale apar primele, dar poti incarca si nava altui jucator.</p></li>
<li><p><b>Macaraua incarca butoaiele.</b> Cat incarca, te poti misca pe platforma, dar nu poti conduce, iar nava nu porneste. Daca te departezi prea mult sau nava iese din zona, incarcarea se opreste.</p></li>
<li><p><b>Du nava in port</b>, in zona de acostare, si ancoreaza-o. Dupa incarcare, GPS-ul iti arata drumul spre port.</p></li>
<li><p><b>Vorbeste cu brokerul</b> si alege ce faci cu titeiul (mai jos).</p></li>
</ol>
<p class="pt-sub" style="margin-top:0.9rem">Ce n-ai apucat sa incarci ramane al tau, chiar daca iti cade jocul sau serverul reporneste. Vorbesti din nou cu operatorul, alegi nava si incarcarea continua.</p>

<h2>La bursa din port <span>/ BROKER</span></h2>
<p class="pt-sub">Brokerul din Portul Los Santos muta titeiul intre nava ta, cisterna ta si oferta ta. Statul e mereu la bursa: cumpara de la oricine si vinde oricui, chiar si cand nu e nimeni online.</p>
<ul class="pt-moves">
<li><div class="arrow">Nava <i></i> Oferta</div><b>Pune la vanzare</b><p>Titeiul intra in oferta ta, la pretul tau pe litru. Ai o singura oferta: daca schimbi pretul, se schimba pentru tot titeiul pus la vanzare.</p></li>
<li><div class="arrow">Nava <i></i> Stat</div><b>Vinde statului</b><p>Statul ia titeiul pe loc. Plateste mai putin decat ar plati un sofer de cisterna, dar oricand si oricat.</p></li>
<li><div class="arrow">Nava <i></i> Cisterna</div><b>Toarna in cisterna</b><p>Direct in orice cisterna cuplata la camion din zona de incarcare, gratis. Asa faci tot lantul singur.</p></li>
<li><div class="arrow">Cisterna <i></i> Nava</div><b>Toarna in nava</b><p>Din cisterna ta, inapoi in nava ta.</p></li>
</ul>
<p class="pt-sub" style="margin-top:0.9rem">O oferta poate costa cel mult cat cere statul pe titeiul lui. Daca o pui sub pretul cu care cumpara statul, castigi mai putin decat daca i-ai vinde lui. Banii iti intra in banca pentru titeiul livrat, chiar daca esti offline.</p>

<h2>Pe drum, pas cu pas <span>/ SOFER DE CISTERNA</span></h2>
<ol class="pt-log road">
<li><p><b>Parcheaza camionul</b> cu cisterna cuplata in zona de incarcare din port.</p></li>
<li><p><b>Cumpara titei de la broker.</b> Ofertele cele mai ieftine sunt sus, iar <b>Statul</b> are mereu titei de vanzare. Alegi oferta si cantitatea.</p></li>
<li><p><b>Ia furtunul</b> de la una dintre cele trei pompe din port si cupleaza-l la cisterna. Abia acum platesti si curge titeiul. Daca nu se incarca tot, primesti inapoi banii pe ce n-a intrat.</p></li>
<li><p><b>Du titeiul la rafinarie</b> (dupa ce incarci, GPS-ul te trimite acolo), parcheaza langa ea si descarca-l cu furtunul, de la una dintre pompe. Rafinaria nu iti plateste nimic: banii vin la benzinarie.</p></li>
<li><p><b>Asteapta rafinarea.</b> Titeiul se transforma singur in benzina, pe numele tau. Din titei iese <b>90%</b> benzina.</p></li>
<li><p><b>Incarca benzina</b> cu furtunul intr-o cisterna goala sau care are deja benzina.</p></li>
<li><p><b>Livreaza la o benzinarie</b>: o comanda luata de la operatorul rafinariei, sau benzinaria pe care ti-o da statul (mai jos).</p></li>
</ol>

<h2>Cat torni in cisterna <span>/ 80%</span></h2>
<div class="pt-gauge">
<svg viewBox="0 0 620 120" role="img" aria-label="Cisterna se umple legal pana la 80 la suta; peste 80 la suta e ilegal">
<defs><pattern id="pt-hatch" width="10" height="10" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><rect width="10" height="10" fill="#3a1418"/><rect width="4" height="10" fill="#ff4d5e"/></pattern></defs>
<rect class="shell" x="30" y="20" width="560" height="56" rx="28"/>
<rect class="fill" x="30" y="22" width="448" height="52" rx="26"/>
<rect class="over" x="478" y="22" width="110" height="52" rx="0" opacity="0.55"/>
<line class="mark" x1="478" y1="10" x2="478" y2="88"/>
<text x="30" y="108">0%</text>
<text x="460" y="108">80%</text>
<text class="hot" x="512" y="108">ILEGAL</text>
<text x="560" y="108">100%</text>
</svg>
</div>
<p class="pt-sub" style="margin-top:0.9rem">Legal umpli cisterna doar pana la <b>80%</b>. Peste, poti umple doar daca bifezi optiunea din meniul brokerului sau al rafinariei, pe riscul tau: politistii de serviciu verifica cat de plina e cisterna si te pot amenda.</p>

<h2>Furtunul <span>/ TRANSFER</span></h2>
<ol class="pt-hose">
<li><p><b>Ia furtunul</b> de la pompa din port sau de la rafinarie. La benzinarie il iei de pe cisterna.</p></li>
<li><p><b>Cupleaza-l</b> la cisterna (sau, la benzinarie, la oricare pompa). Cisterna are trei locuri pentru furtun: in spate si pe fiecare parte. Il cuplezi la cel mai apropiat de tine. Abia acum incepe transferul.</p></li>
<li><p><b>Stai aproape.</b> Cat curge, vehiculele nu pornesc. Daca te departezi prea mult sau un vehicul iese din zona, transferul se opreste, iar ce n-a curs ramane unde era.</p></li>
<li><p><b>Decupleaza si pune-l la loc</b>, pe pompa sau pe cisterna.</p></li>
</ol>

<h2>Livrarea la benzinarie <span>/ COMENZI</span></h2>
<div class="pt-roles">
<div class="pt-role road">
<div class="who"><h3>Benzinarie cu patron</h3><em>Comanda</em></div>
<p>Seful benzinariei face o comanda din tableta firmei: cati litri vrea si cu cat plateste litrul. Firma plateste toata comanda de la inceput.</p>
<ul>
<li>Iei comanda de la operatorul rafinariei. Poti avea o singura comanda deodata.</li>
<li>Ai <b>60 de minute</b> sa o livrezi, altfel se intoarce in lista.</li>
<li>Primesti banii in banca pentru fiecare litru descarcat.</li>
<li>Cand rezervorul e plin, comanda asteapta sa se faca loc.</li>
</ul>
</div>
<div class="pt-role road">
<div class="who"><h3>Fara comanda</h3><em>Plateste statul</em></div>
<p>Cand incarci benzina fara comanda, statul alege la intamplare o benzinarie si ti-o pune pe GPS. Acolo descarci chiar daca rezervorul e plin. Statul iti plateste benzina si o ia el: nu intra in rezervorul benzinariei.</p>
<ul>
<li>Benzinaria poate fi oricare din oras, si una unde jucatorii nu pot alimenta.</li>
<li>Ramane aceeasi pana golesti cisterna. La alta benzinarie nu poti descarca fara comanda.</li>
<li>Nu ramai niciodata fara unde sa descarci.</li>
</ul>
</div>
</div>
<p class="pt-sub" style="margin-top:0.9rem">La benzinarie parchezi cisterna drept pe locul marcat cu verde, ca la <a href="/joburi/tirist">tirist</a>. Doar asa poti descarca. Despre benzinarii ca afacere afli pe pagina <a href="/afaceri/benzinarie">Benzinarie</a>.</p>

<h2>Cine plateste pe cine <span>/ BANI</span></h2>
<ul class="pt-money">
<li><span class="from"><b>Petrolistul</b><small>cumpara titei din Bursa Petrol</small></span><span class="coin">€</span><span class="to"><b>Platforma</b><small>banii ies din joc</small></span></li>
<li><span class="from"><b>Soferul de cisterna</b><small>cumpara oferta unui petrolist</small></span><span class="coin">€</span><span class="to"><b>Petrolistul</b><small>direct in banca</small></span></li>
<li class="new"><span class="from"><b>Statul</b><small>cumpara titeiul vandut lui</small></span><span class="coin">€</span><span class="to"><b>Petrolistul</b><small>bani noi in joc</small></span></li>
<li class="new"><span class="from"><b>Statul</b><small>plateste benzina livrata fara comanda</small></span><span class="coin">€</span><span class="to"><b>Soferul de cisterna</b><small>bani noi in joc</small></span></li>
<li><span class="from"><b>Firma benzinariei</b><small>plateste comanda</small></span><span class="coin">€</span><span class="to"><b>Soferul de cisterna</b><small>pe fiecare litru descarcat</small></span></li>
</ul>

<h2>Singur, tot lantul <span>/ SOLO</span></h2>
<p class="pt-sub">Daca esti si petrolist, si tirist de grad 3, poti face totul singur. In port torni titeiul din nava direct in cisterna ta, gratis, iar toti banii ii primesti la benzinarie. Castigi pe litru cat doi jucatori la un loc, dar te misti mai incet: o nava plina umple cam o cisterna si jumatate, asa ca faci doua drumuri cu camionul pentru fiecare drum cu nava.</p>

<h2>Sfaturi <span>/ DE RETINUT</span></h2>
<ul class="pt-tips">
<li><b>Nava duce ori titei, ori alta marfa.</b> Nu poti incarca titei peste alta marfa si nici altceva peste titei.</li>
<li><b>Titeiul nu se muta cu mana.</b> Intra in nava doar cu macaraua si iese doar prin broker.</li>
<li><b>Poti varsa titeiul in mare</b> din meniul vehiculului, cand esti la carma. Ce ai varsat e pierdut.</li>
<li><b>Vinde soferilor, nu statului.</b> Un pret intre cel al statului si cel cu care vinde statul e mai bun pentru amandoi.</li>
<li><b>Fii atent la ora.</b> Pretul titeiului se schimba la ora fixa. Statul te plateste la pretul din ora in care se termina transferul.</li>
<li><b>Plata de la stat variaza putin.</b> La fiecare plata, statul iti da pana la 2% mai mult sau mai putin.</li>
<li><b>Nu umple peste 80%</b> daca nu vrei amenda. Politistii iti pot verifica cisterna.</li>
</ul>

</div>
