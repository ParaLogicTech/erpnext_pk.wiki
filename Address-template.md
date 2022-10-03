The correct addressing format for Pakistan is provided within the Pakistan Workspace app, and also available below. For other countries, please refer to the https://www.address.post/PAS/Index by the Postal Addressing Systems are supported by the Universal Postal Union (a United Nations specialized agency).

```
Name
Address Line 1
Address Line 2
Address Line 3
CITY–POST CODE
PAKISTAN
```
Post code: 5 digits to the right of the locality name, separated from the latter by a dash.

```html
address_template_html = """<div>{{ address_line1 }}</div>
{% if address_line2 %}
	<div>{{ address_line2 }}</div>
{% endif -%}
<div>
{% if city %}{{ city | upper }}{% endif %}
{% if city and pincode %}-{% endif %}
{% if pincode %}{{ pincode }}{% endif -%}
</div>
{% if state %}
	<div>{{ state }}</div>
{% endif -%}
{% if country != "Pakistan" %}
	<div>{{ country | upper }}</div>
{% endif %}
{% if phone %}
	<div>Phone: {{ phone }}</div>
{% endif -%}
{% if fax %}
	<div>Fax: {{ fax }}</div>
{% endif -%}
{% if email_id %}
	<div>Email: {{ email_id }}</div>
{% endif -%}"""
```