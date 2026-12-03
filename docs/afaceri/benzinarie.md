---
outline: false
---

<style>
.bz {
  --night: #08090c;
  --asphalt: #121419;
  --slab: #1a1d24;
  --line: #2c313b;
  --text: #eef0f4;
  --mute: #9ca3af;
  --neon: #39ff9c;
  --neon-soft: rgba(57, 255, 156, 0.12);
  --canopy: #e11d2e;
  --amber: #ffb020;
  --mono: ui-monospace, 'SFMono-Regular', 'Cascadia Mono', Consolas, monospace;
  max-width: 960px;
  margin: 0 auto;
  color: var(--text);
  font-family: system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
}
.bz *, .bz *::before, .bz *::after { box-sizing: border-box; }
.bz p, .bz li { line-height: 1.6; color: var(--text); margin: 0; }
.bz ul, .bz ol { list-style: none; padding: 0; margin: 0; }
.bz h1, .bz h2, .bz h3 { border: 0; padding: 0; }
.bz b { color: #fff; font-weight: 650; }
.bz a { color: #fff; text-decoration: underline; text-decoration-color: var(--neon); text-underline-offset: 3px; }
.bz a:focus-visible { outline: 3px solid var(--neon); outline-offset: 2px; }
.bz code { font-family: var(--mono); }

/* hero: a forecourt at night under the canopy */
.bz-hero {
  position: relative; overflow: hidden; display: grid; grid-template-columns: minmax(0, 1.1fr) minmax(0, 1fr);
  gap: 1.5rem; align-items: center;
  background: linear-gradient(180deg, #0d0f14 0%, var(--night) 100%);
  border: 1px solid var(--line); border-radius: 18px; padding: clamp(1.2rem, 4vw, 2.4rem);
}
.bz-hero::before {
  content: ''; position: absolute; inset: 0 0 auto 0; height: 8px;
  background: repeating-linear-gradient(90deg, var(--canopy) 0 40px, #fff 40px 52px);
}
.bz-kicker { font-family: var(--mono); font-size: 0.75rem; letter-spacing: 0.14em; text-transform: uppercase; color: var(--neon); }
.bz-hero h1 { margin: 0.8rem 0 0.6rem; font-size: clamp(2.1rem, 7vw, 3.6rem); line-height: 1.05; font-weight: 850; letter-spacing: -0.035em; color: #fff; }
.bz-hero p { color: var(--mute); font-size: 1.05rem; max-width: 52ch; }
.bz-cta { display: flex; flex-wrap: wrap; gap: 0.6rem; margin-top: 1.1rem; }
.bz-cta a {
  text-decoration: none; font-weight: 650; border: 1px solid var(--neon); color: var(--neon); border-radius: 10px;
  padding: 0.5rem 0.9rem; min-height: 44px; display: inline-flex; align-items: center;
}
.bz-cta a:hover { background: var(--neon-soft); }
.bz-art { display: block; width: 100%; height: auto; }
.bz-art .canopy { fill: var(--canopy); }
.bz-art .stripe { fill: #fff; }
.bz-art .lamp { fill: #fffbe6; animation: bz-hum 3.2s ease-in-out infinite; }
.bz-art .lamp.b { animation-delay: 0.8s; }
.bz-art .glow { fill: url(#bz-glow); animation: bz-hum 3.2s ease-in-out infinite; }
.bz-art .pole { fill: #2a2f38; }
.bz-art .pump { fill: #20242c; stroke: #3b424e; stroke-width: 2; }
.bz-art .screen { fill: #04140c; stroke: var(--neon); stroke-width: 1.5; }
.bz-art .led { fill: var(--neon); font: 700 13px var(--mono); letter-spacing: 0.12em; }
.bz-art .ticker { animation: bz-ticker 6s linear infinite; }
.bz-art .hose { fill: none; stroke: #111; stroke-width: 5; stroke-linecap: round; }
.bz-art .drop { fill: var(--amber); animation: bz-drop 1.4s ease-in infinite; }
.bz-art .drop.b { animation-delay: 0.7s; }
.bz-art .ground { fill: var(--asphalt); }
.bz-art .bay { stroke: var(--neon); stroke-width: 2; stroke-dasharray: 10 8; fill: none; opacity: 0.6; }
@keyframes bz-hum { 0%, 100% { opacity: 1; } 47% { opacity: 1; } 50% { opacity: 0.55; } 53% { opacity: 1; } }
@keyframes bz-ticker { from { transform: translateX(30px); } to { transform: translateX(-200px); } }
@keyframes bz-drop { 0% { transform: translateY(0); opacity: 1; } 100% { transform: translateY(26px); opacity: 0; } }
@media (max-width: 720px) { .bz-hero { grid-template-columns: minmax(0, 1fr); } }

.bz .bz-facts { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 0.8rem; margin-top: 1.2rem; }
.bz-facts li { background: var(--slab); border: 1px solid var(--line); border-radius: 14px; padding: 0.9rem 1rem; }
.bz-facts b { display: block; font-family: var(--mono); font-size: 1.6rem; color: var(--neon); line-height: 1.1; }
.bz-facts span { color: var(--mute); font-size: 0.92rem; }

/* animated section headers: a neon tube that lights up from left to right */
.bz h2 {
  position: relative; margin: 3rem 0 1.1rem; padding-bottom: 0.55rem;
  font-size: 1.5rem; font-weight: 780; letter-spacing: -0.015em; color: #fff;
}
.bz h2::after {
  content: ''; position: absolute; left: 0; bottom: 0; height: 3px; width: 100%; border-radius: 3px;
  background: linear-gradient(90deg, var(--neon), var(--neon) 40%, transparent 40%);
  background-size: 250% 3px; box-shadow: 0 0 12px var(--neon-soft);
  animation: bz-tube 3.5s ease-in-out infinite;
}
@keyframes bz-tube { 0% { background-position: 100% 0; } 60%, 100% { background-position: 0 0; } }
.bz h3 { margin: 0 0 0.35rem; font-size: 1.05rem; color: #fff; }
.bz .bz-sub { color: var(--mute); margin-bottom: 1rem; max-width: 70ch; }

/* money flow diagram */
.bz-flow { background: var(--slab); border: 1px solid var(--line); border-radius: 16px; padding: 1rem; }
.bz-flow svg { display: block; width: 100%; height: auto; }
.bz-flow .box { fill: #0f1116; stroke: var(--line); stroke-width: 2; }
.bz-flow .box.me { stroke: var(--neon); }
.bz-flow .t { fill: #fff; font: 700 15px system-ui, sans-serif; }
.bz-flow .s { fill: var(--mute); font: 500 12px system-ui, sans-serif; }
.bz-flow .fuel { fill: none; stroke-linecap: round; stroke: var(--amber); stroke-width: 3; stroke-dasharray: 10 8; animation: bz-run 1s linear infinite; }
.bz-flow .cash { fill: none; stroke-linecap: round; stroke: var(--neon); stroke-width: 3; stroke-dasharray: 10 8; animation: bz-run 1s linear infinite; }
.bz-flow .k { font: 700 11px var(--mono); letter-spacing: 0.08em; }
.bz-flow .k.f { fill: var(--amber); }
.bz-flow .k.c { fill: var(--neon); }
@keyframes bz-run { to { stroke-dashoffset: -36; } }
.bz-legend { display: flex; flex-wrap: wrap; gap: 1rem; margin-top: 0.6rem; font-size: 0.9rem; color: var(--mute); }
.bz-legend i { display: inline-block; width: 26px; height: 0; border-top: 3px dashed; vertical-align: middle; margin-right: 0.4rem; }
.bz-legend .f i { border-color: var(--amber); }
.bz-legend .c i { border-color: var(--neon); }

/* income and costs */
.bz-split { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1rem; }
.bz-col { background: var(--slab); border: 1px solid var(--line); border-radius: 16px; padding: 1.1rem 1.2rem; }
.bz-col.in { border-top: 4px solid var(--neon); }
.bz-col.out { border-top: 4px solid var(--amber); }
.bz-col ul { display: grid; gap: 0.75rem; margin-top: 0.4rem; }
.bz-col li b { display: block; }
.bz-col li { color: var(--mute); font-size: 0.95rem; }

/* price rail */
.bz-rail { background: var(--slab); border: 1px solid var(--line); border-radius: 16px; padding: 1.1rem 1.2rem 1.3rem; }
.bz-rail .track { position: relative; height: 14px; border-radius: 14px; background: linear-gradient(90deg, #1f2937, var(--neon) 70%, var(--canopy) 70%); margin: 2.2rem 0 1.8rem; }
.bz-rail .pin { position: absolute; top: -30px; transform: translateX(-50%); font: 700 0.75rem var(--mono); color: var(--mute); text-transform: uppercase; white-space: nowrap; }
.bz-rail .pin::after { content: ''; position: absolute; left: 50%; top: 22px; width: 2px; height: 22px; background: #fff; }
.bz-rail .you { position: absolute; top: -4px; width: 22px; height: 22px; border-radius: 50%; background: #fff; border: 4px solid var(--neon); transform: translateX(-50%); animation: bz-slide 6s ease-in-out infinite; }
@keyframes bz-slide { 0%, 100% { left: 25%; } 50% { left: 62%; } }
.bz-rail ul { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 0.8rem; }
.bz-rail li { color: var(--mute); font-size: 0.95rem; }

/* order steps */
.bz-steps { counter-reset: st; display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 0.8rem; }
.bz-steps li { counter-increment: st; background: linear-gradient(160deg, var(--neon-soft), var(--slab) 60%); border: 1px solid var(--line); border-radius: 14px; padding: 0.9rem 1rem; color: var(--mute); font-size: 0.95rem; }
.bz-steps li::before { content: counter(st); display: inline-grid; place-items: center; width: 1.7rem; height: 1.7rem; border-radius: 50%; background: var(--neon); color: var(--night); font: 700 0.9rem var(--mono); margin-bottom: 0.5rem; }
.bz-steps b { display: block; }

.bz-owner { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1rem; }
.bz-card { background: var(--slab); border: 1px solid var(--line); border-radius: 16px; padding: 1.1rem 1.2rem; }
.bz-card p { color: var(--mute); font-size: 0.95rem; }

.bz-locs { display: grid; grid-template-columns: repeat(auto-fit, minmax(170px, 1fr)); gap: 0.8rem; }
.bz-loc { background: var(--slab); border: 1px solid var(--line); border-radius: 14px; padding: 0.9rem 1rem; position: relative; overflow: hidden; }
.bz-loc::before { content: ''; position: absolute; inset: 0 0 auto 0; height: 4px; background: repeating-linear-gradient(90deg, var(--canopy) 0 16px, #fff 16px 22px); }
.bz-loc b { display: block; margin-top: 0.2rem; }
.bz-loc span { color: var(--mute); font-size: 0.9rem; }
.bz-foot { margin-top: 1rem; color: var(--mute); }

@media (prefers-reduced-motion: reduce) {
  .bz *, .bz *::before, .bz *::after { animation: none !important; }
  .bz-rail .you { left: 40%; }
}
</style>

<div class="bz">

<section class="bz-hero">
<div>
<p class="bz-kicker">Afaceri · Locatii</p>
<h1>Benzinarie</h1>
<p>O benzinarie e o firma cu un rezervor de benzina. Vinde benzina jucatorilor la pompa, iar rezervorul il umplu soferii de cisterna, prin comenzile tale.</p>
<div class="bz-cta"><a href="/joburi/petrolist">De unde vine benzina</a><a href="/afaceri/elite-business-center">Cum cumperi o firma</a></div>
</div>
<svg class="bz-art" viewBox="0 0 300 230" role="img" aria-label="Benzinarie noaptea: copertina cu lumini, o pompa cu ecran si benzina care curge">
<defs><radialGradient id="bz-glow" cx="50%" cy="0%" r="80%"><stop offset="0%" stop-color="#fffbe6" stop-opacity="0.35"/><stop offset="100%" stop-color="#fffbe6" stop-opacity="0"/></radialGradient></defs>
<rect class="ground" x="0" y="196" width="300" height="34"/>
<rect class="bay" x="150" y="200" width="120" height="24" rx="3"/>
<rect class="glow" x="10" y="40" width="280" height="160"/>
<rect class="canopy" x="10" y="20" width="280" height="22" rx="3"/>
<rect class="stripe" x="10" y="30" width="280" height="4"/>
<rect class="lamp" x="60" y="42" width="40" height="4" rx="2"/>
<rect class="lamp b" x="200" y="42" width="40" height="4" rx="2"/>
<rect class="pole" x="28" y="42" width="10" height="154"/>
<rect class="pole" x="262" y="42" width="10" height="154"/>
<rect class="pump" x="100" y="96" width="60" height="100" rx="6"/>
<rect class="screen" x="108" y="106" width="44" height="26" rx="3"/>
<clipPath id="bz-clip"><rect x="110" y="108" width="40" height="22"/></clipPath>
<g clip-path="url(#bz-clip)"><text class="led ticker" x="110" y="124">BENZINA · PLIN · BENZINA</text></g>
<path class="hose" d="M160 140 C185 140 190 170 200 168"/>
<circle class="drop" cx="203" cy="176" r="3"/>
<circle class="drop b" cx="203" cy="176" r="3"/>
</svg>
</section>
<ul class="bz-facts">
<li><b>5</b><span>benzinarii unde jucatorii alimenteaza</span></li>
<li><b>21</b><span>benzinarii doar pentru livrari, fara pompe pentru jucatori</span></li>
<li><b>1</b><span>rezervor de benzina la fiecare benzinarie</span></li>
<li><b>±10%</b><span>cat urca si coboara pretul titeiului fata de pretul lui de baza</span></li>
</ul>

<h2>Cum circula benzina si banii</h2>
<div class="bz-flow">
<svg viewBox="0 0 840 215" role="img" aria-label="Benzina ajunge de la rafinarie la soferul de cisterna, apoi in rezervorul benzinariei si la jucatori; jucatorii platesc firmei la pompa, iar firma plateste soferului comanda">
<rect class="box" x="5" y="40" width="170" height="80" rx="12"/>
<text class="t" x="90" y="74" text-anchor="middle">Rafinarie</text><text class="s" x="90" y="96" text-anchor="middle">titeiul devine benzina</text>
<rect class="box" x="225" y="40" width="170" height="80" rx="12"/>
<text class="t" x="310" y="74" text-anchor="middle">Sofer de cisterna</text><text class="s" x="310" y="96" text-anchor="middle">aduce comanda ta</text>
<rect class="box me" x="445" y="40" width="170" height="80" rx="12"/>
<text class="t" x="530" y="74" text-anchor="middle">Benzinaria ta</text><text class="s" x="530" y="96" text-anchor="middle">rezervor + contul firmei</text>
<rect class="box" x="665" y="40" width="170" height="80" rx="12"/>
<text class="t" x="750" y="74" text-anchor="middle">Jucatori</text><text class="s" x="750" y="96" text-anchor="middle">alimenteaza la pompa</text>
<path class="fuel" d="M177 80 H223"/>
<path class="fuel" d="M397 80 H443"/>
<path class="fuel" d="M617 80 H663"/>
<path class="cash" d="M730 122 C730 182 550 182 550 122"/>
<path class="cash" d="M510 122 C510 182 330 182 330 122"/>
<text class="k f" x="420" y="26" text-anchor="middle">BENZINA</text>
<text class="k c" x="640" y="204" text-anchor="middle">PLATA LA POMPA</text>
<text class="k c" x="420" y="204" text-anchor="middle">PLATA COMENZII</text>
</svg>
<div class="bz-legend"><span class="f"><i></i>benzina</span><span class="c"><i></i>bani</span></div>
</div>

<h2>Din ce castiga firma</h2>
<div class="bz-split">
<div class="bz-col in">
<h3>Intra in contul firmei</h3>
<ul>
<li><b>Benzina vanduta la pompa</b>Cand un jucator alimenteaza, plateste pretul tau pe litru, iar banii intra integral in contul firmei.</li>
<li><b>Canistre</b>Canistrele cumparate sau umplute la benzinaria ta scot benzina tot din rezervorul tau, iar banii merg la firma.</li>
</ul>
</div>
<div class="bz-col out">
<h3>Iese din contul firmei</h3>
<ul>
<li><b>Comenzile de benzina</b>Platesti toata comanda cand o faci. Soferul primeste banii pe masura ce descarca.</li>
<li><b>Salariile</b>Angajatii pontati primesc salariul din contul firmei, la fiecare payday.</li>
</ul>
</div>
</div>
<p class="bz-sub" style="margin-top:0.9rem"><b>Rezervorul gol nu vinde.</b> Fara benzina, pompele nu merg. Jucatorii vad: <em>Benzinaria nu mai are combustibil. Asteapta o livrare.</em></p>

<h2>Pretul la pompa</h2>
<div class="bz-rail">
<p class="bz-sub">Pretul pe litru il alegi tu, din tableta firmei. Are un minim fix si un maxim care se schimba odata cu pretul titeiului.</p>
<div class="track" aria-hidden="true">
<span class="pin" style="left:2%">minim</span>
<span class="pin" style="left:70%">maxim</span>
<span class="you"></span>
</div>
<ul>
<li><b>Maximul se misca.</b> Cand titeiul se scumpeste, maximul urca; cand se ieftineste, coboara. Daca pretul tau ramane peste maxim, pompa vinde la maxim pana il schimbi.</li>
<li><b>Benzinariile statului</b> vand la un pret legat tot de titei. Daca ceri mult peste ele, jucatorii merg acolo.</li>
<li><b>Castigul tau e diferenta.</b> O comanda te costa cel putin cat plateste statul soferilor. Castigi diferenta pana la pretul tau de la pompa.</li>
</ul>
</div>

<h2>Comenzile de benzina</h2>
<p class="bz-sub">Rezervorul nu se umple singur. Seful firmei comanda benzina din tableta, iar soferii de cisterna o aduc de la rafinarie.</p>
<ol class="bz-steps">
<li><b>Faci comanda</b>Alegi cati litri vrei si cat platesti pe litru. Ai o singura comanda activa.</li>
<li><b>Firma plateste</b>Toata suma iese din contul firmei cand trimiti comanda.</li>
<li><b>Un sofer o ia</b>Soferul ia comanda la rafinarie si are 60 de minute sa o aduca. Altfel, comanda revine in lista.</li>
<li><b>Benzina intra in rezervor</b>Soferul cupleaza furtunul la pompa ta si e platit pe fiecare litru descarcat.</li>
</ol>
<ul class="bz-owner" style="margin-top:1rem">
<li class="bz-card"><h3>Anulezi comanda</h3><p>Firma primeste inapoi banii pe litrii care nu au fost livrati.</p></li>
<li class="bz-card"><h3>Pretul conteaza</h3><p>Fara comanda, statul plateste soferul la benzinaria aleasa de el. O comanda platita mai prost decat plateste statul ramane neluata.</p></li>
</ul>

<h2>Benzinariile statului</h2>
<div class="bz-owner">
<div class="bz-card"><h3>Fara patron</h3><p>O benzinarie fara patron e a statului. Jucatorii alimenteaza acolo la pretul statului, iar pompele nu raman niciodata fara benzina. Banii de la pompa intra tot in contul firmei.</p></div>
<div class="bz-card"><h3>Livrari fara comanda</h3><p>Fara comanda, soferii de cisterna descarca la benzinaria aleasa de stat, chiar daca rezervorul e plin. Statul le plateste benzina si o ia el, asa ca rezervorul ramane cum era.</p></div>
</div>

<h2>Tableta firmei</h2>
<p class="bz-sub">Tabul <b>Benzinarie</b> il vad doar sefii firmei. Acolo gasesti:</p>
<ol class="bz-steps">
<li><b>Rezervorul</b>Cata benzina ai si cat de plin e.</li>
<li><b>Pretul la pompa</b>Pretul tau de acum, pretul statului, minimul si maximul.</li>
<li><b>Comenzile</b>Comanda activa, cat s-a livrat din ea si butonul de anulare.</li>
</ol>

<h2>Locatii</h2>
<p class="bz-sub">Jucatorii alimenteaza doar aici. Scrie in chat <code>/cod</code> si numarul de mai jos, ca sa pui punct pe harta.</p>
<ul class="bz-locs">
<li class="bz-loc"><b>Strawberry</b><span>Cod postal <code>834</code></span></li>
<li class="bz-loc"><b>Vinewood</b><span>Cod postal <code>592</code></span></li>
<li class="bz-loc"><b>Morningwood</b><span>Cod postal <code>667</code></span></li>
<li class="bz-loc"><b>Senora Nord</b><span>Cod postal <code>308</code></span></li>
<li class="bz-loc"><b>Paleto Bay</b><span>Cod postal <code>039</code></span></li>
</ul>
<p class="bz-foot">Celelalte 21 de benzinarii nu apar pe harta si nu poti alimenta acolo. Soferii de cisterna descarca benzina si acolo. Cum cumperi o firma, cum angajezi oameni si cum se platesc salariile afli la <a href="/afaceri/elite-business-center">Elite Business Center</a>.</p>

</div>
