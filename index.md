---
title: "The Roll of Arms"
---
<link rel="icon" type="image/png" href="{{ site.baseurl }}/assets/arms/mcatee-painting.png">

<style>
  @font-face { font-family: "Tobacco Serif"; src: url('{{ site.baseurl }}/assets/fonts/TobaccoSerif-Regular-0.5.otf') format('opentype'); font-weight: 400; font-style: normal; font-display: swap; }
  @font-face { font-family: "Tobacco Serif"; src: url('{{ site.baseurl }}/assets/fonts/TobaccoSerif-Italic-0.5.otf') format('opentype'); font-weight: 400; font-style: italic; font-display: swap; }
  @font-face { font-family: "Tobacco Serif"; src: url('{{ site.baseurl }}/assets/fonts/TobaccoSerif-Bold-0.5.otf') format('opentype'); font-weight: 700; font-style: normal; font-display: swap; }
  @font-face { font-family: "Tobacco Serif"; src: url('{{ site.baseurl }}/assets/fonts/TobaccoSerif-BoldItalic-0.5.otf') format('opentype'); font-weight: 700; font-style: italic; font-display: swap; }
  body { font-family: "Tobacco Serif", Georgia, serif; font-size: 20px; max-width: 44em; margin: 2em auto; padding: 0 1em; line-height: 1.5; color: #1a1a1a; background: #f7f1e1; }
  .masthead { text-align: center; }
  .masthead h1 { font-size: 2em; font-weight: 600; letter-spacing: .12em; text-transform: uppercase; margin: 0; line-height: 1.2; text-align: center; }
  .masthead .spanish { text-transform: uppercase; letter-spacing: .32em; font-size: .72em; color: #6b6252; margin-top: .7em; }
  .masthead .registrum { font-style: italic; font-size: 1.18em; color: #9e1b1b; margin-top: .45em; }
  .rule { border: 0; border-top: 2px solid #8a6d2f; margin: 1.4em 0; }
  h2 { text-align: center; letter-spacing: .04em; font-weight: 600; }
  .entry { margin: 2.5em 0; }
  .entry img { display: block; margin: 0 auto; max-height: 340px; max-width: 100%; }
  .blazon { margin-top: 1em; }
  .label { font-variant: small-caps; letter-spacing: .06em; color: #8a6d2f; font-weight: 600; }
  .credit { font-size: .85em; color: #666; text-align: center; }
  .filters { text-align: center; margin: 1.5em 0 .5em; }
  .filters button { font-family: inherit; font-variant: small-caps; letter-spacing: .06em; font-size: 1em; color: #8a6d2f; background: none; border: 1px solid #8a6d2f; border-radius: 2em; padding: .25em 1em; margin: 0 .25em .4em; cursor: pointer; }
  .filters button:hover { background: #f3ecd9; }
  .filters button.active { background: #8a6d2f; color: #fff; }
  .img-toggle { font-family: inherit; font-variant: small-caps; letter-spacing: .06em; font-size: .95em; color: #8a6d2f; background: none; border: 1px solid #8a6d2f; border-radius: 2em; padding: .25em 1em; cursor: pointer; }
  .img-toggle:hover { background: #f3ecd9; }
  .toggle-wrap { text-align: center; margin-top: .4em; }
  .markdown-body .site-nav { border-top: 3px solid #9e1b1b; text-align: center; margin: 0 0 1.6em; padding: .55em 0 0; font-variant: small-caps; letter-spacing: .08em; font-size: .92em; }
  .markdown-body .site-nav a { color: #1a1a1a; text-decoration: none; margin: 0 .9em; padding-bottom: .18em; }
  .markdown-body .site-nav a:hover { color: #9e1b1b; }
  .markdown-body .site-nav .current { color: #9e1b1b; margin: 0 .9em; padding-bottom: .18em; border-bottom: 2px solid #9e1b1b; }
  .markdown-body > h1:first-child { display: none; }
  .markdown-body, .markdown-body h1, .markdown-body h2, .markdown-body h3, .markdown-body h4, .markdown-body h5, .markdown-body h6 { font-family: "Tobacco Serif", Georgia, serif; }
  .markdown-body img { background-color: transparent; }
</style>

<div style="position:absolute;top:0;left:0;right:0;z-index:10;background:#58111A;color:#DAA520;font-family:'Tobacco Serif',Georgia,'Times New Roman',serif;display:flex;justify-content:space-between;align-items:center;padding:7px 14px;font-size:13.5px;line-height:1.4"><a href="https://robertmcatee.net/" style="color:#DAA520;text-decoration:none;letter-spacing:.14em">ROBERT MᶜATEE</a><span><a href="https://robertmcatee.net/projects" style="color:#DAA520;text-decoration:none;margin-left:16px">Projects</a><a href="https://robertmcatee.net/log" style="color:#DAA520;text-decoration:none;margin-left:16px">The Log</a></span></div>
<nav class="site-nav" aria-label="Site">
  <span class="current" aria-current="page">The Roll</span>
  <a href="{{ site.baseurl }}/records.html">The Records</a>
  <a href="https://github.com/robertmcatee/armorial-record-format">Armorial Record Format</a>

</nav>

<div class="masthead">
  <h1>College of Arms of Bexar</h1>
  <div class="spanish">Colegio de Armas de Béxar</div>
  <div class="registrum">Registrum Armorum San Antonio de Béxar</div>
</div>

<hr class="rule">

<p>The Roll of Arms of Bexar County, Texas, records the arms borne by the governments, military commands, institutions, and persons of this county and its neighbouring country — each entered with its blazon and the authority for it. The College of Arms of Bexar keeps the Roll and admits no entry that is not documented; what is shown is the heraldic element alone, never a seal or a logo in its place.</p>

<div class="filters" role="group" aria-label="Filter the Roll">
  <button type="button" data-filter="all" class="active">All ({{ site.data.arms | size }})</button>
  <button type="button" data-filter="government">Government ({{ site.data.arms | where: "category", "government" | size }})</button>
  <button type="button" data-filter="military">Military ({{ site.data.arms | where: "category", "military" | size }})</button>
  <button type="button" data-filter="institutions">Institutions ({{ site.data.arms | where: "category", "institutions" | size }})</button>
  <button type="button" data-filter="ecclesiastical">Ecclesiastical ({{ site.data.arms | where: "category", "ecclesiastical" | size }})</button>
  <button type="button" data-filter="academic">Academic ({{ site.data.arms | where: "category", "academic" | size }})</button>
  <button type="button" data-filter="people">People ({{ site.data.arms | where: "category", "people" | size }})</button>
</div>

{% for arm in site.data.arms %}
<div class="entry" data-category="{{ arm.category }}">
  <h2>{{ arm.name }}</h2>
  {% if arm.image %}<img class="main-img" src="{{ arm.image | relative_url }}" alt="{{ arm.image_alt | default: 'Arms of ' | append: arm.name }}">{% endif %}
  {% if arm.image2 %}<img class="alt-img" src="{{ arm.image2 | relative_url }}" alt="{{ arm.image2_alt | default: arm.name }}" hidden>{% endif %}
  {% if arm.image_credit %}<p class="credit main-credit">{{ arm.image_credit }}</p>{% endif %}
  {% if arm.image2_credit %}<p class="credit alt-credit" hidden>{{ arm.image2_credit }}</p>{% endif %}
  {% if arm.image2 %}<p class="toggle-wrap"><button type="button" class="img-toggle">See the bearer's own device</button></p>{% endif %}
  {% if arm.blazon %}<p class="blazon"><span class="label">Blazon</span> — {{ arm.blazon }}</p>{% endif %}
  {% if arm.crest %}<p><span class="label">Crest</span> — {{ arm.crest }}</p>{% endif %}
  {% if arm.motto %}<p><span class="label">Motto</span> — {{ arm.motto }}</p>{% endif %}
  <p>{{ arm.notes }}</p>
  {% if arm.website %}<p><span class="label">Website</span> — <a href="{{ arm.website }}">{{ arm.website | remove: "https://" | remove: "http://" }}</a></p>{% endif %}
  <hr class="rule">
</div>
{% endfor %}

<p class="credit">A note on reading the Roll. Heraldry is a written system before it is a pictured one: the blazon, the short formal description given with each entry, is the coat of arms itself, and the painting is one rendering of those words. Another artist working from the same words would paint it differently, and be no less correct. Where a painting and its blazon differ, the blazon governs.</p>

<script>
  (function () {
    var buttons = document.querySelectorAll('.filters button');
    var entries = document.querySelectorAll('.entry');
    buttons.forEach(function (btn) {
      btn.addEventListener('click', function () {
        buttons.forEach(function (b) { b.classList.remove('active'); });
        btn.classList.add('active');
        var f = btn.getAttribute('data-filter');
        entries.forEach(function (e) {
          e.style.display = (f === 'all' || e.getAttribute('data-category') === f) ? '' : 'none';
        });
      });
    });
  })();
</script>
<script>
  (function () {
    document.querySelectorAll('.img-toggle').forEach(function (btn) {
      btn.addEventListener('click', function () {
        var entry = btn.closest('.entry');
        var mainImg = entry.querySelector('.main-img');
        var altImg = entry.querySelector('.alt-img');
        var mainCredit = entry.querySelector('.main-credit');
        var altCredit = entry.querySelector('.alt-credit');
        var showingAlt = !altImg.hidden;
        altImg.hidden = showingAlt;
        mainImg.hidden = !showingAlt;
        if (altCredit) { altCredit.hidden = showingAlt; }
        if (mainCredit) { mainCredit.hidden = !showingAlt; }
        btn.textContent = showingAlt ? "See the bearer's own device" : "See the College's emblazonment";
      });
    });
  })();
</script>

<footer style="border-top:1.5px solid #c9ba98;margin-top:44px;padding:18px 2px 8px;font-family:'Tobacco Serif',Georgia,'Times New Roman',serif;color:#33241a;font-size:13.5px;line-height:1.45"><div style="display:flex;flex-wrap:wrap;gap:12px 28px"><div style="min-width:118px"><p style="font-size:11px;letter-spacing:.16em;color:#7a6a55;margin:0 0 5px;border-bottom:1px solid #c9ba98;padding-bottom:3px">THE RECORD</p><a href="https://robertmcatee.net/tobacco/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Tobacco Serif</a><a href="https://robertmcatee.net/biblia/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Biblia</a><a href="https://robertmcatee.net/bexarcollegeofarms/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">The Roll of Arms</a><a href="https://robertmcatee.net/bexarcollegeofarms/records.html" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Armorial Record Format</a><a href="https://robertmcatee.net/catechismus/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Catechismus</a><a href="https://robertmcatee.net/super-flumina/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Super Flumina</a><a href="https://www.tartanregister.gov.uk/tartanDetails?ref=12817" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">The MᶜAtee Tartan</a><a href="https://robertmcatee.net/style/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">The House Style</a></div><div style="min-width:118px"><p style="font-size:11px;letter-spacing:.16em;color:#7a6a55;margin:0 0 5px;border-bottom:1px solid #c9ba98;padding-bottom:3px">THE WORKSHOP</p><a href="https://robertmcatee.net/shellbeacon/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">ShellBeacon · KJ5GBY</a><a href="https://robertmcatee.net/saigo/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Saigo</a><a href="https://github.com/robertmcatee/guile-web-server-example" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">The Guile Servers</a></div><div style="min-width:118px"><p style="font-size:11px;letter-spacing:.16em;color:#7a6a55;margin:0 0 5px;border-bottom:1px solid #c9ba98;padding-bottom:3px">CIVIC TOOLS</p><a href="https://robertmcatee.net/funding/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Is the Government Funded?</a><a href="https://robertmcatee.net/pacemaker/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Pacemaker</a></div><div style="min-width:118px"><p style="font-size:11px;letter-spacing:.16em;color:#7a6a55;margin:0 0 5px;border-bottom:1px solid #c9ba98;padding-bottom:3px">GAMES</p><a href="https://robertmcatee.net/cozycats/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Cozy Cats</a><a href="https://robertmcatee.net/pieces-of-eight/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Pieces of Eight</a><a href="https://robertmcatee.net/dailyoverworld/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Daily Overworld</a><a href="https://robertmcatee.net/the-tally/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">The Tally</a><a href="https://robertmcatee.net/loteria/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Lotería</a><a href="https://robertmcatee.net/tarot/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Tarot</a></div><div style="min-width:118px"><p style="font-size:11px;letter-spacing:.16em;color:#7a6a55;margin:0 0 5px;border-bottom:1px solid #c9ba98;padding-bottom:3px">THEIR OWN</p><a href="https://robertmcatee.net/kajukenbo-family-tree/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Kajukenbo Family Tree</a><a href="https://gembeandwatson.com" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Gembe &amp; Watson</a><a href="https://github.com/robertmcatee/vccc-2026-ti-pc-scheme" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Nativity in the Christmas Block</a></div></div><p style="margin:16px 0 4px;padding-top:10px;border-top:1px solid #c9ba98;text-align:center;color:#7a6a55">Robert McAtee · San Antonio, Texas · <a href="https://robertmcatee.net/" style="color:#33241a">robertmcatee.net</a></p></footer>
