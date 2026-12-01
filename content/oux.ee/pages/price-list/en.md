<style>
.oux-pricing { color-scheme: dark; --bg: #151515; --panel: #1d1d1d; --panel-2: #222; --stroke: #383838; --text: #f6f4ef; --muted: #b4b2ac; --gold: #f2c85a; --gold-soft: #e2b64b; }
.oux-pricing * { box-sizing: border-box; }
.oux-pricing { width: 100%; min-width: 0px; }
.oux-pricing :is(h1, :is(h2, [role="heading"][aria-level="2"]), :is(h3, [role="heading"][aria-level="3"]), p) { margin-top: 0px; }
.oux-pricing a { color: inherit; }
.oux-pricing .eyebrow { display: inline-flex; align-items: center; gap: 9px; color: var(--gold); font-size: 11px; font-weight: 800; letter-spacing: 0.15em; text-transform: uppercase; }
.oux-pricing .eyebrow::before { content: ""; width: 20px; height: 1px; background: currentcolor; }
.oux-pricing .hero { position: relative; overflow: hidden; padding: 30px; border: 1px solid rgb(66, 64, 56); border-radius: 14px; background: radial-gradient(at 100% 0%, rgba(242, 200, 90, 0.1), transparent 50%), linear-gradient(135deg, rgb(34, 33, 29), rgb(23, 23, 23) 70%); }
.oux-pricing .hero::after { content: "X"; position: absolute; right: -12px; top: -66px; font-size: 250px; font-weight: 900; line-height: 1; color: rgba(242, 200, 90, 0.035); pointer-events: none; }
.oux-pricing .hero h1 { position: relative; margin: 18px 0px 10px; font-size: clamp(34px, 7vw, 56px); font-weight: 770; letter-spacing: -0.065em; line-height: 1.05; }
.oux-pricing .hero h1 span { color: var(--gold); }
.oux-pricing .hero p { position: relative; max-width: 480px; margin: 0px; color: rgb(209, 206, 197); font-size: 14px; line-height: 1.7; }
.oux-pricing .hero-meta { position: relative; display: flex; flex-wrap: wrap; gap: 10px; margin-top: 23px; }
.oux-pricing .hero-meta span { border: 1px solid rgb(74, 70, 60); color: rgb(221, 212, 191); background: rgb(41, 39, 31); border-radius: 100px; padding: 5px 11px; font-size: 11px; font-weight: 650; }
.oux-pricing .section { margin-top: 36px; }
.oux-pricing .section-heading { display: flex; justify-content: space-between; align-items: end; gap: 18px; margin-bottom: 16px; }
.oux-pricing .section-num { display: block; margin-bottom: 5px; color: var(--gold); font-size: 11px; letter-spacing: 0.11em; font-weight: 800; }
.oux-pricing :is(h2, [role="heading"][aria-level="2"]) { font-size: 23px; letter-spacing: -0.04em; line-height: 1.22; margin: 0px; }
.oux-pricing .section-description { color: var(--muted); font-size: 13px; margin: 8px 0px 0px; }
.oux-pricing .rates { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
.oux-pricing .rate { display: flex; flex-direction: column; min-width: 0px; padding: 20px; min-height: 180px; border: 1px solid var(--stroke); border-radius: 12px; background: var(--panel); }
.oux-pricing .rate.featured { border-color: rgb(116, 96, 57); background: linear-gradient(150deg, rgb(48, 42, 29), rgb(29, 29, 29) 75%); }
.oux-pricing .rate-top { display: flex; justify-content: space-between; align-items: start; gap: 8px; }
.oux-pricing .rate-label { font-size: 14px; font-weight: 730; letter-spacing: -0.02em; line-height: 1.3; }
.oux-pricing .tag { flex-shrink: 0; border: 1px solid rgb(117, 97, 53); color: rgb(243, 208, 122); padding: 2px 7px; border-radius: 4px; font-size: 9px; font-weight: 750; text-transform: uppercase; letter-spacing: 0.04em; }
.oux-pricing .rate p { margin: 8px 0px 0px; color: var(--muted); font-size: 12px; line-height: 1.55; }
.oux-pricing .price { margin-top: auto; padding-top: 16px; display: flex; align-items: baseline; gap: 5px; font-size: 29px; font-weight: 790; letter-spacing: -0.06em; line-height: 1; font-variant-numeric: tabular-nums; }
.oux-pricing .price small { color: var(--muted); font-size: 12px; font-weight: 450; letter-spacing: 0px; }
.oux-pricing .rate.featured .price { color: var(--gold); }
.oux-pricing .notice { display: flex; gap: 12px; align-items: start; margin-top: 12px; padding: 14px 16px; color: rgb(213, 209, 199); border: 1px solid rgb(53, 52, 49); background: rgb(32, 32, 30); border-radius: 10px; font-size: 12px; }
.oux-pricing .notice svg { width: 18px; height: 18px; flex: 0 0 auto; color: var(--gold); margin-top: 1px; }
.oux-pricing .notice p { margin: 0px; }
.oux-pricing .button:focus-visible, .oux-pricing summary:focus-visible { outline: 3px solid var(--gold); outline-offset: 3px; }
.oux-pricing .focus-tabs { margin-top: 18px; border: 1px solid rgb(77, 71, 57); border-radius: 14px; overflow: hidden; background: linear-gradient(145deg, rgb(37, 35, 29), rgb(25, 25, 25) 70%); }
.oux-pricing .focus-tablist { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; padding: 7px; background: rgb(23, 23, 23); border-bottom: 1px solid var(--stroke); }
.oux-pricing .focus-tab { display: flex; justify-content: center; align-items: center; gap: 10px; min-width: 0px; padding: 13px 9px; border: 1px solid transparent; border-radius: 9px; background: transparent; color: rgb(170, 167, 158); font-style: inherit; font-variant: inherit; font-stretch: inherit; line-height: inherit; font-family: inherit; font-optical-sizing: inherit; font-size-adjust: inherit; font-kerning: inherit; font-feature-settings: inherit; font-variation-settings: inherit; font-language-override: inherit; font-size: 12px; font-weight: 750; cursor: pointer; transition: background 0.18s, color 0.18s, border-color 0.18s; }
.oux-pricing .focus-tab svg { width: 20px; height: 20px; flex: 0 0 auto; }
.oux-pricing .focus-tab:hover { background: rgb(41, 40, 36); color: var(--text); }
.oux-pricing .focus-tab[aria-selected="true"] { background: rgb(51, 43, 28); color: rgb(246, 215, 131); border-color: rgb(118, 96, 55); }
.oux-pricing .focus-tab:focus-visible { outline: 3px solid var(--gold); outline-offset: -3px; }
.oux-pricing .focus-panel { padding: 26px; min-height: 235px; }
.oux-pricing .focus-panel[hidden] { display: none; }
.oux-pricing .focus-panel p { max-width: 570px; font-size: 13px; color: rgb(200, 196, 185); line-height: 1.7; margin: 0px; }
.oux-pricing details { border: 1px solid var(--stroke); border-radius: 11px; background: rgb(32, 32, 32); overflow: hidden; }
.oux-pricing summary { display: flex; gap: 13px; align-items: center; cursor: pointer; list-style: none; padding: 19px; }
.oux-pricing summary::-webkit-details-marker { display: none; }
.oux-pricing summary strong { display: block; font-size: 14px; }
.oux-pricing .toggle { display: grid; flex: 0 0 auto; place-items: center; width: 30px; height: 30px; border: 1px solid rgb(85, 85, 85); border-radius: 8px; font-size: 20px; line-height: 1; color: var(--gold); transition: transform 0.2s; }
.oux-pricing details[open] .toggle { transform: rotate(45deg); }
.oux-pricing .details-body { border-top: 1px solid var(--stroke); padding: 16px 19px 19px; color: rgb(195, 192, 183); font-size: 12px; }
.oux-pricing .details-body p { margin: 0px; }
.oux-pricing .quote { padding: 26px; border-radius: 13px; border: 1px solid rgb(89, 75, 49); background: linear-gradient(125deg, rgb(51, 42, 26) 0%, rgb(29, 29, 28) 75%); }
.oux-pricing .quote :is(h2, [role="heading"][aria-level="2"]) { font-size: 24px; }
.oux-pricing .quote p { max-width: 520px; margin: 10px 0px 18px; color: rgb(212, 208, 198); font-size: 13px; }
.oux-pricing .button { display: inline-flex; justify-content: center; align-items: center; gap: 10px; min-height: 43px; border-radius: 8px; background: var(--gold); padding: 11px 17px; text-decoration: none; font-size: 12px; font-weight: 850; color: rgb(20, 18, 12) !important; }
.oux-pricing .button:hover { background: rgb(255, 224, 141); }
.oux-pricing .legal { margin-top: 24px; padding-top: 20px; border-top: 1px solid var(--stroke); }
.oux-pricing .legal :is(h2, [role="heading"][aria-level="2"]) { font-size: 17px; margin-bottom: 9px; }
.oux-pricing .legal p, .oux-pricing .legal li { color: var(--muted); font-size: 12px; }
.oux-pricing .legal ul { padding-left: 18px; }
.oux-pricing .legal a { text-underline-offset: 3px; }
.oux-pricing .footnote { margin-top: 23px; color: rgb(142, 140, 135); font-size: 11px; font-style: italic; }
@container oux-pricing (max-width: 540px) {
.oux-pricing .hero { padding: 23px 19px; }
.oux-pricing .rates { grid-template-columns: 1fr; }
.oux-pricing .focus-tab { font-size: 11px; gap: 6px; }
.oux-pricing .focus-tab svg { width: 18px; height: 18px; }
.oux-pricing .focus-panel { padding: 19px; }
.oux-pricing .rate { min-height: 150px; }
.oux-pricing .section-heading { display: block; }
.oux-pricing .quote { padding: 21px; }
}
@media (prefers-reduced-motion: reduce) {
.oux-pricing .toggle { transition: none; }
}
.oux-pricing .focus-tablist { grid-template-columns: repeat(3, minmax(0px, 1fr)); }
.oux-pricing .focus-panel { padding: 22px; min-height: 0px; }
.oux-pricing .focus-panel .section { margin-top: 25px; }
.oux-pricing .focus-panel .section:first-of-type { margin-top: 22px; }
.oux-pricing .panel-intro { border-bottom: 1px solid var(--stroke); padding-bottom: 17px; }
.oux-pricing .panel-intro :is(h2, [role="heading"][aria-level="2"]) { margin: 5px 0px 8px; font-size: 24px; }
.oux-pricing .panel-intro p { margin: 0px; color: var(--muted); font-size: 13px; line-height: 1.65; }
.oux-pricing .focus-panel .rate { min-height: 175px; }
.oux-pricing .focus-panel .section-heading { margin-bottom: 12px; }
.oux-pricing .focus-panel .section :is(h2, [role="heading"][aria-level="2"]) { font-size: 19px; }
@container oux-pricing (max-width: 520px) {
.oux-pricing .focus-tab { flex-direction: column; gap: 5px; padding: 10px 3px; font-size: 11px; }
.oux-pricing .focus-tab svg { width: 22px; height: 22px; }
.oux-pricing .focus-panel { padding: 14px; }
.oux-pricing .focus-panel .rate { min-height: 0px; }
}
.oux-pricing .focus-tabs { margin-top: 18px; border: 0px; border-radius: 0px; overflow: visible; background: none; }
.oux-pricing .focus-tablist { border: 1px solid var(--stroke); border-radius: 12px; padding: 6px; background: rgb(28, 28, 28); }
.oux-pricing .focus-panel { padding: 25px 0px 0px; min-height: 0px; background: transparent; border: 0px; }
.oux-pricing .panel-intro { border-bottom: 0px; padding-bottom: 0px; margin-bottom: 22px; }
.oux-pricing .focus-panel .section:first-of-type { margin-top: 23px; }
.oux-pricing .focus-panel .section { margin-top: 30px; }
@container oux-pricing (max-width: 520px) {
.oux-pricing .focus-panel { padding: 22px 0px 0px; }
}
.oux-pricing .smart-rates .rate { min-height: 205px; }
.oux-pricing .extra-services { display: grid; gap: 0px; margin-top: 19px; }
.oux-pricing .account-section { display: grid; grid-template-columns: minmax(0px, 1fr) 155px; align-items: center; gap: 22px; padding: 26px; border: 1px solid rgb(91, 76, 47); border-radius: 12px; background: linear-gradient(125deg, rgb(40, 37, 30), rgb(27, 27, 27)); }
.oux-pricing .account-section :is(h2, [role="heading"][aria-level="2"]) { margin: 7px 0px 11px; }
.oux-pricing .account-section p { margin: 0px 0px 14px; font-size: 12px; color: rgb(203, 199, 188); }
@container oux-pricing (max-width: 540px) {
.oux-pricing .account-section { grid-template-columns: 1fr; padding: 20px; }
}
.oux-pricing .smart-journey { position: relative; display: grid; margin: 25px 0px 22px; }
.oux-pricing .journey-item { display: grid; grid-template-columns: 48px minmax(0px, 1fr); gap: 16px; position: relative; padding: 0px 0px 21px; }
.oux-pricing .journey-item:last-child { padding-bottom: 0px; }
.oux-pricing .journey-item:not(:last-child)::before { content: ""; position: absolute; top: 46px; bottom: 0px; left: 23px; width: 1px; background: linear-gradient(var(--gold),var(--stroke)); opacity: 0.65; }
.oux-pricing .journey-marker { width: 48px; height: 48px; display: grid; place-items: center; border: 1px solid rgb(93, 75, 42); border-radius: 14px; color: var(--gold); background: linear-gradient(140deg, rgb(48, 40, 27), rgb(28, 28, 28)); }
.oux-pricing .journey-marker svg { width: 22px; height: 22px; }
.oux-pricing .journey-body { min-width: 0px; border-bottom: 1px solid var(--stroke); padding: 2px 0px 19px; }
.oux-pricing .journey-item:last-child .journey-body { border-bottom: 0px; padding-bottom: 0px; }
.oux-pricing .journey-top { display: flex; align-items: baseline; gap: 12px; flex-wrap: wrap; }
.oux-pricing .journey-index { color: var(--gold); font-size: 10px; font-weight: 800; letter-spacing: 0.08em; }
.oux-pricing .journey-top strong { font-size: 15px; }
.oux-pricing .journey-body p { color: var(--muted); margin: 5px 0px 0px; font-size: 12px; line-height: 1.7; }
.oux-pricing .account-section { display: block; }
.oux-pricing .account-copy { max-width: 100%; }
@container oux-pricing (max-width: 540px) {
.oux-pricing .journey-item { grid-template-columns: 42px minmax(0px, 1fr); gap: 12px; }
.oux-pricing .journey-marker { width: 42px; height: 42px; }
.oux-pricing .journey-item:not(:last-child)::before { left: 20px; top: 40px; }
}
.oux-pricing #panel-extra .extra-services { display: grid; grid-template-columns: repeat(2, minmax(0px, 1fr)); gap: 10px; margin-top: 20px; }
.oux-pricing #panel-extra .extra-rate { min-height: 185px; }
.oux-pricing #panel-extra .extra-rate-footer { margin-top: auto; padding-top: 18px; color: var(--gold); font-size: 13px; font-weight: 750; }
@container oux-pricing (max-width: 540px) {
.oux-pricing #panel-extra .extra-services { grid-template-columns: 1fr; }
.oux-pricing #panel-extra .extra-rate { min-height: 0px; }
}
.oux-pricing .account-section { display: block; margin-top: 24px; padding: 20px 0px 0px; border-right: 0px; border-bottom: 0px; border-left: 0px; border-image: none; border-top: 1px solid var(--stroke); border-radius: 0px; background: none; }
.oux-pricing .account-section :is(h2, [role="heading"][aria-level="2"]) { font-size: 17px; margin: 0px 0px 9px; letter-spacing: normal; }
.oux-pricing .account-section p { max-width: 640px; margin: 0px 0px 9px; color: var(--muted); font-size: 12px; }
.oux-pricing .account-plain-link { display: inline; font-size: 12px; font-weight: 400; color: var(--muted); text-decoration: underline; text-underline-offset: 3px; }
.oux-pricing .account-plain-link:hover { color: var(--text); }
.oux-pricing .account-plain-link:focus-visible { outline: 3px solid var(--gold); outline-offset: 3px; }
.oux-pricing #panel-it .extra-services { display: grid; grid-template-columns: repeat(2, minmax(0px, 1fr)); gap: 10px; }
@container oux-pricing (max-width: 540px) {
.oux-pricing #panel-it .extra-services { grid-template-columns: 1fr; }
}
.oux-pricing .focus-tablist { grid-template-columns: repeat(4, minmax(0px, 1fr)); }
@container oux-pricing (max-width: 540px) {
.oux-pricing .focus-tab { gap: 4px; padding: 10px 2px; font-size: 10px; }
.oux-pricing .focus-tab svg { width: 20px; height: 20px; }
}
article:has(> .oux-pricing) { min-width: 0; max-width: 100%; }
.oux-pricing { container: oux-pricing / inline-size; display: block; min-width: 0; width: 100%; max-width: 100%; font: 15px/1.6 Inter, ui-sans-serif, system-ui, sans-serif; color: var(--text); white-space: normal; overflow-wrap: anywhere; }
.oux-pricing, .oux-pricing *, .oux-pricing *::before, .oux-pricing *::after { box-sizing: border-box; }
.oux-pricing :is(header,section,div,p,h1,:is(h2, [role="heading"][aria-level="2"]),:is(h3, [role="heading"][aria-level="3"]),ul,li,small,span,a,button,summary) { white-space: normal; }
.oux-pricing :is(h1,:is(h2, [role="heading"][aria-level="2"]),:is(h3, [role="heading"][aria-level="3"])) { font-family: inherit; color: var(--text); }
.oux-pricing .hero h1 { font-size: clamp(29px, 8cqi, 54px); }
.oux-pricing .hero { min-width: 0; }
.oux-pricing .rates { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.oux-pricing .rate-top, .oux-pricing .price { flex-wrap: wrap; }
.oux-pricing .focus-tab { flex-wrap: wrap; min-height: 44px; }
.oux-pricing .focus-panel[hidden] { display: none !important; }
.oux-pricing .connect-prices { display: grid; gap: 7px; margin: auto 0 0; padding: 14px 0 0; }
.oux-pricing .connect-prices > div { display: flex; flex-wrap: wrap; align-items: baseline; justify-content: space-between; gap: 4px 10px; padding-top: 6px; border-top: 1px solid var(--stroke); }
.oux-pricing .connect-prices dt { font-size: 12px; }
.oux-pricing .connect-prices dd { margin: 0; font-size: 16px; font-weight: 780; }
.oux-pricing .connect-prices small { color: var(--muted); font-size: 11px; font-weight: 450; }
.oux-pricing .connect-saving { color: var(--gold); }
.oux-pricing .other-services { margin-top: 16px; }
.oux-pricing .other-services summary { justify-content: space-between; }
.oux-pricing .other-services .details-body :is(h3, [role="heading"][aria-level="3"]) { font-size: 15px; margin: 0 0 5px; }
.oux-pricing .other-services .details-body p + :is(h3, [role="heading"][aria-level="3"]) { margin-top: 16px; }
.oux-pricing .quote .quote-title { margin-top: 15px; }
@container oux-pricing (max-width: 540px) { .oux-pricing .rates { grid-template-columns: minmax(0, 1fr); } }
@container oux-pricing (max-width: 385px) { .oux-pricing .focus-tablist { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
</style>

<div aria-labelledby="pricing-title" class="oux-pricing">
<header class="hero">
<span class="eyebrow">Osaühing X / Services</span>
<h1 id="pricing-title">Clear pricing.<br/><span>Practical results.</span></h1>
<p>Explore development, smart home, IT support and additional services. Manage your invoices, services and orders in OUX self-service.</p>
<div class="hero-meta"><span>Development and software</span><span>Prices in euros (€)</span></div>
</header>
<section aria-labelledby="focus-title" class="section switcher"><span class="section-num">SERVICES AND PRICING</span><h2 id="focus-title">Choose a service</h2><p class="section-description">Use the four tabs to compare prices, see what’s included and check the terms.</p><div class="focus-tabs"><div aria-label="Price list service categories" class="focus-tablist" role="tablist" onclick="const tab=event.target.closest('button[role=tab]');if(!tab||!this.contains(tab))return;const page=this.closest('.oux-pricing');for(const candidate of this.querySelectorAll('button[role=tab]')){const active=candidate===tab;candidate.setAttribute('aria-selected',String(active));candidate.tabIndex=active?0:-1;page.querySelector('#'+candidate.getAttribute('aria-controls')).hidden=!active;}" onkeydown="const tabs=Array.from(this.querySelectorAll('button[role=tab]'));const i=tabs.indexOf(event.target);if(i&lt;0)return;const next={ArrowRight:(i+1)%tabs.length,ArrowLeft:(i+tabs.length-1)%tabs.length,Home:0,End:tabs.length-1}[event.key];if(next===undefined)return;event.preventDefault();tabs[next].click();tabs[next].focus();"><button aria-controls="panel-code" aria-selected="true" class="focus-tab" id="tab-code" role="tab" tabindex="0" type="button"><svg aria-hidden="true" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" viewBox="0 0 24 24"><path d="m8 8-4 4 4 4m8-8 4 4-4 4M14 4l-4 16"/></svg><span>Development</span></button><button aria-controls="panel-home" aria-selected="false" class="focus-tab" id="tab-home" role="tab" tabindex="-1" type="button"><svg aria-hidden="true" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" viewBox="0 0 24 24"><path d="m3 10 9-7 9 7v10a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1z"/><path d="M9 21v-7h6v7"/></svg><span>Smart home</span></button><button aria-controls="panel-it" aria-selected="false" class="focus-tab" id="tab-it" role="tab" tabindex="-1" type="button"><svg aria-hidden="true" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" viewBox="0 0 24 24"><rect height="13" rx="2" width="18" x="3" y="4"/><path d="M8 21h8m-4-4v4m-5-9 3-3 2 2 4-4"/></svg><span>IT support</span></button><button aria-controls="panel-extra" aria-selected="false" class="focus-tab" id="tab-extra" role="tab" tabindex="-1" type="button"><svg aria-hidden="true" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" viewBox="0 0 24 24"><path d="M12 3v18M3 12h18"/><circle cx="12" cy="12" r="9"/></svg><span>Additional services</span></button></div><div aria-labelledby="tab-code" class="focus-panel" id="panel-code" role="tabpanel" tabindex="0"><div class="panel-intro"><span class="section-num">01 / DEVELOPMENT</span><div role="heading" aria-level="2">A solution built around your workflow</div><p>Web development, custom software, workflow automation and Workspace module development.</p></div><section aria-labelledby="rates-title" class="section">
<div class="section-heading"><div><div id="rates-title" role="heading" aria-level="2">Hourly development rates</div><p class="section-description">Rates are per hour of work.</p></div></div>
<div class="rates">
<div class="rate featured"><div class="rate-top"><span class="rate-label">Web development</span><span class="tag">Core service</span></div><p>Svelte and SvelteKit apps, websites and user interfaces.</p><div class="price">€28.10 <small>/ hour</small></div></div>
<div class="rate"><div class="rate-top"><span class="rate-label">Custom software</span></div><p>Custom software, workflow automation, API integrations and Workspace modules and features.</p><div class="price">€37.46 <small>/ hour</small></div></div>
<div class="rate"><div class="rate-top"><span class="rate-label">CMS development and maintenance</span></div><p>WordPress development, updates, fixes and administration.</p><div class="price">€18.73 <small>/ hour</small></div></div>
</div>
<div class="notice"><svg aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M12 10v6m0-9v1"/></svg><p><strong>How we price the work.</strong> We agree on the scope and final price before work begins. Smaller fixes are billed at the relevant hourly rate.</p></div>
</section><section aria-labelledby="care-title" class="section">
<div id="care-title" role="heading" aria-level="2">Further development of custom software</div>
<p class="section-description">We only provide further development for custom software that Osaühing X built from start to finish. We do not extend custom projects built by other developers.</p>
<div class="notice"><svg aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M12 10v6m0-9v1"/></svg><p><strong>Pricing for further development. </strong>We add features and make improvements at an hourly rate or for an agreed price. We confirm the scope and cost before work begins.</p></div>
</section></div><div aria-labelledby="tab-home" class="focus-panel" hidden="" id="panel-home" role="tabpanel" tabindex="0"><div class="panel-intro"><span class="section-num">02 / SMART HOME</span><div role="heading" aria-level="2">Make your home smarter</div><p>Tell us what you want to achieve, the problem you want to solve and your budget. We’ll find devices that fit your needs and work with your existing system.</p></div>
<div class="rates smart-rates">
<div class="rate featured"><div class="rate-top"><span class="rate-label">Device and solution selection</span></div><p>We review your needs and budget, research suitable smart home devices, compare their features and check compatibility with your existing setup.</p><div class="price"><small>IT support hourly rate or an agreed price</small></div></div>
<div class="rate"><div class="rate-top"><span class="rate-label">On-site setup</span></div><p>We connect devices in software, configure controls and automations, and check that everything works as agreed.</p><div class="price"><small>IT support hourly rate or an agreed price</small></div></div>
</div>
<div aria-label="Three steps to a smart home" class="smart-journey">
<div class="journey-item"><div aria-hidden="true" class="journey-marker"><svg fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" viewBox="0 0 24 24"><path d="M12 20h9M12 4h9M3 6l2 2 4-4M3 18l2 2 4-4M12 12h9"/></svg></div><div class="journey-body"><div class="journey-top"><span class="journey-index">01 / YOUR GOAL</span><strong>Tell us what you want to achieve</strong></div><p>We clarify which features you need, the problem you want to solve and your budget.</p></div></div>
<div class="journey-item"><div aria-hidden="true" class="journey-marker"><svg fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" viewBox="0 0 24 24"><circle cx="10.5" cy="10.5" r="6.5"/><path d="m16 16 5 5M8 10.5l1.5 1.5 3-3"/></svg></div><div class="journey-body"><div class="journey-top"><span class="journey-index">02 / SELECTION</span><strong>We compare options and check compatibility</strong></div><p>We find devices, compare their features and check how they fit your existing system.</p></div></div>
<div class="journey-item"><div aria-hidden="true" class="journey-marker"><svg fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" viewBox="0 0 24 24"><path d="M4 7h16M4 17h16"/><circle cx="9" cy="7" fill="#1c1c1c" r="3"/><circle cx="15" cy="17" fill="#1c1c1c" r="3"/></svg></div><div class="journey-body"><div class="journey-top"><span class="journey-index">03 / SETUP</span><strong>We can set it up if you like</strong></div><p>If needed, we connect and configure the devices in software. On-site work follows IT support pricing.</p></div></div>
</div>
<div class="notice"><svg aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path d="M12 3 2 21h20L12 3Z"/><path d="M12 9v5m0 3v1"/></svg><p><strong>230 V and physical installation.</strong> We can advise on compatible smart devices that run on 230 V. We do not connect mains power, change wiring or carry out other electrical work. Use a qualified electrician for that work. Physical installation is generally handled by you or a specialist.</p></div></div><div aria-labelledby="tab-it" class="focus-panel" hidden="" id="panel-it" role="tabpanel" tabindex="0"><div class="panel-intro"><span class="section-num">03 / IT SUPPORT</span><div role="heading" aria-level="2">IT support</div><p>We help troubleshoot technical issues and set up software and devices. IT support is available by arrangement.</p></div><div class="extra-services"><div class="rate extra-rate"><div class="rate-top"><span class="rate-label">IT support</span></div><p>Troubleshooting minor technical issues and setting up software and devices, by arrangement.</p><div class="price">€18.73 <small>/ hour</small></div></div></div></div><div aria-labelledby="tab-extra" class="focus-panel" hidden="" id="panel-extra" role="tabpanel" tabindex="0"><div class="panel-intro"><span class="section-num">04 / ADDITIONAL SERVICES</span><div role="heading" aria-level="2">Additional services</div><p>Set up Workspace or unlock premium content and features with Connect Premium.</p></div>
<div class="extra-services"><div class="rate extra-rate"><div class="rate-top"><span class="rate-label">Workspace setup</span></div><p>Get your existing Workspace ready to use: initial setup and user onboarding. New modules and features are covered under development services.</p><div class="extra-rate-footer">IT support hourly rate or an agreed price</div></div><div class="rate featured extra-rate connect-premium"><div class="rate-top"><span class="rate-label">Connect Premium</span></div><p>Access premium content and features in Workspace Core.</p><dl class="connect-prices"><div><dt>Billed monthly</dt><dd>€5 <small>/ day</small></dd></div><div><dt>One-time purchase</dt><dd>€10 <small>/ day</small></dd></div></dl><p class="connect-saving">50% less per day than a one-time purchase.</p></div></div>
</div></div></section>
<section aria-labelledby="quote-title" class="section quote">
<span class="eyebrow">LET’S TALK ABOUT YOUR PROJECT</span><h2 id="quote-title" class="quote-title">Have an idea?<br/>Let’s find a solution.</h2>
<p>Tell us what you need, what you’re trying to achieve or what’s getting in the way. We’ll put together a quote based on the scope and complexity of the work.</p>
<a class="button" href="mailto:mail@oux.ee?subject=Quote%20request">Request a quote <span aria-hidden="true">↗</span></a>
</section>
<section aria-labelledby="account-title" class="legal account-section"><div class="account-copy"><h2 id="account-title">Your services in one place</h2><p>View your <strong>invoices, orders and active services</strong> in the customer portal at <a class="account-plain-link" href="https://iseteenindus.oux.ee/" rel="noopener noreferrer" target="_blank">iseteenindus.oux.ee</a>.</p></div></section><section aria-labelledby="terms-title" class="legal"><h2 id="terms-title">Terms and responsibility</h2><p>Before work begins, we agree on the scope, estimated cost and, where needed, the schedule. For larger or ongoing projects, we recommend a fixed-price quote.</p><ul><li>We tell you about any third-party costs, such as licences and subscriptions, before you order.</li><li>We carry out services with professional care and in accordance with Estonian law.</li><li>Deadlines, warranties and liability depend on the work and are set out in the quote or contract.</li><li>Orders are subject to our <a href="https://extaas.com/@/legal-documents/terms-of-sale">terms of sale</a>.</li></ul><details class="other-services"><summary><strong>Device installation and website maintenance</strong><span class="toggle" aria-hidden="true">+</span></summary><div class="details-body"><div role="heading" aria-level="3">General device installation · €24.35/hour</div><p>Agreed physical installation, connection and basic setup. This excludes drilling, structural changes and work on mains electricity. Smart home selection and setup follow the rates in the Smart home tab.</p><div role="heading" aria-level="3">Monthly website maintenance · approximately €100/month</div><p>The final price depends on the platform and agreed workload. CMS maintenance is available by agreement after a technical review. We only maintain custom web apps that we built from start to finish.</p></div></details></section>
<p class="footnote">This price list applies until it is updated. We’ll let you know about any price change before a new job or quote is confirmed.</p>
</div>
