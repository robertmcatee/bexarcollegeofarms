---
---

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600&display=swap" rel="stylesheet">
<style>
  body { font-family: "Cormorant Garamond", "Cormorant", Palatino, Georgia, serif; font-size: 20px; max-width: 44em; margin: 2em auto; padding: 0 1em; line-height: 1.5; color: #1a1a1a; background: #fdfcf8; }
  .masthead { text-align: center; }
  .masthead h1 { font-size: 2em; font-weight: 600; letter-spacing: .12em; text-transform: uppercase; margin: 0; line-height: 1.2; text-align: center; }
  .masthead .registrum { font-style: italic; font-size: 1.18em; color: #9e1b1b; margin-top: .45em; }
  .rule { border: 0; border-top: 2px solid #8a6d2f; margin: 1.4em 0; }
  h2 { text-align: center; letter-spacing: .04em; font-weight: 600; }
  .entry { margin: 2.5em 0; }
  .label { font-variant: small-caps; letter-spacing: .06em; color: #8a6d2f; font-weight: 600; }
  .record { margin-top: 1em; }
  .record p { margin: .35em 0; }
  .download { text-align: center; margin-top: .8em; }
  .download a { color: #8a6d2f; }
  .back { text-align: center; margin-top: 2em; }
  .back a { color: #8a6d2f; }
</style>

<div class="masthead">
  <h1>Armorial Records</h1>
  <div class="registrum">Three entries of this Roll, kept as data</div>
</div>

<hr class="rule">

<p>These three entries of the Roll are also kept in the <a href="https://github.com/robertmcatee/armorial-record-format">Armorial Record Format</a>, a data standard for coats of arms maintained by the Keeper of this Roll. What follows on this page is rendered from the records themselves, not retyped; each record may be downloaded and used by any registry or program that reads the format. This is a pilot of three entries, the first entries of the Roll to be so kept.</p>

{% assign slugs = "state-of-texas,robert-mcatee,daniel-mcatee" | split: "," %}
{% for slug in slugs %}
{% assign r = site.data.records[slug] %}
<div class="entry">
  <h2>{{ r.armiger.name }}</h2>
  <div class="record">
    <p><span class="label">Status.</span> {{ r.status | capitalize }}{% if r.dates.assumed %}; assumed {{ r.dates.assumed }}{% endif %}.</p>
    {% if r.blazon %}<p><span class="label">Blazon.</span> {{ r.blazon }}</p>{% endif %}
    <p><span class="label">Field.</span> {{ r.achievement.shield.field.division | capitalize }}{% if r.achievement.shield.field.tincture %}, {{ r.achievement.shield.field.tincture }}{% endif %}{% if r.achievement.shield.field.tinctures %}, {{ r.achievement.shield.field.tinctures | join: " and " }}{% endif %}.</p>
    {% if r.achievement.shield.charges %}
    <p><span class="label">Charges.</span>
    {% for c in r.achievement.shield.charges %}
      {% if c.number and c.number > 1 %}{{ c.number }} {% endif %}{{ c.name | default: c.charge }}{% if c.detail %} ({{ c.detail }}){% endif %}{% if c.pattern %}, {{ c.pattern }} {{ c.tinctures | join: " and " }}{% elsif c.tincture %}, {{ c.tincture }}{% endif %}{% if c.position %}, {{ c.position }}{% endif %}{% if c.arrangement %}, {{ c.arrangement }}{% endif %}{% if c.charges %}, bearing {% for s in c.charges %}{% if s.number and s.number > 1 %}{{ s.number }} {% endif %}{{ s.name | default: s.charge }}{% if s.pattern %}, {{ s.pattern }} {{ s.tinctures | join: " and " }}{% elsif s.tincture %}, {{ s.tincture }}{% endif %}{% unless forloop.last %}; {% endunless %}{% endfor %}{% endif %}{% unless forloop.last %}; {% endunless %}
    {% endfor %}.</p>
    {% endif %}
    {% if r.achievement.supporters %}
    <p><span class="label">Supporters.</span> {% for s in r.achievement.supporters %}{{ s.name | default: s.charge }}{% unless forloop.last %}; {% endunless %}{% endfor %}.</p>
    {% endif %}
    {% if r.achievement.crest %}
    <p><span class="label">Crest.</span> On a torse {{ r.achievement.crest.torse | join: " and " }}: {% for e in r.achievement.crest.elements %}{% if e.number and e.number > 1 %}{{ e.number }} {% endif %}{{ e.name | default: e.charge }}{% if e.tincture %}, {{ e.tincture }}{% endif %}{% if e.arrangement %}, {{ e.arrangement }}{% endif %}{% if e.relation %}, {{ e.relation }}{% endif %}{% unless forloop.last %}; {% endunless %}{% endfor %}.</p>
    {% endif %}
    {% if r.achievement.helm %}
    <p><span class="label">Helm.</span> {{ r.achievement.helm.form | capitalize }}, {{ r.achievement.helm.material }}, {{ r.achievement.helm.orientation }} ({{ r.achievement.helm.basis }}).</p>
    {% endif %}
    {% if r.achievement.mantling %}
    <p><span class="label">Mantling.</span> {{ r.achievement.mantling.outside | capitalize }} doubled {{ r.achievement.mantling.lining }}.</p>
    {% endif %}
    {% if r.achievement.motto %}
    <p><span class="label">Motto.</span> {{ r.achievement.motto.text }}.</p>
    {% endif %}
    {% if r.registrations %}
    <p><span class="label">Recorded.</span> {% for g in r.registrations %}{{ g.body }}{% if g.number %}, {{ g.number }}{% endif %}{% if g.kind %}, {{ g.kind }}{% endif %}{% if g.date %}, {{ g.date }}{% endif %}{% unless forloop.last %}; {% endunless %}{% endfor %}.</p>
    {% endif %}
    {% if r.supersedes %}
    <p><span class="label">Supersedes.</span> {{ r.supersedes.change }}</p>
    {% endif %}
    {% if r.notes %}
    <p><span class="label">Note.</span> {{ r.notes }}</p>
    {% endif %}
    <p class="download"><a href="{{ site.baseurl }}/records/{{ slug }}.arm.json">Download this record (.arm.json)</a></p>
  </div>
</div>
{% unless forloop.last %}<hr class="rule">{% endunless %}
{% endfor %}

<p class="back"><a href="{{ site.baseurl }}/">Return to the Roll</a></p>
