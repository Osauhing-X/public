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
<span class="eyebrow">Osaühing X / Teenused</span>
<h1 id="pricing-title">Läbipaistev hind.<br/><span>Tugev tulemus.</span></h1>
<p>Vali sobiv teenusevaldkond: arendus, tark kodu, IT-tugi või lisateenused. Oma arved, teenused ja tellimused leiad OUX-i iseteenindusest.</p>
<div class="hero-meta"><span>Arendus ja tarkvara</span><span>Hinnad eurodes (€)</span></div>
</header>
<section aria-labelledby="focus-title" class="section switcher"><span class="section-num">TEENUSED JA HINNAD</span><h2 id="focus-title">Vali teenusevaldkond</h2><p class="section-description">Hinnad, kirjeldused ja teenuse tingimused on koondatud nelja vahelehe alla.</p><div class="focus-tabs"><div aria-label="Hinnakirja teenusevaldkonnad" class="focus-tablist" role="tablist" onclick="const tab=event.target.closest('button[role=tab]');if(!tab||!this.contains(tab))return;const page=this.closest('.oux-pricing');for(const candidate of this.querySelectorAll('button[role=tab]')){const active=candidate===tab;candidate.setAttribute('aria-selected',String(active));candidate.tabIndex=active?0:-1;page.querySelector('#'+candidate.getAttribute('aria-controls')).hidden=!active;}" onkeydown="const tabs=Array.from(this.querySelectorAll('button[role=tab]'));const i=tabs.indexOf(event.target);if(i&lt;0)return;const next={ArrowRight:(i+1)%tabs.length,ArrowLeft:(i+tabs.length-1)%tabs.length,Home:0,End:tabs.length-1}[event.key];if(next===undefined)return;event.preventDefault();tabs[next].click();tabs[next].focus();"><button aria-controls="panel-code" aria-selected="true" class="focus-tab" id="tab-code" role="tab" tabindex="0" type="button"><svg aria-hidden="true" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" viewBox="0 0 24 24"><path d="m8 8-4 4 4 4m8-8 4 4-4 4M14 4l-4 16"/></svg><span>Arendus</span></button><button aria-controls="panel-home" aria-selected="false" class="focus-tab" id="tab-home" role="tab" tabindex="-1" type="button"><svg aria-hidden="true" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" viewBox="0 0 24 24"><path d="m3 10 9-7 9 7v10a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1z"/><path d="M9 21v-7h6v7"/></svg><span>Tark kodu</span></button><button aria-controls="panel-it" aria-selected="false" class="focus-tab" id="tab-it" role="tab" tabindex="-1" type="button"><svg aria-hidden="true" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" viewBox="0 0 24 24"><rect height="13" rx="2" width="18" x="3" y="4"/><path d="M8 21h8m-4-4v4m-5-9 3-3 2 2 4-4"/></svg><span>IT-tugi</span></button><button aria-controls="panel-extra" aria-selected="false" class="focus-tab" id="tab-extra" role="tab" tabindex="-1" type="button"><svg aria-hidden="true" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" viewBox="0 0 24 24"><path d="M12 3v18M3 12h18"/><circle cx="12" cy="12" r="9"/></svg><span>Lisateenused</span></button></div><div aria-labelledby="tab-code" class="focus-panel" id="panel-code" role="tabpanel" tabindex="0"><div class="panel-intro"><span class="section-num">01 / ARENDUS</span><div role="heading" aria-level="2">Lahendus sinu töövoole</div><p>Veebiarendus, kohandatud tarkvara ning töövoogude ja Workspace’i moodulite arendus.</p></div><section aria-labelledby="rates-title" class="section">
<div class="section-heading"><div><div id="rates-title" role="heading" aria-level="2">Arendusteenuste tunnihinnad</div><p class="section-description">Hinnad kehtivad ühe töötunni kohta.</p></div></div>
<div class="rates">
<div class="rate featured"><div class="rate-top"><span class="rate-label">Veebiarendus</span><span class="tag">Põhiteenus</span></div><p>Svelte / SvelteKit rakendused, veebilehed ja kasutajaliidesed.</p><div class="price">28,10 € <small>/ tund</small></div></div>
<div class="rate"><div class="rate-top"><span class="rate-label">Kohandatud tarkvaralahendused</span></div><p>Eritarkvara, töövoogude automatiseerimine, API-liidestused ning Workspace’i moodulite ja funktsioonide arendus.</p><div class="price">37,46 € <small>/ tund</small></div></div>
<div class="rate"><div class="rate-top"><span class="rate-label">CMS-arendus ja hooldus</span></div><p>WordPressi arendus, uuendused, parandused ja haldus.</p><div class="price">18,73 € <small>/ tund</small></div></div>
</div>
<div class="notice"><svg aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M12 10v6m0-9v1"/></svg><p><strong>Hinnastamise põhimõte.</strong> Tööde maht ja lõplik maksumus lepitakse kokku enne töö alustamist. Väiksemate paranduste korral lähtume sobivast teenuse tunnihinnast.</p></div>
</section><section aria-labelledby="care-title" class="section">
<div id="care-title" role="heading" aria-level="2">Rätsep-jätkuarendus</div>
<p class="section-description">Jätkuarendust pakume üksnes Osaühing X-i poolt algusest lõpuni loodud rätsep-tarkvaralahendustele. Teiste arendajate loodud rätsepprojektide jätkuarendust me ei paku.</p>
<div class="notice"><svg aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M12 10v6m0-9v1"/></svg><p><strong>Rätsep-jätkuarenduse hinnastamine. </strong>Meie poolt algusest lõpuni arendatud rätseplahenduste uusi funktsioone ja täiendusi teostame tunnihinna või eelnevalt kokkulepitud summa alusel. Töö ulatus ja maksumus lepitakse kokku enne arenduse alustamist.</p></div>
</section></div><div aria-labelledby="tab-home" class="focus-panel" hidden="" id="panel-home" role="tabpanel" tabindex="0"><div class="panel-intro"><span class="section-num">02 / TARK KODU</span><div role="heading" aria-level="2">Tehnikaga targem kodu</div><p>Kirjelda soovitud funktsionaalsust, lahendatavat probleemi ja eelarvet. Leiame seadmed, mis sobivad sinu vajaduse ning olemasoleva süsteemiga.</p></div>
<div class="rates smart-rates">
<div class="rate featured"><div class="rate-top"><span class="rate-label">Seadmete ja lahenduse valik</span></div><p>Analüüsime sinu soovi ja eelarvet, otsime sobivaid nutikodu seadmeid, võrdleme otstarvet ja funktsioone ning kontrollime ühilduvust olemasoleva lahendusega.</p><div class="price"><small>IT-toe tunnihind või kokkuleppehind</small></div></div>
<div class="rate"><div class="rate-top"><span class="rate-label">Kohapealne seadistamine</span></div><p>Seadmete tarkvaraline ühendamine, juhtimise seadistamine, automatiseerimine ja toimivuse kontroll kokkulepitud ulatuses.</p><div class="price"><small>IT-toe tunnihind või kokkuleppehind</small></div></div>
</div>
<div aria-label="Nutikodu lahenduse kolm etappi" class="smart-journey">
<div class="journey-item"><div aria-hidden="true" class="journey-marker"><svg fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" viewBox="0 0 24 24"><path d="M12 20h9M12 4h9M3 6l2 2 4-4M3 18l2 2 4-4M12 12h9"/></svg></div><div class="journey-body"><div class="journey-top"><span class="journey-index">01 / SOOV</span><strong>Räägi oma eesmärgist</strong></div><p>Selgitame välja vajaliku funktsionaalsuse, lahendatava probleemi ja sinu eelarve.</p></div></div>
<div class="journey-item"><div aria-hidden="true" class="journey-marker"><svg fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" viewBox="0 0 24 24"><circle cx="10.5" cy="10.5" r="6.5"/><path d="m16 16 5 5M8 10.5l1.5 1.5 3-3"/></svg></div><div class="journey-body"><div class="journey-top"><span class="journey-index">02 / VALIK</span><strong>Võrdleme ja kontrollime</strong></div><p>Otsime seadmed, võrdleme võimalusi ja kontrollime sobivust olemasoleva süsteemiga.</p></div></div>
<div class="journey-item"><div aria-hidden="true" class="journey-marker"><svg fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" viewBox="0 0 24 24"><path d="M4 7h16M4 17h16"/><circle cx="9" cy="7" fill="#1c1c1c" r="3"/><circle cx="15" cy="17" fill="#1c1c1c" r="3"/></svg></div><div class="journey-body"><div class="journey-top"><span class="journey-index">03 / KASUTUSELEVÕTT</span><strong>Seadistame soovi korral</strong></div><p>Vajaduse korral ühendame ja seadistame seadmed tarkvaraliselt. Kohapealsed tööd IT-toe hinnastuse alusel.</p></div></div>
</div>
<div class="notice"><svg aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path d="M12 3 2 21h20L12 3Z"/><path d="M12 9v5m0 3v1"/></svg><p><strong>230 V ja füüsiline paigaldus.</strong> Aitame ka 230 V toitel töötavate nutiseadmete sobivust hinnata, kuid elektriühendusi, juhtmestiku muutmist ega muid elektritöid me ei teosta. Sellised tööd peab tegema vastava pädevusega elektrik. Seadmete füüsiline paigaldus jääb üldjuhul kliendile või spetsialistile.</p></div></div><div aria-labelledby="tab-it" class="focus-panel" hidden="" id="panel-it" role="tabpanel" tabindex="0"><div class="panel-intro"><span class="section-num">03 / IT-TUGI</span><div role="heading" aria-level="2">IT-tugi</div><p>Aitame tehniliste probleemide, tarkvara ja seadmete seadistamisega. IT-tugi on saadaval kokkuleppel.</p></div><div class="extra-services"><div class="rate extra-rate"><div class="rate-top"><span class="rate-label">IT-tugi</span></div><p>Väiksemate tehniliste probleemide diagnoosimine ja lahendamine, tarkvara ning seadmete seadistamine. Teenus kokkuleppel.</p><div class="price">18,73 € <small>/ tund</small></div></div></div></div><div aria-labelledby="tab-extra" class="focus-panel" hidden="" id="panel-extra" role="tabpanel" tabindex="0"><div class="panel-intro"><span class="section-num">04 / LISATEENUSED</span><div role="heading" aria-level="2">Täiendavad teenused</div><p>Seadista Workspace või ava Connect Premiumiga ligipääs tasulisele sisule ja funktsioonidele.</p></div>
<div class="extra-services"><div class="rate extra-rate"><div class="rate-top"><span class="rate-label">Workspace’i seadistamine</span></div><p>Olemasoleva Workspace’i kasutuselevõtt, algseadistus ja kasutajate tööks ettevalmistamine. Uute moodulite ja funktsioonide arendus kuulub arendusteenuste alla.</p><div class="extra-rate-footer">IT-toe tunnihind või kokkuleppel</div></div><div class="rate featured extra-rate connect-premium"><div class="rate-top"><span class="rate-label">Connect Premium</span></div><p>Ligipääs Workspace Core’i tasulisele sisule ja funktsioonidele.</p><dl class="connect-prices"><div><dt>Kuutellimus</dt><dd>5 € <small>/ päev</small></dd></div><div><dt>Ühekordne ost</dt><dd>10 € <small>/ päev</small></dd></div></dl><p class="connect-saving">50% soodsam päevahind võrreldes ühekordse ostuga.</p></div></div>
</div></div></section>
<section aria-labelledby="quote-title" class="section quote">
<span class="eyebrow">Räägime sinu projektist</span><h2 id="quote-title" class="quote-title">Sul on idee?<br/>Leiame sellele lahenduse.</h2>
<p>Kirjelda oma soovi, eesmärki või olemasolevat probleemi. Koostame personaalse hinnapakkumise, arvestades töö tegelikku mahtu ja keerukust.</p>
<a class="button" href="mailto:mail@oux.ee?subject=Hinnapakkumise%20p%C3%A4ring">Küsi hinnapakkumist <span aria-hidden="true">↗</span></a>
</section>
<section aria-labelledby="account-title" class="legal account-section"><div class="account-copy"><h2 id="account-title">Sinu teenused ühes kohas</h2><p>Oma <strong>arveid, tellimusi ja kasutatavaid teenuseid</strong> saad vaadata <a class="account-plain-link" href="https://iseteenindus.oux.ee/" rel="noopener noreferrer" target="_blank">iseteenindus.oux.ee</a> kliendikeskkonnas, kus on kogu sinu teenustega seotud teave mugavalt ühes kohas.</p></div></section><section aria-labelledby="terms-title" class="legal"><h2 id="terms-title">Tingimused ja vastutus</h2><p>Enne tööde alustamist lepime kokku töö sisu, eeldatava maksumuse ning vajadusel ajakava. Mahukamate või püsivate projektide puhul soovitame fikseeritud pakkumist.</p><ul><li>Võimalikest kolmanda osapoole kuludest (nt litsentsid ja tellimused) teavitame enne tellimist.</li><li>Teenuseid osutatakse professionaalse hoolsusega ja vastavalt Eesti õigusaktidele.</li><li>Võimalikud tähtajad, garantii ja vastutuse ulatus sõltuvad konkreetsest tööst ning lepitakse kokku pakkumises või lepingus.</li><li>Teenuse tellimisel kehtivad meie <a href="https://extaas.com/@/legal-documents/terms-of-sale">müügitingimused</a>.</li></ul><details class="other-services"><summary><strong>Seadmete paigaldus ja veebilehe hooldus</strong><span class="toggle" aria-hidden="true">+</span></summary><div class="details-body"><div role="heading" aria-level="3">Seadmete üldpaigaldus · 24,35 €/tund</div><p>Kokkulepitud füüsiline paigaldus, ühendamine ja põhiseadistus. Hind ei hõlma puurimist, ehitustöid ega elektritöid. Nutikodu seadmete valikule ja seadistamisele kehtib targa kodu vahelehel toodud hind.</p><div role="heading" aria-level="3">Veebilehe kuuhooldus · ligikaudu 100 €/kuus</div><p>Lõplik hind sõltub platvormist ja kokkulepitud töömahust. CMS-lahendusi hooldame kokkuleppel pärast tehnilist ülevaatust. Rätseplahendusi hooldame ainult siis, kui oleme need algusest lõpuni ise loonud.</p></div></details></section>
<p class="footnote">Hinnakiri kehtib kuni selle uuendamiseni. Jätame endale õiguse hindu muuta, teavitades sellest enne uue töö või pakkumise kinnitamist.</p>
</div>
