<style>
.oux-company{font:16px/1.6 system-ui,sans-serif;color:var(--oux-text);min-width:0;width:100%;overflow-wrap:break-word;container:oux-company / inline-size;}
.oux-company {
  --oux-company-muted: light-dark(color-mix(in srgb, var(--oux-ink), var(--oux-white) 35%), color-mix(in srgb, var(--oux-warm-white), var(--oux-ink) 19%));
  --oux-company-accent: light-dark(color-mix(in srgb, var(--oux-ink), var(--oux-gold) 46%), color-mix(in srgb, var(--oux-gold), var(--oux-warm-white) 46%));
  --oux-company-line: light-dark(color-mix(in srgb, var(--oux-white), var(--oux-ink) 26%), color-mix(in srgb, var(--oux-dark-gray), var(--oux-warm-white) 16%));
  --oux-company-panel: light-dark(var(--oux-white), var(--oux-dark-gray));
}
.oux-company *,.oux-company *::before,.oux-company *::after{box-sizing:border-box}
.oux-company a{color:inherit;text-underline-offset:.25em}
.oux-company a:focus-visible{outline:2px solid var(--oux-company-accent);outline-offset:5px;border-radius:4px}
.oux-company h1,.oux-company h2,.oux-company h3,.oux-company p,.oux-company figure{margin:0}
.oux-company h1,.oux-company h2,.oux-company h3{line-height:1.04;letter-spacing:-.05em;text-wrap:balance}
.oux-company .hero{text-align:center}
.oux-company .eyebrow{display:flex;align-items:center;gap:8px;color:var(--oux-company-accent);font-size:.71rem;font-weight:800;letter-spacing:.13em;text-transform:uppercase}
.oux-company .eyebrow::before{content:"";width:20px;height:1px;background:currentColor}
.oux-company .hero .eyebrow{justify-content:center}
article > .oux-company :is(h1, h2){--c_override: var(--reverse);}
.oux-company h1{font-size:clamp(2.85rem,8vw,5.6rem);margin:.14em 0 .17em}
.oux-company .intro{color:light-dark(color-mix(in srgb, var(--oux-ink), var(--oux-warm-white) 24%), color-mix(in srgb, var(--oux-warm-white), var(--oux-ink) 9%));font-size:clamp(.96rem,2vw,1.14rem);max-width:49ch;margin-inline:auto;text-wrap:pretty}
.oux-company .counter-stage{width:93%;max-width:545px;margin:clamp(19px,3vw,34px) auto 0;container-type:inline-size}
.oux-company .age-card{background:light-dark(color-mix(in srgb, var(--oux-white), var(--oux-gold) 12%), color-mix(in srgb, var(--oux-ink), var(--oux-gold) 12%));border-radius:1.52cqw;padding:1.74cqw 1.74cqw 2.26cqw;color:var(--oux-text)}
.oux-company .digits{display:grid;grid-template-columns:repeat(6,minmax(0,1fr));gap:1.74cqw}
.oux-company .digit{display:grid;place-items:center;min-width:0;height:17cqw;border-radius:.9cqw;background:light-dark(color-mix(in srgb, var(--oux-white), var(--oux-gold) 23%), color-mix(in srgb, var(--oux-ink), var(--oux-gold) 23%));font:400 10.55cqw/1 Consolas,"DejaVu Sans Mono",monospace;font-variant-numeric:tabular-nums}
.oux-company .digit svg{width:7.05cqw;height:10.55cqw;display:block}
.oux-company .age-caption{margin-top:1.42cqw;font-size:clamp(.76rem,3.38cqw,2rem);font-weight:760;line-height:1.2;letter-spacing:-.045em;text-wrap:balance}
.oux-company .age-caption span{color:var(--oux-company-accent);font-weight:650}
.oux-company .sr{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip-path:inset(50%);white-space:nowrap;border:0}
.oux-company .block{margin-top:clamp(21px,3.7vw,41px);border-top:1px solid var(--oux-company-line);padding-top:clamp(21px,3.7vw,41px)}
.oux-company h2{font-size:clamp(1.7rem,4vw,2.7rem);margin:.25em 0 0}
.oux-company h3{font-size:clamp(1.125rem,2.35vw,1.4rem);line-height:1.28;letter-spacing:-.03em}
.oux-company .editorial{display:grid;gap:12px}
.oux-company .editorial h2{margin:0}
.oux-company .editorial .eyebrow+h2{margin-top:.26em}
.oux-company .editorial-copy{min-width:0}
.oux-company .editorial-copy>p{color:var(--oux-company-muted);max-width:64ch;font-size:.95rem;text-wrap:pretty}
.oux-company .editorial-copy>p+p{margin-top:8px}
.oux-company .editorial-copy .arrow-link{margin-top:4px}
.oux-company .profile p{font-size:.85rem}
.oux-company .connection-body p{margin-top:6px;color:var(--oux-company-muted);font-size:.92rem;max-width:58ch}
.oux-company .card p{color:var(--oux-company-muted);font-size:.92rem;text-wrap:pretty}
.oux-company .arrow-link{display:inline-flex;align-items:center;gap:9px;color:var(--oux-company-accent);font-size:.88rem;font-weight:750;min-height:44px}
.oux-company .arrow-link svg{width:1em;height:1em;flex:none}
.oux-company .card{min-width:0;border:1px solid var(--oux-company-line);background:var(--oux-company-panel);border-radius:12px;padding:clamp(14px,2.6vw,23px)}
.oux-company .profile{display:grid;grid-template-columns:clamp(56px,8vw,86px) minmax(0,1fr);gap:8px 14px;align-items:start;background:linear-gradient(130deg,light-dark(color-mix(in srgb, var(--oux-white), var(--oux-gold) 15%), color-mix(in srgb, var(--oux-ink), var(--oux-gold) 15%)),var(--oux-company-panel) 85%)}
.oux-company .profile img{display:block;width:100%;height:auto;aspect-ratio:1;object-fit:cover;border:1px solid light-dark(color-mix(in srgb, var(--oux-white), var(--oux-ink) 35%), color-mix(in srgb, var(--oux-dark-gray), var(--oux-warm-white) 24%));border-radius:8px}
.oux-company .label{display:block;color:var(--oux-company-accent);font-size:.68rem;letter-spacing:.09em;font-weight:800;text-transform:uppercase;margin-bottom:6px}
.oux-company .card p{margin-top:6px}
.oux-company .open{display:grid;grid-template-columns:auto minmax(0,1fr);align-content:center;align-items:start;gap:13px;border:1px dashed light-dark(color-mix(in srgb, var(--oux-white), var(--oux-ink) 53%), color-mix(in srgb, var(--oux-ink), var(--oux-warm-white) 42%));background:light-dark(color-mix(in srgb, var(--oux-white), var(--oux-gold) 6%), color-mix(in srgb, var(--oux-ink), var(--oux-gold) 6%))}
.oux-company .open .plus{display:grid;place-items:center;width:34px;height:34px;border:1px dashed light-dark(color-mix(in srgb, var(--oux-white), var(--oux-ink) 53%), color-mix(in srgb, var(--oux-ink), var(--oux-warm-white) 42%));border-radius:50%;color:var(--oux-company-accent);font-size:1.2rem;line-height:1}
.oux-company .promo{display:inline-flex;align-items:center;gap:8px;margin-top:12px;font-size:.78rem;color:light-dark(color-mix(in srgb, var(--oux-ink), var(--oux-gold) 30%), var(--oux-warm-white))}
.oux-company .promo code{padding:3px 8px;border:1px solid light-dark(color-mix(in srgb, var(--oux-white), var(--oux-ink) 46%), color-mix(in srgb, var(--oux-ink), var(--oux-gold) 48%));border-radius:5px;background:light-dark(color-mix(in srgb, var(--oux-white), var(--oux-gold) 17%), color-mix(in srgb, var(--oux-ink), var(--oux-gold) 17%));color:var(--oux-company-accent);font-size:.85rem;font-weight:750;letter-spacing:.1em}
@container oux-company (max-width:620px){.oux-company .age-card{padding:2.4cqw 2.4cqw 2.9cqw}.oux-company .age-caption{margin-top:2cqw}}
.oux-company .network-groups{display:grid;grid-template-columns:minmax(0,1fr);gap:clamp(20px,3vw,32px);margin-top:22px}
.oux-company .network-groups > section{min-inline-size:0}
.oux-company .network-groups > section > h3{margin:0 0 11px}
.oux-company .network-groups > section > div.masonry{display:block;min-inline-size:0;max-inline-size:100%;columns:3 350px;column-gap:10px}
@container oux-company (max-width:709px){.oux-company .network-groups > section > div.masonry{column-width:250px}}
.oux-company .network-groups > section > div.masonry > .card{inline-size:100%;min-inline-size:0;max-inline-size:100%;margin:0 0 10px;overflow-wrap:anywhere;break-inside:avoid;break-inside:avoid-column}
.oux-company .network-groups > section > div.masonry > .card > div{min-inline-size:0}
.oux-company .network-groups > section > div.masonry > .connection-body{display:flow-root}
.oux-company .connection-body{background:linear-gradient(125deg,light-dark(color-mix(in srgb, var(--oux-white), var(--oux-gold) 10%), color-mix(in srgb, var(--oux-ink), var(--oux-gold) 10%)),var(--oux-company-panel) 85%);overflow-wrap:anywhere}
.oux-company .brand-guide h2{margin-top:.22em}
.oux-company .brand-row{margin-top:clamp(17px,2.4vw,27px)}
.oux-company .brand-row h3{margin-bottom:10px}
.oux-company .brand-guide{--brand-card-min:160px;--brand-gap:10px;}
.oux-company .brand-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,var(--brand-card-min)),1fr));gap:var(--brand-gap)}
.oux-company .brand-grid figure,.oux-company .palette li{margin:0;min-width:0;border:1px solid var(--oux-company-line);border-radius:11px;overflow:hidden;background:var(--oux-company-panel)}
.oux-company .brand-grid figcaption,.oux-company .swatch-caption{display:flex;align-items:baseline;justify-content:space-between;flex-wrap:wrap;gap:2px 6px;padding:8px 11px;color:var(--oux-text);font-size:.77rem;line-height:1.4}
.oux-company .palette{list-style:none;padding:0;margin:0}
.oux-company .swatch{display:block;min-height:clamp(42px,6vw,75px);background:var(--oux-company-swatch);border-bottom:1px solid var(--oux-company-line)}
.oux-company .base-palette,.oux-company .mix-palette{grid-template-columns:repeat(3,minmax(0,1fr))}
.oux-company .mix-palette .swatch{display:grid;place-items:center;background:color-mix(in oklab,light-dark(var(--oux-black),var(--oux-white)) var(--oux-company-mix),light-dark(var(--oux-white),var(--oux-black)));color:light-dark(var(--oux-black),var(--oux-white));font-size:clamp(1rem,3vw,1.8rem)}
.oux-company .mix-palette li:last-child .swatch{color:light-dark(var(--oux-white),var(--oux-black))}
@container oux-company (max-width:480px){.oux-company .base-palette{grid-template-columns:repeat(2,minmax(0,1fr))}}
.oux-company .swatch.oux-rainbow{background:var(--oux-rainbow-frame,var(--oux-gold))}
.oux-company .palette code{font-size:.73rem;color:var(--oux-company-muted)}
@container oux-company (max-width:480px){.oux-company .brand-guide{--brand-gap:5px}.oux-company .brand-grid figcaption,.oux-company .swatch-caption{padding-inline:6px}.oux-company .palette code{font-size:.67rem}}
.oux-company .direction-copy>h3{margin:0 0 6px}
.oux-company .direction-copy>p+h3{margin-top:16px}
.oux-company .network-groups > section > div.masonry h4{margin:0;font-size:clamp(1rem,2.4vw,1.34rem);letter-spacing:-.035em;line-height:1.18}
.oux-company .special-palette{max-width:min(100%,max(calc(var(--brand-card-min) * 2 + var(--brand-gap)),calc((100% - var(--brand-gap)) * 2 / 3)))}
.oux-company .brand-intro{margin-top:8px;max-width:67ch;color:var(--oux-company-muted);font-size:.95rem;text-wrap:pretty}
article:has(> .oux-company) {
 color-scheme:dark;
 isolation:isolate;position:relative;overflow:hidden;
 border:1px solid color-mix(in srgb, var(--oux-dark-gray), var(--oux-warm-white) 17%) !important;
 background:radial-gradient(at 100% 0%,color-mix(in srgb, var(--oux-gold) 10%, transparent),transparent 50%),linear-gradient(135deg,color-mix(in srgb, var(--oux-dark-gray), var(--oux-warm-white) 3%),var(--oux-ink) 70%) !important;
}
.oux-company :is(h1,h2,h3,h4,p,figure,ul){max-width:100%}
.oux-company .intro{max-width:49ch;margin-inline:auto}
.oux-company .brand-intro{max-width:67ch}
.oux-company .arrow-link{color:var(--oux-company-accent)}
.oux-company .palette li{list-style:none;padding:0}
</style>
<div class="oux-company" lang="en">
<header class="hero">
<h1 id="company-title">Osaühing <em>X</em></h1>
<p class="intro">An IT company from Pärnu County that helps you get more out of the tools you use at work.</p>
<div class="counter-stage">
<figure class="age-card" aria-label="Company age" data-day-one="day" data-day-many="days">
<span class="sr" data-age-text></span><img aria-hidden="true" alt="" width="1" height="1" style="display:none" src="data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7" onload="const card=this.closest(&#x27;.age-card&#x27;); if(!card||card.dataset.counterReady)return; card.dataset.counterReady=&#x27;true&#x27;; const started=Date.parse(card.querySelector(&#x27;time&#x27;).dateTime); const fmt=new Intl.DateTimeFormat(&#x27;en-GB&#x27;,{timeZone:&#x27;Europe/Tallinn&#x27;,year:&#x27;numeric&#x27;,month:&#x27;numeric&#x27;,day:&#x27;numeric&#x27;}); const digits=card.querySelector(&#x27;.digits&#x27;); const label=card.querySelector(&#x27;[data-age-text]&#x27;); const zero=&#x27;&lt;svg aria-hidden=&quot;true&quot; viewBox=&quot;0 0 65 96&quot; fill=&quot;none&quot; stroke=&quot;currentColor&quot; stroke-width=&quot;8&quot;&gt;&lt;ellipse cx=&quot;32.5&quot; cy=&quot;48&quot; rx=&quot;22.5&quot; ry=&quot;31.75&quot;/&gt;&lt;path d=&quot;M13 68 52 28&quot;/&gt;&lt;/svg&gt;&#x27;; let previous; const refresh=()=&gt;{ if(!card.isConnected)return; const parts=Object.fromEntries(fmt.formatToParts(new Date()).map(({type,value})=&gt;[type,value])); const today=Date.UTC(Number(parts.year),Number(parts.month)-1,Number(parts.day)); const count=Math.max(0,(today-started)/86400000); if(count!==previous){ previous=count; const chars=String(count).padStart(6,&#x27;0&#x27;); if(chars.length!==6)digits.style.gridTemplateColumns=&#x27;repeat(&#x27;+chars.length+&#x27;,minmax(0,1fr))&#x27;; digits.replaceChildren(...Array.from(chars,char=&gt;{ const tile=document.createElement(&#x27;span&#x27;); tile.className=&#x27;digit&#x27;; if(char===&#x27;0&#x27;){tile.innerHTML=zero;}else{tile.textContent=char;} return tile; })); label.textContent=count+&#x27; &#x27;+(count===1?card.dataset.dayOne:card.dataset.dayMany); } setTimeout(refresh,1015-Date.now()%1000); }; refresh();">
<div class="digits" aria-hidden="true"><span class="digit">–</span><span class="digit">–</span><span class="digit">–</span><span class="digit">–</span><span class="digit">–</span><span class="digit">–</span></div>
<figcaption class="age-caption">Days in business <span>since <time datetime="2025-12-17">17 December 2025</time></span></figcaption>
<noscript><span class="sr">The day counter requires JavaScript.</span></noscript>
</figure>
</div>
</header>
<section class="block editorial" aria-labelledby="direction-title">
<div><span class="eyebrow">Our direction</span><h2 id="direction-title">IT that supports decisions and creates value</h2></div>
<div class="editorial-copy direction-copy">
<h3>Less fragmented tools</h3>
<p>When a task starts in email, moves to a spreadsheet and ends with a separate reminder, it creates more manual work than necessary. Osaühing X helps small businesses identify those gaps and make their existing tools work better together.</p>
<h3>Start with what gets in the way</h3>
<p>Before suggesting a new solution, we look at how the work is done and where time gets lost. Sometimes a configuration change or a small improvement is enough. If not, it gives us a clearer idea of what is worth building.</p>
<h3>Plan for what comes next</h3>
<p>A good solution still fits when the business changes how it works. It should be easy to manage and extend, and the business should stay in control of its data.</p>
<a class="arrow-link" href="/@/price-list">View pricing <svg aria-hidden="true" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5"><path d="M2.5 8h10.75M9 3.75 13.25 8 9 12.25"/></svg></a>
</div>
</section>
<section class="block brand-guide" aria-labelledby="identity-title">
<span class="eyebrow">Corporate Visual Identity</span>
<h2 id="identity-title">Brand</h2>
<p class="brand-intro">The visual style of Osaühing X in one place. Serious, but not too serious.</p>
<div class="brand-row">
<h3>Colour</h3>
<ul class="brand-grid palette base-palette" aria-label="Base colours">
<li><span class="swatch" style="--oux-company-swatch:var(--oux-black)" aria-hidden="true"></span><span class="swatch-caption"><strong>Black</strong><code>#000</code></span></li>
<li><span class="swatch" style="--oux-company-swatch:var(--oux-white)" aria-hidden="true"></span><span class="swatch-caption"><strong>White</strong><code>#FFF</code></span></li>
</ul>
</div>
<div class="brand-row">
<h3>Colour mixes</h3>
<ul class="brand-grid palette mix-palette" aria-label="Theme-aware colour mixes">
<li><strong class="swatch" style="--oux-company-mix:10%">10%</strong><span class="swatch-caption">Page background</span></li>
<li><strong class="swatch" style="--oux-company-mix:27%">27%</strong><span class="swatch-caption">Cards and sidebar</span></li>
<li><strong class="swatch" style="--oux-company-mix:72%">72%</strong><span class="swatch-caption">Details</span></li>
</ul>
</div>
<div class="brand-row">
<h3>For special occasions</h3>
<ul class="brand-grid palette special-palette" aria-label="Special occasion colours">
<li><span class="swatch" style="--oux-company-swatch:var(--oux-gold)" aria-hidden="true"></span><span class="swatch-caption"><strong>Gold</strong><code>#da3</code></span></li>
<li><span class="swatch oux-rainbow" aria-hidden="true"></span><span class="swatch-caption"><strong>Rainbow</strong></span></li>
</ul>
</div>
</section>
<section class="block network" aria-labelledby="network-title">
<span class="eyebrow">Network</span>
<h2 id="network-title">People and organisations</h2>
<div class="network-groups">
<section class="team" aria-labelledby="team-title">
<h3 id="team-title">Team</h3>
<div class="masonry">
<div class="card profile">
<img src="https://raw.githubusercontent.com/Osauhing-X/public/www/content/oux.ee/pages/company/ceo.jpg" alt="" width="65" height="65">
<div><span class="label">Founder and developer</span><h4>Taavi Toodu</h4><p>Qualified junior IT systems specialist (Estonian Qualifications Framework level 4) and Svelte developer.</p></div>
</div>
<div class="card open"><div class="plus" aria-hidden="true">+</div><div><h4>Room to grow</h4><p>Osaühing X is currently a one-person company. As the business grows, we will look for new people to join us.</p></div></div>
</div>
</section>
<section aria-labelledby="partners-title">
<h3 id="partners-title">Business partners</h3>
<div class="masonry">
<div class="card connection-body"><h4>Veebimajutus.ee</h4><p>Web hosting partner.</p><div class="promo">Promo code <code>OUX</code></div></div>
</div>
</section>
<section aria-labelledby="collab-title">
<h3 id="collab-title">Collaboration</h3>
<div class="masonry">
<div class="card connection-body"><h4>Pärnu County Development Centre</h4><p>Business incubator: shaping the Osaühing X business model and developing Workspace.</p></div>
</div>
</section>
</div>
</section>
<section class="block editorial" aria-labelledby="invite-title">
<div><span class="eyebrow">Open to proposals</span><h2 id="invite-title">Business opportunities</h2></div>
<div class="editorial-copy"><p>We welcome ideas from businesses and individuals. If you have a specific need, a project or a partnership idea, tell us about it. We can see whether there is a good fit for working together in the longer term.</p>
<a class="arrow-link" href="/?popover=contact">Get in touch <svg aria-hidden="true" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5"><path d="M2.5 8h10.75M9 3.75 13.25 8 9 12.25"/></svg></a></div>
</section>
</div>
