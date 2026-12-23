---
layout: default
lang: en
key: imprint
permalink: /imprint/
title: Legal notice
description: Who publishes Alpentrail.
---
Information according to § 5 DDG (German Digital Services Act)

{% include address.html %}

Email: {% include field.html key="email" gap="email" %}<br>
Phone: {% include field.html key="phone" gap="phone" %}
{% if site.contact.vat_id != "" %}
VAT ID: {{ site.contact.vat_id }}
{% endif %}
{% if site.contact.business_id != "" %}
Business ID (W-IdNr.): {{ site.contact.business_id }}
{% endif %}
