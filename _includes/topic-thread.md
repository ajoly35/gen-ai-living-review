{%- comment -%}
Top of a topic page: the live trackers of the topic, then its thread.
Usage: include topic-thread.md topic="labour" lang="en"
Topics: growth, productivity, labour, reorganisation, tasks, policy (_data/topics.yml).
Trackers: _includes/trackers.md filters on the topics: block of _data/trackers.yml.
Thread: _includes/threads/<topic>.md (French: threads/fr/), written by scripts/build_threads.py from the topics
comments in _includes/latest.md; counts in _data/threads.yml. Practitioner pieces (kind: practitioner) are listed apart.
The include names are spelled out, one per topic, so that the page builds without any plugin.
{%- endcomment -%}
{%- assign l = include.lang | default: "en" -%}
{%- assign topic = include.topic -%}
{%- assign th = site.data.threads[topic] -%}
{%- assign n = th.count | default: 0 -%}
{%- assign np = th.practitioner | default: 0 %}

<section class="trackers" markdown="1">

## {% if l == "fr" %}Indicateurs en direct{% else %}Live trackers{% endif %}
{:#live-trackers}

{% include trackers.md lang=l topic=topic %}

</section>

## {% if l == "fr" %}Le fil : les études, de la plus récente à la plus ancienne{% else %}The thread: studies on this topic, newest first{% endif %}
{:#thread}

{% if l == "fr" -%}
<p class="potd-meta">{% if n > 0 %}{{ n }} {% if n == 1 %}entrée{% else %}entrées{% endif %}, la dernière ajoutée le {{ th.updated_fr }}. {% endif %}Chaque matin, les nouvelles entrées de la page des <a href="{{ '/fr/latest/' | relative_url }}">articles récents</a> qui portent sur ce thème rejoignent ce fil ; elles y restent quand elles quittent cette page.</p>
{%- else -%}
<p class="potd-meta">{% if n > 0 %}{{ n }} {% if n == 1 %}entry{% else %}entries{% endif %}, the newest added on {{ th.updated_en }}. {% endif %}Each morning, the new entries of the <a href="{{ '/latest/' | relative_url }}">recent papers</a> page that bear on this topic join this thread; they stay here after they leave that page.</p>
{%- endif %}

{% if n > 0 %}
<section class="latest archive" markdown="1">

{% if l == "fr" %}
{% if topic == "growth" %}{% include threads/fr/growth.md %}
{% elsif topic == "productivity" %}{% include threads/fr/productivity.md %}
{% elsif topic == "labour" %}{% include threads/fr/labour.md %}
{% elsif topic == "reorganisation" %}{% include threads/fr/reorganisation.md %}
{% elsif topic == "tasks" %}{% include threads/fr/tasks.md %}
{% elsif topic == "policy" %}{% include threads/fr/policy.md %}
{% endif %}
{% else %}
{% if topic == "growth" %}{% include threads/growth.md %}
{% elsif topic == "productivity" %}{% include threads/productivity.md %}
{% elsif topic == "labour" %}{% include threads/labour.md %}
{% elsif topic == "reorganisation" %}{% include threads/reorganisation.md %}
{% elsif topic == "tasks" %}{% include threads/tasks.md %}
{% elsif topic == "policy" %}{% include threads/policy.md %}
{% endif %}
{% endif %}

</section>
{% else %}
{% if l == "fr" %}Pas encore d'entrée dans ce fil.{% else %}No entries in this thread yet.{% endif %}
{% endif %}

{% if np > 0 %}
### {% if l == "fr" %}Du côté des praticiens{% else %}From practitioners{% endif %}
{:#practitioners}

{% if l == "fr" %}Articles de cabinets de conseil, essais et billets : des témoignages et des points de vue, pas des preuves causales. Ils sont tenus à part des études ci-dessus.{% else %}Consultancy articles, essays and posts: accounts and views, not causal evidence. They are kept apart from the studies above.{% endif %}

<section class="latest archive" markdown="1">

{% if l == "fr" %}
{% if topic == "growth" %}{% include threads/fr/growth-practitioner.md %}
{% elsif topic == "productivity" %}{% include threads/fr/productivity-practitioner.md %}
{% elsif topic == "labour" %}{% include threads/fr/labour-practitioner.md %}
{% elsif topic == "reorganisation" %}{% include threads/fr/reorganisation-practitioner.md %}
{% elsif topic == "tasks" %}{% include threads/fr/tasks-practitioner.md %}
{% elsif topic == "policy" %}{% include threads/fr/policy-practitioner.md %}
{% endif %}
{% else %}
{% if topic == "growth" %}{% include threads/growth-practitioner.md %}
{% elsif topic == "productivity" %}{% include threads/productivity-practitioner.md %}
{% elsif topic == "labour" %}{% include threads/labour-practitioner.md %}
{% elsif topic == "reorganisation" %}{% include threads/reorganisation-practitioner.md %}
{% elsif topic == "tasks" %}{% include threads/tasks-practitioner.md %}
{% elsif topic == "policy" %}{% include threads/policy-practitioner.md %}
{% endif %}
{% endif %}

</section>
{% endif %}
