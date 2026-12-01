<style>
.oux-info { color-scheme: dark; --gold: #f2c85a; --text: #f6f4ef; --muted: #b4b2ac; --panel: #1d1d1d; --line: #383838; }
.oux-info * { box-sizing: border-box; }
.oux-info { width: 100%; min-width: 0px; }
.oux-info :is(h1, h2, h3, p) { margin-top: 0px; }
.oux-info a { color: inherit; }
.oux-info .eyebrow { display: inline-flex; align-items: center; gap: 9px; color: var(--gold); font-size: 11px; font-weight: 800; letter-spacing: 0.15em; text-transform: uppercase; }
.oux-info .eyebrow::before { content: ""; width: 20px; height: 1px; background: currentcolor; }
.oux-info .hero { position: relative; isolation: isolate; overflow: hidden; padding: 31px; border: 1px solid rgb(66, 64, 56); border-radius: 14px; background: radial-gradient(at 100% 0%, rgba(242, 200, 90, 0.1), transparent 56%), linear-gradient(135deg, rgb(34, 33, 29), rgb(23, 23, 23) 70%); }
.oux-info .hero::after { content: "X"; position: absolute; z-index: -1; right: -8px; top: -58px; font-size: 235px; font-weight: 900; line-height: 1; color: rgba(242, 200, 90, 0.043); pointer-events: none; }
.oux-info .hero h1 { margin: 17px 0px 10px; font-size: clamp(34px, 7vw, 54px); font-weight: 780; letter-spacing: -0.065em; line-height: 1.08; }
.oux-info .hero h1 span { color: var(--gold); }
.oux-info .hero p { max-width: 475px; margin: 0px; color: rgb(209, 206, 197); font-size: 14px; line-height: 1.7; }
.oux-info .hero-meta { display: flex; flex-wrap: wrap; gap: 9px; margin-top: 23px; }
.oux-info .hero-meta span { border: 1px solid rgb(74, 70, 60); color: rgb(221, 212, 191); background: rgb(41, 39, 31); border-radius: 100px; padding: 5px 11px; font-size: 11px; font-weight: 650; }
.oux-info .section { margin-top: 33px; }
.oux-info .section-label { display: block; margin-bottom: 5px; color: var(--gold); font-size: 11px; letter-spacing: 0.11em; font-weight: 800; }
.oux-info h2 { margin: 0px 0px 9px; font-size: 23px; letter-spacing: -0.04em; line-height: 1.25; }
.oux-info .section-description { margin: 0px 0px 16px; color: var(--muted); font-size: 13px; }
.oux-info .contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
.oux-info .contact-card { display: flex; min-width: 0px; flex-direction: column; gap: 12px; padding: 19px; background: var(--panel); border: 1px solid var(--line); border-radius: 12px; }
.oux-info .contact-card.primary { background: linear-gradient(150deg, rgb(48, 42, 29), rgb(29, 29, 29) 78%); border-color: rgb(116, 96, 57); }
.oux-info .card-icon { width: 36px; height: 36px; display: grid; place-items: center; border-radius: 9px; border: 1px solid rgb(99, 83, 50); color: var(--gold); background: rgb(48, 41, 28); }
.oux-info .card-icon svg { width: 19px; height: 19px; fill: none; stroke: currentcolor; stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }
.oux-info .contact-card small { display: block; color: var(--muted); font-size: 11px; }
.oux-info .contact-card strong { font-size: 17px; letter-spacing: -0.03em; overflow-wrap: anywhere; }
.oux-info .contact-card .card-copy { color: var(--muted); font-size: 12px; margin: 0px; }
.oux-info .card-link { display: flex; align-items: center; gap: 8px; width: fit-content; max-width: 100%; margin-top: auto; padding-top: 4px; text-decoration: underline; text-underline-offset: 4px; font-size: 12px; font-weight: 750; color: rgb(240, 211, 133) !important; }
.oux-info .card-link svg { width: 14px; height: 14px; fill: none; stroke: currentcolor; stroke-width: 2; }
.oux-info .details-row { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
.oux-info .detail { border: 1px solid var(--line); border-radius: 10px; padding: 14px 17px; background: rgb(27, 27, 27); }
.oux-info .detail small { display: block; color: var(--muted); font-size: 11px; margin-bottom: 4px; }
.oux-info .detail strong { font-size: 13px; font-weight: 700; }
.oux-info .bank-panel { display: grid; gap: 12px; padding: 19px; border: 1px solid rgb(83, 71, 47); border-radius: 12px; background: linear-gradient(120deg, rgb(36, 33, 25), rgb(27, 27, 27) 74%); }
.oux-info .bank-head { display: flex; align-items: center; justify-content: space-between; gap: 10px; padding-bottom: 12px; border-bottom: 1px solid rgb(66, 60, 48); }
.oux-info .bank-head strong { font-size: 15px; }
.oux-info .bank-row { display: flex; align-items: center; justify-content: space-between; gap: 12px; min-width: 0px; }
.oux-info .bank-row small { display: block; margin-bottom: 2px; color: var(--muted); font-size: 11px; }
.oux-info .bank-row strong { font-size: clamp(13px, 3vw, 17px); letter-spacing: 0.015em; overflow-wrap: anywhere; font-variant-numeric: tabular-nums; }
.oux-info .bank-separator { height: 1px; background: rgb(56, 53, 45); }
.oux-info .footer-note { margin-top: 28px; padding-top: 19px; border-top: 1px solid var(--line); }
.oux-info .footer-note h2 { font-size: 17px; letter-spacing: normal; }
.oux-info .footer-note p { font-size: 12px; color: var(--muted); margin: 0px; line-height: 1.7; }
.oux-info .footer-note a { color: var(--muted); text-decoration: underline; text-underline-offset: 3px; }
.oux-info a:focus-visible { outline: 3px solid var(--gold); outline-offset: 4px; border-radius: 3px; }
@container oux-info (max-width: 540px) {
.oux-info .hero { padding: 23px 19px; }
.oux-info .contact-grid, .oux-info .details-row { grid-template-columns: 1fr; }
.oux-info .bank-row { align-items: flex-start; }
}
@media (prefers-reduced-motion: no-preference) {
.oux-info .contact-card { transition: border-color 0.18s, transform 0.18s; }
.oux-info .contact-card:hover { border-color: rgb(117, 98, 57); }
}
article:has(> .oux-info) { min-width: 0; max-width: 100%; }
.oux-info { container: oux-info / inline-size; display: block; min-width: 0; width: 100%; max-width: 100%; font: 15px/1.6 Inter, ui-sans-serif, system-ui, sans-serif; color: var(--text); white-space: normal; overflow-wrap: anywhere; }
.oux-info, .oux-info *, .oux-info *::before, .oux-info *::after { box-sizing: border-box; }
.oux-info :is(header,section,div,p,h1,h2,h3,ul,li,small,span,a,button,summary) { white-space: normal; }
.oux-info :is(h1,h2,h3) { font-family: inherit; color: var(--text); }
.oux-info .hero h1 { font-size: clamp(29px, 8cqi, 54px); }
.oux-info .hero { min-width: 0; }
.oux-info .contact-grid, .oux-info .details-row { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.oux-info .info-prices { margin-top: 14px; }
@container oux-info (max-width: 540px) { .oux-info .contact-grid, .oux-info .details-row { grid-template-columns: minmax(0, 1fr); } }
</style>

<div class="oux-info" aria-labelledby="contact-title">
  <header class="hero">
    <span class="eyebrow">Osaühing X / Kontakt</span>
    <h1 id="contact-title">Hea idee algab<br/><span>vestlusest.</span></h1>
    <p>Räägi oma ideest, töövoost või tehnilisest probleemist. Aitame leida praktilise lahenduse ning lepime koos kokku järgmised sammud.</p>
    <div class="hero-meta"><span>Veeb ja tarkvara</span><span>Tehnilised lahendused</span></div>
  <a class="card-link info-prices" href="/et/price-list">Vaata hinnakirja</a></header>
  <section class="section" aria-labelledby="contact-info-title">
    <span class="section-label">01 / VÕTA ÜHENDUST</span>
    <h2 id="contact-info-title">Kontaktandmed</h2>
    <p class="section-description">Kirjuta või helista, kumb sulle paremini sobib.</p>
    <div class="contact-grid">
      <div class="contact-card primary">
        <div class="card-icon"><svg viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m3 7 9 6 9-6"/></svg></div>
        <div><small>E-POST</small><strong>mail@oux.ee</strong></div>
        <p class="card-copy">Kirjelda oma vajadust või saada meile päring.</p>
        <a class="card-link" href="mailto:mail@oux.ee">Kirjuta meile <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5 12h14m-6-6 6 6-6 6"/></svg></a>
      </div>
      <div class="contact-card">
        <div class="card-icon"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M22 16.9v3a2 2 0 0 1-2.2 2A19.8 19.8 0 0 1 2.1 4.2 2 2 0 0 1 4.1 2h3a2 2 0 0 1 2 1.7l.5 3a2 2 0 0 1-.6 1.7L7 10a16 16 0 0 0 7 7l1.6-2a2 2 0 0 1 1.7-.6l3 .5a2 2 0 0 1 1.7 2Z"/></svg></div>
        <div><small>TELEFON</small><strong>+372 510 7862</strong></div>
        <p class="card-copy">Sobib kiiremate küsimuste ja esialgse arutelu jaoks.</p>
        <a class="card-link" href="tel:+3725107862">Helista meile <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5 12h14m-6-6 6 6-6 6"/></svg></a>
      </div>
    </div>
  </section>
  <section class="section" aria-labelledby="company-title">
    <span class="section-label">02 / ETTEVÕTE</span>
    <h2 id="company-title">Ettevõtte andmed</h2>
    <p class="section-description">Ametlikud andmed arveldamiseks ja dokumentide koostamiseks.</p>
    <div class="details-row">
      <div class="detail"><small>ETTEVÕTTE NIMI</small><strong>Osaühing X</strong></div>
      <div class="detail"><small>REGISTRIKOOD</small><strong>17396663</strong></div>
    </div>
  </section>
  <section class="section" aria-labelledby="bank-title">
    <span class="section-label">03 / ARVELDAMINE</span>
    <h2 id="bank-title">Pangaandmed</h2>
    <p class="section-description">Rekvisiidid ülekannete tegemiseks ja maksekorralduse täitmiseks.</p>
    <div class="bank-panel">
      <div class="bank-head"><strong>Coop Pank AS</strong></div>
      <div class="bank-row">
        <div><small>SAAJA</small><strong>Osaühing X</strong></div>
      </div>
      <div class="bank-separator"></div>
      <div class="bank-row">
        <div><small>IBAN / KONTO NUMBER</small><strong>EE38 4204 2786 4176 0003</strong></div>
      </div>
      <div class="bank-separator"></div>
      <div class="bank-row">
        <div><small>SWIFT / BIC</small><strong>EKRDEE22</strong></div>
      </div>
    </div>
  </section>
  <section class="footer-note" aria-labelledby="self-title">
    <h2 id="self-title">Oled juba meie klient?</h2>
    <p>Oma arveid, tellimusi ja kasutatavaid teenuseid saad vaadata <a href="https://iseteenindus.oux.ee/">iseteenindus.oux.ee</a> kliendikeskkonnas, kus on kogu teenustega seotud teave ühes kohas.</p>
  </section>
</div>
