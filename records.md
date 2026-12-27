---
title: "Armorial Records"
---
<link rel="icon" type="image/png" href="{{ site.baseurl }}/assets/arms/mcatee-painting.png">

<style>
  @font-face { font-family: "Tobacco Serif"; src: url('{{ site.baseurl }}/assets/fonts/TobaccoSerif-Regular-0.5.otf') format('opentype'); font-weight: 400; font-style: normal; font-display: swap; }
  @font-face { font-family: "Tobacco Serif"; src: url('{{ site.baseurl }}/assets/fonts/TobaccoSerif-Italic-0.5.otf') format('opentype'); font-weight: 400; font-style: italic; font-display: swap; }
  @font-face { font-family: "Tobacco Serif"; src: url('{{ site.baseurl }}/assets/fonts/TobaccoSerif-Bold-0.5.otf') format('opentype'); font-weight: 700; font-style: normal; font-display: swap; }
  @font-face { font-family: "Tobacco Serif"; src: url('{{ site.baseurl }}/assets/fonts/TobaccoSerif-BoldItalic-0.5.otf') format('opentype'); font-weight: 700; font-style: italic; font-display: swap; }
  body { font-family: "Tobacco Serif", Georgia, serif; font-size: 20px; max-width: 44em; margin: 2em auto; padding: 0 1em; line-height: 1.5; color: #1a1a1a; background: #f7f1e1; }
  .rec-title { text-align: center; font-weight: 600; letter-spacing: .04em; font-size: 1.9em; margin: 0 0 .2em; }
  .rec-sub { text-align: center; color: #6b6252; font-style: italic; margin: 0 0 1em; }
  .rec-back { text-align: center; margin-bottom: 1.6em; font-size: .9em; }
  a { color: #8a6d2f; }
  .rec-entry { border-top: 1px solid #d8d2c2; padding: 1.4em 0 .4em; }
  .rec-entry h2 { font-weight: 600; font-size: 1.35em; margin: 0 0 .2em; text-align: left; letter-spacing: 0; }
  .rec-status { color: #6b6252; font-style: italic; margin: 0 0 .7em; }
  .rec-blazon { font-size: 1.02em; line-height: 1.55; margin: 0 0 .8em; }
  .markdown-body .rec-dl-list { display: grid; grid-template-columns: 6.5em 1fr; gap: .2em .7em; margin: 0 0 .7em; font-size: .95em; }
  .markdown-body .rec-dl-list dt { color: #8a6d2f; font-variant: small-caps; letter-spacing: .04em; font-weight: 600; font-style: normal; margin: 0; padding: 0; }
  .markdown-body .rec-dl-list dd { margin: 0; padding: 0; }
  .rec-dl { font-size: .9em; }
  .rec-foot { border-top: 1px solid #d8d2c2; margin-top: 2em; padding-top: .9em; color: #6b6252; font-size: .9em; }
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
  <a href="{{ site.baseurl }}/">The Roll</a>
  <span class="current" aria-current="page">The Records</span>
  <a href="https://github.com/robertmcatee/armorial-record-format">Armorial Record Format</a>

</nav>

<h1 class="rec-title">Armorial Records</h1>
<p class="rec-sub">The Roll of Arms of Bexar County, kept as data</p>

<p>Every entry of the Roll is also kept as a structured record in the
<a href="https://github.com/robertmcatee/armorial-record-format">Armorial Record Format</a>:
the achievement as data, the blazon as its generated view, and a downloadable
record file for each bearer. One entry, the Isle&ntilde;o Founders of San Fernando
de B&eacute;xar, bears no arms and so has no record.</p>

{% assign slugs = "state-of-texas bexar-county san-antonio utsa archdiocese-of-san-antonio lyndon-b-johnson john-o-meusebach carl-of-solms-braunfels ernst-von-coreth garcia-siller boulette cepeda janak diocese-of-west-texas order-of-the-alamo holy-sepulchre texas-cavaliers 141st-infantry amedd-regiment aetc sixteenth-air-force 37th-training-wing 502d-air-base-wing san-antonio-german-club canary-islands-descendants los-bexarenos jose-eligio-sanchez tim-mcatee daniel-mcatee andrea-mcatee robert-mcatee" | split: " " %}
{% for slug in slugs %}
{% assign rec = site.data.records[slug] %}
{% if rec %}
<article class="rec-entry">
  <h2>{{ rec.armiger.name }}</h2>
  <p class="rec-status">Status. {{ rec.status | capitalize }}{% if rec.dates.assumed %}. Assumed {{ rec.dates.assumed }}{% endif %}{% if rec.dates.granted %}. Granted {{ rec.dates.granted }}{% endif %}</p>
  {% if rec.blazon %}<p class="rec-blazon">{{ rec.blazon }}</p>{% endif %}
  <dl class="rec-dl-list">
    {% assign f = rec.achievement.shield.field %}
    <dt>Field</dt>
    <dd>{{ f.division | capitalize }}{% if f.tinctures %}{% if f.division == "quarterly" and f.tinctures.size == 4 %} {{ f.tinctures[0] }} and {{ f.tinctures[1] }}{% else %} {{ f.tinctures | join: " and " }}{% endif %}{% elsif f.tincture %} {{ f.tincture }}{% endif %}{% if f.detail %} ({{ f.detail }}){% endif %}</dd>
    {% for c in rec.achievement.shield.charges %}
    <dt>{% if c.kind == "ordinary" %}Ordinary{% else %}Charge{% endif %}</dt>
    <dd>{% if c.position %}{{ c.position }}: {% endif %}{% if c.number and c.number > 1 %}{{ c.number }} &times; {% endif %}{{ c.name }}{% if c.attitude %} {{ c.attitude }}{% endif %}{% if c.tincture %} {{ c.tincture }}{% endif %}{% if c.pattern %} {{ c.pattern }}{% if c.tinctures %} {{ c.tinctures | join: " and " }}{% endif %}{% endif %}{% if c.arrangement %} ({{ c.arrangement }}){% endif %}{% if c.detail %} — {{ c.detail }}{% endif %}{% for sub in c.charges %}; bearing {{ sub.name }}{% if sub.tincture %} {{ sub.tincture }}{% endif %}{% if sub.detail %} ({{ sub.detail }}){% endif %}{% endfor %}</dd>
    {% endfor %}
    {% if rec.achievement.supporters %}
    <dt>Supporters</dt>
    <dd>{% for s in rec.achievement.supporters %}{% if s.side %}{{ s.side }}: {% endif %}{{ s.charge }}{% if s.attitude %} {{ s.attitude }}{% endif %}{% if s.tincture %} {{ s.tincture }}{% endif %}{% if s.detail %} ({{ s.detail }}){% endif %}{% unless forloop.last %}; {% endunless %}{% endfor %}</dd>
    {% endif %}
    {% if rec.achievement.external_ornaments %}
    <dt>Ornaments</dt>
    <dd>{{ rec.achievement.external_ornaments | join: "; " }}</dd>
    {% endif %}
    {% if rec.achievement.crest %}
    <dt>Crest</dt>
    <dd>{% if rec.achievement.crest.torse %}On a torse {{ rec.achievement.crest.torse | join: " and " }}: {% endif %}{% for e in rec.achievement.crest.elements %}{{ e.charge }}{% if e.number and e.number > 1 %} &times; {{ e.number }}{% endif %}{% if e.attitude %} {{ e.attitude }}{% endif %}{% if e.tincture %} {{ e.tincture }}{% endif %}{% if e.arrangement %} ({{ e.arrangement }}){% endif %}{% if e.detail %} — {{ e.detail }}{% endif %}{% if e.relation %}, {{ e.relation }}{% endif %}{% unless forloop.last %}; {% endunless %}{% endfor %}</dd>
    {% endif %}
    {% if rec.achievement.helm %}
    <dt>Helm</dt>
    <dd>{{ rec.achievement.helm.form }}{% if rec.achievement.helm.material %}, {{ rec.achievement.helm.material }}{% endif %}{% if rec.achievement.helm.orientation %}, {{ rec.achievement.helm.orientation }}{% endif %} ({{ rec.achievement.helm.basis }})</dd>
    {% endif %}
    {% if rec.achievement.mantling %}
    <dt>Mantling</dt>
    <dd>{{ rec.achievement.mantling.outside }} lined {{ rec.achievement.mantling.lining }}</dd>
    {% endif %}
    {% if rec.achievement.motto %}
    <dt>Motto</dt>
    <dd><i>{{ rec.achievement.motto.text }}</i>{% if rec.achievement.motto.translation %} — {{ rec.achievement.motto.translation }}{% endif %}</dd>
    {% endif %}
    {% if rec.registrations %}
    <dt>Registrations</dt>
    <dd>{% for r in rec.registrations %}{{ r.registry }}{% if r.reference %}, {{ r.reference }}{% endif %}{% if r.date %} ({{ r.date }}){% endif %}{% unless forloop.last %}; {% endunless %}{% endfor %}</dd>
    {% endif %}
    {% if rec.supersedes %}
    <dt>Supersedes</dt>
    <dd>{{ rec.supersedes.id }} — {{ rec.supersedes.change }}</dd>
    {% endif %}
    {% if rec.notes %}
    <dt>Notes</dt>
    <dd>{{ rec.notes }}</dd>
    {% endif %}
  </dl>
  <p class="rec-dl"><a href="{{ site.baseurl }}/records/{{ slug }}.arm.json">Download the record (.arm.json)</a></p>
</article>
{% endif %}
{% endfor %}

<p class="rec-foot">The Armorial Record Format is an open standard, CC BY 4.0:
<a href="https://github.com/robertmcatee/armorial-record-format">github.com/robertmcatee/armorial-record-format</a>.</p>

<footer style="border-top:1.5px solid #c9ba98;margin-top:44px;padding:18px 2px 8px;font-family:'Tobacco Serif',Georgia,'Times New Roman',serif;color:#33241a;font-size:13.5px;line-height:1.45"><div style="display:flex;flex-wrap:wrap;gap:12px 28px"><div style="min-width:118px"><p style="font-size:11px;letter-spacing:.16em;color:#7a6a55;margin:0 0 5px;border-bottom:1px solid #c9ba98;padding-bottom:3px">THE RECORD</p><a href="https://robertmcatee.net/tobacco/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Tobacco Serif</a><a href="https://robertmcatee.net/biblia/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Biblia</a><a href="https://robertmcatee.net/bexarcollegeofarms/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">The Roll of Arms</a><a href="https://robertmcatee.net/bexarcollegeofarms/records.html" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Armorial Record Format</a><a href="https://robertmcatee.net/catechismus/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Catechismus</a><a href="https://robertmcatee.net/super-flumina/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Super Flumina</a><a href="https://www.tartanregister.gov.uk/tartanDetails?ref=12817" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">The MᶜAtee Tartan</a><a href="https://robertmcatee.net/style/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">The House Style</a></div><div style="min-width:118px"><p style="font-size:11px;letter-spacing:.16em;color:#7a6a55;margin:0 0 5px;border-bottom:1px solid #c9ba98;padding-bottom:3px">THE WORKSHOP</p><a href="https://robertmcatee.net/shellbeacon/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">ShellBeacon · KJ5GBY</a><a href="https://robertmcatee.net/saigo/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Saigo</a><a href="https://github.com/robertmcatee/guile-web-server-example" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">The Guile Servers</a></div><div style="min-width:118px"><p style="font-size:11px;letter-spacing:.16em;color:#7a6a55;margin:0 0 5px;border-bottom:1px solid #c9ba98;padding-bottom:3px">CIVIC TOOLS</p><a href="https://robertmcatee.net/funding/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Is the Government Funded?</a><a href="https://robertmcatee.net/pacemaker/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Pacemaker</a></div><div style="min-width:118px"><p style="font-size:11px;letter-spacing:.16em;color:#7a6a55;margin:0 0 5px;border-bottom:1px solid #c9ba98;padding-bottom:3px">GAMES</p><a href="https://robertmcatee.net/cozycats/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Cozy Cats</a><a href="https://robertmcatee.net/pieces-of-eight/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Pieces of Eight</a><a href="https://robertmcatee.net/dailyoverworld/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Daily Overworld</a><a href="https://robertmcatee.net/the-tally/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">The Tally</a><a href="https://robertmcatee.net/loteria/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Lotería</a><a href="https://robertmcatee.net/tarot/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Tarot</a></div><div style="min-width:118px"><p style="font-size:11px;letter-spacing:.16em;color:#7a6a55;margin:0 0 5px;border-bottom:1px solid #c9ba98;padding-bottom:3px">THEIR OWN</p><a href="https://robertmcatee.net/kajukenbo-family-tree/" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Kajukenbo Family Tree</a><a href="https://gembeandwatson.com" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Gembe &amp; Watson</a><a href="https://github.com/robertmcatee/vccc-2026-ti-pc-scheme" style="color:#33241a;text-decoration:none;display:block;padding:1.5px 0">Nativity in the Christmas Block</a></div></div><p style="margin:16px 0 4px;padding-top:10px;border-top:1px solid #c9ba98;text-align:center;color:#7a6a55">Robert McAtee · San Antonio, Texas · <a href="https://robertmcatee.net/" style="color:#33241a">robertmcatee.net</a></p></footer>
