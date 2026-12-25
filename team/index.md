---
title: Team
nav:
  order: 1
  tooltip: About our team
---

# {% include icon.html icon="fa-solid fa-users" %}Team

**NOTE** : Undergrad students who wish to participate in internship programs are also welcome. The programs will be tailored for each individuals according to their current status. For example :
- Non-experienced students but are willing to get familiar with what research are
- Familiar with research but are new to security and privacy topics
- Familiar with security/privacy research and want to participate in on-going grad. student level projects
- and so on. But please consult the PI first.

{% include section.html %}

{%
  include team-list.html
  title="Principal Investigator"
  id="principal-investigator"
  roles="pi"
  style="profile"
  open=true
%}

{%
  include team-list.html
  title="Students"
  id="students"
  roles="phd,ms,bsms"
%}

{%
  include team-list.html
  title="Interns"
  id="interns"
  roles="intern"
%}

{%
  include team-list.html
  title="Visitors"
  id="visitors"
  data="visitors"
%}

{%
  include team-list.html
  title="Alumni"
  id="alumni"
  roles="alumni"
  style="list"
%}


{% include section.html %}

### Past and Present Collaborators

{% capture content %}

{% include figure.html image="images/companies/centralesupelec.png" width="80px" %}
{% include figure.html image="images/companies/tenessee.png" width="80px" %}
{% include figure.html image="images/companies/privyworks.jpg" width="80px" %}
{% include figure.html image="images/companies/etri.png" width="80px" %}
{% include figure.html image="images/companies/snu.png" width="80px" %}
{% include figure.html image="images/companies/centralenantes.png" width="80px" %}
{% include figure.html image="images/companies/yale.png" width="80px" %}
{% include figure.html image="images/companies/unist.png" width="80px" %}
{% comment %} korea university logo: shown automatically once images/companies/korea.png is added {% endcomment %}
{% assign korea_logo = site.static_files | where_exp: "file", "file.path contains 'companies/korea.png'" %}
{% if korea_logo.size > 0 %}
{% include figure.html image="images/companies/korea.png" width="80px" %}
{% endif %}
{% include figure.html image="images/companies/datarmor.png" width="80px" %}
{% include figure.html image="images/companies/mit.png" width="80px" %}


{% endcapture %}

{% include logo-marquee.html content=content %}
