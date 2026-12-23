---
layout: default
lang: de
key: imprint
permalink: /de/imprint/
title: Impressum
description: Wer Alpentrail herausgibt.
---
Angaben gemäß § 5 DDG

{% include address.html %}

E-Mail: {% include field.html key="email" gap="email" %}<br>
Telefon: {% include field.html key="phone" gap="phone" %}
{% if site.contact.vat_id != "" %}
Umsatzsteuer-Identifikationsnummer: {{ site.contact.vat_id }}
{% endif %}
{% if site.contact.business_id != "" %}
Wirtschafts-Identifikationsnummer: {{ site.contact.business_id }}
{% endif %}
