---
permalink: /
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% include news.html limit=5 %}

<section id="publications" class="archive">
<h1 class="archive__title">Highlighted Work</h1>
{% if site.author.googlescholar and site.author.orcid %}
<div class="wordwrap">You can find a full list on <a href="{{site.author.orcid}}">ORCID</a>.</div>
{% endif %}

{% include base_path %}

<!-- New style rendering if publication categories are defined -->
{% if site.publication_category %}
{% for category in site.publication_category %}
{% assign title_shown = false %}
{% for post in site.publications reversed %}
{% if post.category != category[0] %}
{% continue %}
{% endif %}
{% include archive-single.html %}
{% endfor %}
{% endfor %}
{% else %}
{% for post in site.publications reversed %}
{% include archive-single.html %}
{% endfor %}
{% endif %}
</section>

<section id="awards" class="archive">
<h1 class="archive__title">Awards and Achievements</h1>
<div class="wordwrap">
<ul>
<li>Finished PhD in 3 years at the age of 26.</li>
<li>In 1 year of publications: 7 first-author, 3 best paper awards and 2nd place winner in the Grand Challenge on Neural Decoding at BioCAS 2024.</li>
<li>Best New Neuromorph (BNN) Nominee at the Telluride Neuromorphic Workshop.</li>
</ul>
</div>
</section>

<section id="bio" class="archive">
<h1 class="archive__title">Short Biography</h1>
<div class="wordwrap">Postdoctoral Researcher in Reinforcement Learning at the <a href="https://www.oist.jp/research/research-units/ncu" target="_blank" style="text-decoration: underline;">Neural Computation Unit, OIST</a> in Japan, supervised by Kenji Doya, researching model-based and hierarchical RL for sample-efficient real-world learning. From November 2026 to January 2027, Visiting Researcher at the Intelligent Autonomous Systems Lab of <a href="https://www.tu-darmstadt.de/index.en.jsp" target="_blank" style="text-decoration: underline;">TU Darmstadt</a>, hosted by Jan Peters.<br><br>
Previously, Research Scientist at the <a href="https://www.fzi.de/en/" target="_blank" style="text-decoration: underline;">FZI Research Center for Information Technology</a> in Germany (2022–2026), developing efficient ML models co-designed with specialized hardware, in projects with industry partners. After High-School in Romania, received BS and MS at the <a href="https://www.kit.edu/english/index.php" target="_blank" style="text-decoration: underline;">KIT Karlsruhe Institute of Technology, Germany</a> in Computer Science, specializing in AI and Robotics, followed by a PhD in AI and Neuromorphic Computing at <a href="https://www.kit.edu/english/index.php" target="_blank" style="text-decoration: underline;">KIT</a> (grade 1.0, magna cum laude) under the supervision of Juergen Becker and co-supervision of Yulia Sandamirskaya.</div>
</section>

<section id="other-interests" class="archive">
<h1 class="archive__title">Other Interests</h1>
<div class="wordwrap">
<ul>
<li><a href="https://www.youtube.com/@alexvasi_guitar" target="_blank" style="text-decoration: underline;">Guitar</a></li>
<li><a href="https://www.artstation.com/alexvasilache" target="_blank" style="text-decoration: underline;">Drawing</a></li>
<li><a href="https://www.instagram.com/standstill_frames/" target="_blank" style="text-decoration: underline;">Photography</a></li>
<li><a href="https://www.goodreads.com/user/show/53076633-alex" target="_blank" style="text-decoration: underline;">Reading</a></li>
<li>Fitness</li>
<li>Language Learning: Romanian (Native), English (C2), German (C1), Japanese (N4)</li>
</ul>
</div>
</section>
