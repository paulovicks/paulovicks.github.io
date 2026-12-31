---
icon: fas fa-book-open
order: 1
title: Knowledge Base
---

A curated index of operational runbooks, detection snippets, hardening baselines, and DFIR quick-references.

{% assign domains = "hunt,dfir,harden,auto" | split: "," %}
{% for d in domains %}
  {% assign docs = site.kb | where: "domain", d | sort: "title" %}
  {% if docs.size > 0 %}
    {% case d %}
      {% when "hunt" %}{% assign b_class = "badge-hunt" %}{% assign b_label = "Packet Analysis" %}
      {% when "dfir" %}{% assign b_class = "badge-dfir" %}{% assign b_label = "DFIR" %}
      {% when "harden" %}{% assign b_class = "badge-harden" %}{% assign b_label = "Hardening" %}
      {% when "auto" %}{% assign b_class = "badge-auto" %}{% assign b_label = "CI/CD" %}
    {% endcase %}

## <span class="{{ b_class }}">{{ b_label }}</span>

{% for doc in docs %}
- [{{ doc.title }}]({{ doc.url | relative_url }}){% if doc.repo %} - `{{ doc.repo }}`{% endif %}
{% endfor %}

  {% endif %}
{% endfor %}

{% assign gov_docs = site.kb | where: "domain", "gov" %}
{% if gov_docs.size > 0 %}

## <span class="badge-arch">Governance</span>

{% assign tiers = "policy,standard,sop" | split: "," %}
{% for t in tiers %}
  {% assign tier_docs = gov_docs | where: "doc_tier", t | sort: "title" %}
  {% if tier_docs.size > 0 %}
    {% case t %}
      {% when "policy" %}{% assign t_class = "badge-arch" %}{% assign t_label = "Policy" %}
      {% when "standard" %}{% assign t_class = "badge-arch" %}{% assign t_label = "Standard" %}
      {% when "sop" %}{% assign t_class = "badge-harden" %}{% assign t_label = "SOP" %}
    {% endcase %}

### <span class="{{ t_class }}">{{ t_label }}</span>

{% for doc in tier_docs %}
- [{{ doc.title }}]({{ doc.url | relative_url }}){% if doc.repo %} - `{{ doc.repo }}`{% endif %}
{% endfor %}

  {% endif %}
{% endfor %}
{% endif %}
