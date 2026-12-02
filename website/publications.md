---
hide:
 - navigation
---
# Publications

## Preprints
{% for preprint in load_data_for('preprints.yaml', 'website')['preprints'] %}
### {{ preprint.title }}
*{{ preprint.authors }}*<br>
{{ preprint.repository }}, {{ preprint.year }}.<br>
[arXiv]({{ preprint.url }}){% if preprint.code %} | [Code]({{ preprint.code }}){% endif %}{% if preprint.dataset %} | [Data]({{ preprint.dataset }}){% endif %}
{% endfor %}

## Peer-reviewed publications
{% for publication in load_data_for('publications.yaml', 'website')['publications'] %}
### {{ publication.title }}
*{{ publication.authors }}*<br>
{{ publication.journal }}, {{ publication.year }}.<br>
{% if publication.doi %}[DOI]({{ publication.doi }}){% else %}[URI]({{ publication.uri }}){% endif %}{% if publication.open_access %} | [open-access]({{ publication.open_access }}){% if publication.open_access_note %} ({{ publication.open_access_note }}){% endif %}{% endif %}
{% endfor %}