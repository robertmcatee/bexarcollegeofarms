---
---
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Armorial Records — College of Arms of Bexar County</title>
<style>
  body { background:#fdfcf8; color:#1a1712; font-family: Georgia, 'Times New Roman', serif; margin:0; }
  .wrap { max-width: 760px; margin: 0 auto; padding: 48px 24px 80px; }
  h1 { font-family:'Cormorant Garamond', Georgia, serif; font-weight:500; font-size:2rem; text-align:center; margin:0 0 6px; }
  .sub { text-align:center; color:#6b6252; font-style:italic; margin:0 0 40px; }
  .back { text-align:center; margin-bottom:36px; font-size:.9rem; }
  a { color:#8a6d2f; }
  article { border-top:1px solid #d8d2c2; padding:28px 0 8px; }
  h2 { font-family:'Cormorant Garamond', Georgia, serif; font-weight:600; font-size:1.45rem; margin:0 0 4px; }
  .status { color:#6b6252; font-style:italic; margin:0 0 14px; }
  .blazon { font-size:1.05rem; line-height:1.55; margin:0 0 16px; }
  dl { display:grid; grid-template-columns: 130px 1fr; gap:4px 14px; margin:0 0 14px; font-size:.98rem; }
  dt { color:#8a6d2f; font-variant:small-caps; letter-spacing:.04em; }
  dd { margin:0; }
  .dl { font-size:.92rem; }
  footer { border-top:1px solid #d8d2c2; margin-top:40px; padding-top:18px; color:#6b6252; font-size:.9rem; }
</style>
</head>
<body>
<div class="wrap">
  <h1>Armorial Records</h1>
  <p class="sub">The Roll of Arms of Bexar County, kept as data</p>
  <p class="back"><a href="{{ site.baseurl }}/">&larr; The Roll of Arms</a></p>

  <p>Every entry of the Roll is also kept as a structured record in the
  <a href="https://github.com/robertmcatee/armorial-record-format">Armorial Record Format</a>:
  the achievement as data, the blazon as its generated view, and a downloadable
  record file for each bearer. One entry, the Isle&ntilde;o Founders of San Fernando
  de B&eacute;xar, bears no arms and so has no record.</p>

  {% assign slugs = "state-of-texas bexar-county san-antonio utsa archdiocese-of-san-antonio lyndon-b-johnson john-o-meusebach carl-of-solms-braunfels ernst-von-coreth garcia-siller boulette cepeda janak diocese-of-west-texas order-of-the-alamo holy-sepulchre texas-cavaliers 141st-infantry amedd-regiment aetc sixteenth-air-force 37th-training-wing 502d-air-base-wing san-antonio-german-club canary-islands-descendants los-bexarenos jose-eligio-sanchez tim-mcatee daniel-mcatee andrea-mcatee robert-mcatee" | split: " " %}
  {% for slug in slugs %}
  {% assign rec = site.data.records[slug] %}
  {% if rec %}
  <article>
    <h2>{{ rec.armiger.name }}</h2>
    <p class="status">Status. {{ rec.status | capitalize }}{% if rec.dates.assumed %}. Assumed {{ rec.dates.assumed }}{% endif %}{% if rec.dates.granted %}. Granted {{ rec.dates.granted }}{% endif %}</p>
    {% if rec.blazon %}<p class="blazon">{{ rec.blazon }}</p>{% endif %}
    <dl>
      {% assign f = rec.achievement.shield.field %}
      <dt>Field</dt>
      <dd>{{ f.division | capitalize }}{% if f.tinctures %}{% if f.division == "quarterly" and f.tinctures.size == 4 %} {{ f.tinctures[0] }} and {{ f.tinctures[1] }}{% else %} {{ f.tinctures | join: " and " }}{% endif %}{% elsif f.tincture %} {{ f.tincture }}{% endif %}{% if f.detail %} ({{ f.detail }}){% endif %}</dd>
      {% for c in rec.achievement.shield.charges %}
      <dt>{% if c.kind == "ordinary" %}Ordinary{% else %}Charge{% endif %}</dt>
      <dd>{% if c.position %}{{ c.position }}: {% endif %}{% if c.number and c.number > 1 %}{{ c.number }} &times; {% endif %}{{ c.name }}{% if c.attitude %} {{ c.attitude }}{% endif %}{% if c.tincture %} {{ c.tincture }}{% endif %}{% if c.pattern %} {{ c.pattern }}{% if c.tinctures %} {{ c.tinctures | join: " and " }}{% endif %}{% endif %}{% if c.arrangement %} ({{ c.arrangement }}){% endif %}{% if c.detail %} — {{ c.detail }}{% endif %}{% for sub in c.charges %}; bearing {{ sub.name }}{% if sub.tincture %} {{ sub.tincture }}{% endif %}{% if sub.detail %} ({{ sub.detail }}){% endif %}{% endfor %}</dd>
      {% endfor %}
      {% if rec.achievement.supporters %}
      <dt>Supporters</dt>
      <dd>{% for s in rec.achievement.supporters %}{{ s.side }}: {{ s.charge }}{% if s.attitude %} {{ s.attitude }}{% endif %}{% if s.tincture %} {{ s.tincture }}{% endif %}{% if s.detail %} ({{ s.detail }}){% endif %}{% unless forloop.last %}; {% endunless %}{% endfor %}</dd>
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
    <p class="dl"><a href="{{ site.baseurl }}/records/{{ slug }}.arm.json">Download the record (.arm.json)</a></p>
  </article>
  {% endif %}
  {% endfor %}

  <footer>The Armorial Record Format is an open standard, CC BY 4.0:
  <a href="https://github.com/robertmcatee/armorial-record-format">github.com/robertmcatee/armorial-record-format</a>.</footer>
</div>
</body>
</html>
