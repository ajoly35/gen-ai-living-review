{%- comment -%}
Live trackers section, shared by index.md, fr/index.md and the topic pages (through _includes/topic-thread.md).
Usage: include trackers.md lang="en"                  (home page: the whole section, inside a markdown="1" section)
       include trackers.md lang="en" topic="labour"   (topic page: only the trackers listed for that topic)
Text and the topics of each tracker: _data/trackers.yml (topics: block, then one block per language).
Live figures: assets/trackers.js.
{%- endcomment -%}
{%- assign t = site.data.trackers[include.lang] -%}
{%- assign tt = site.data.trackers.topics -%}
{%- assign topic = include.topic | default: "" -%}
{%- assign show_us = true -%}{%- assign show_lift = true -%}
{%- assign show_unemp = false -%}{%- assign show_science = false -%}{%- assign show_ltp = false -%}
{%- assign anchor_to = "](#" -%}
{%- if topic != "" -%}
  {%- assign show_us = false -%}{%- assign show_lift = false -%}
  {%- if tt.use_at_work contains topic -%}{%- assign show_us = true -%}{%- endif -%}
  {%- if tt.job_postings contains topic -%}{%- assign show_lift = true -%}{%- endif -%}
  {%- if tt.unemployment contains topic -%}{%- assign show_unemp = true -%}{%- endif -%}
  {%- if tt.science_patents contains topic -%}{%- assign show_science = true -%}{%- endif -%}
  {%- if tt.long_run_productivity contains topic -%}{%- assign show_ltp = true -%}{%- endif -%}
  {%- comment -%} links to sections of the review must point at the home page {%- endcomment -%}
  {%- assign home = "/" -%}{%- if include.lang == "fr" -%}{%- assign home = "/fr/" -%}{%- endif -%}
  {%- assign home = home | relative_url -%}
  {%- assign anchor_to = "](" | append: home | append: "#" -%}
{%- endif -%}
{%- assign us_src = "https://www.genaiadoptiontracker.com/" -%}
{%- assign lift_url = "https://heclift.github.io/website/en/ai-trackers/diffusion-emploi/index.html" -%}
{%- assign lift_src = "https://heclift.github.io/website/data/ai-trackers/diffusion-emploi/offers_total.csv" -%}
{%- assign lift_sum = "https://heclift.github.io/website/data/ai-trackers/diffusion-emploi/general_results.csv" -%}
{% if topic == "" %}{{ t.intro }}{% endif %}

{% if show_us %}
### {{ t.h_us }} {#tracker-use-at-work}

{% if t.us_para != "" %}{{ t.us_para }}{% endif %}

<div class="tracker-cards" id="us-cards" data-src="{{ us_src }}">
  <div class="tracker-card"><span class="tracker-value" data-series="any">{{ t.us_values.any }}</span><span class="tracker-label">{{ t.us_card_any }}</span><span class="tracker-delta" data-series="any" data-suffix="{{ t.us_delta }}">{{ t.us_values.d_any }}{{ t.us_delta }}</span></div>
  <div class="tracker-card"><span class="tracker-value" data-series="work">{{ t.us_values.work }}</span><span class="tracker-label">{{ t.us_card_work }}</span><span class="tracker-delta" data-series="work" data-suffix="{{ t.us_delta }}">{{ t.us_values.d_work }}{{ t.us_delta }}</span></div>
  <div class="tracker-card"><span class="tracker-value" data-series="hours">{{ t.us_values.hours }}</span><span class="tracker-label">{{ t.us_card_hours }}</span><span class="tracker-delta" data-series="hours" data-suffix="{{ t.us_delta }}">{{ t.us_values.d_hours }}{{ t.us_delta }}</span></div>
  <div class="tracker-card"><span class="tracker-value" data-series="saved">{{ t.us_values.saved }}</span><span class="tracker-label">{{ t.us_card_saved }}</span><span class="tracker-delta" data-series="saved" data-suffix="{{ t.us_delta }}">{{ t.us_values.d_saved }}{{ t.us_delta }}</span></div>
</div>
<p class="tracker-note" id="us-cards-note" data-live="{{ t.us_note_live | escape }}">{{ t.us_note_static }}</p>
<details class="tracker-fold" id="us-waves" hidden>
  <summary>{{ t.us_details }}</summary>
  <div class="tracker-table"><table>
    <thead><tr>{% for h in t.us_th %}<th scope="col">{{ h }}</th>{% endfor %}</tr></thead>
    <tbody id="us-waves-body"></tbody>
  </table></div>
</details>

{% if t.us_subgroups != "" %}{{ t.us_subgroups }}{% endif %}

{{ t.us_sources }}
{:.tracker-sources}
{% endif %}

{% if show_lift %}
### {{ t.h_fr }} {#tracker-job-postings}

{{ t.lift_para | replace: "](#", anchor_to }}

<div class="tracker-cards" id="lift-cards" data-src="{{ lift_src }}" data-summary="{{ lift_sum }}">
  <div class="tracker-card"><span class="tracker-value" data-key="ai_total">{{ t.lift_values[0] }}</span><span class="tracker-label">{{ t.lift_cards[0] }}</span><span class="tracker-delta" data-key="ai_quarter" data-prefix="+" data-suffix="{{ t.lift_delta }}">+{{ t.lift_deltas[0] }}{{ t.lift_delta }}</span></div>
  <div class="tracker-card"><span class="tracker-value" data-key="genai_total">{{ t.lift_values[1] }}</span><span class="tracker-label">{{ t.lift_cards[1] }}</span><span class="tracker-delta" data-key="genai_quarter" data-prefix="+" data-suffix="{{ t.lift_delta }}">+{{ t.lift_deltas[1] }}{{ t.lift_delta }}</span></div>
  <div class="tracker-card"><span class="tracker-value" data-sum="Number of firms with AI offers">{{ t.lift_values[2] }}</span><span class="tracker-label">{{ t.lift_cards[2] }}</span></div>
  <div class="tracker-card"><span class="tracker-value" data-sum="Number of firms with GenAI offers">{{ t.lift_values[3] }}</span><span class="tracker-label">{{ t.lift_cards[3] }}</span></div>
</div>
<p class="tracker-note" id="lift-cards-note" data-live="{{ t.lift_note_live | escape }}">{{ t.lift_note_static }}</p>

{{ t.lift_trend | replace: "](#", anchor_to }}

<details class="tracker-fold">
  <summary>{{ t.lift_details }}</summary>
  <div class="tracker-embed"><iframe src="{{ lift_url }}" title="{{ t.lift_iframe_title | escape }}" loading="lazy" referrerpolicy="no-referrer"></iframe></div>
  <p class="tracker-note">{{ t.lift_embed_note }}</p>
</details>

{% if topic == "" %}{{ t.lift_other }}{% endif %}

{{ t.lift_sources }}
{:.tracker-sources}
{% endif %}

{% if show_unemp %}
### {{ t.h_unemp }} {#tracker-unemployment}

{% if include.lang == "fr" %}{% include employment-table-fr.md %}{% else %}{% include employment-table-en.md %}{% endif %}
{% endif %}

{% if show_science %}
### {{ t.h_science }} {#tracker-science-patents}

{{ t.science_para }}
{% endif %}

{% if show_ltp %}
### {{ t.h_ltp }} {#tracker-long-run-productivity}

{{ t.ltp_para }}
{% endif %}

{% if show_us or show_lift %}<script defer src="{{ '/assets/trackers.js' | relative_url }}"></script>{% endif %}
