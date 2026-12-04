<!---
Deze readme.md wordt gebruikt om het gedicht via GIThub Pages te ontsluiten als https://sinterklaasgedicht.github.io/gedicht_g/
-->

{% capture my_include %}{% include_relative gedicht_g.md %}{% endcapture %}
{{ my_include | markdownify }}
