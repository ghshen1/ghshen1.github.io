---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
honors:
  - [2025, "Best Teacher Award of AMA, The HK PolyU"]
  - [2024, "Junior Researcher Award Honorable Mention of ICSA China Conference"]
  - [2024, "John Aitchison Prize in Statistics"]
  - [2023, "Itarle Scholarship"]
  - [2017, "National Scholarship, China"]
  - [2016, "1st Prize in The Chinese Mathematics Competitions"]
  - [2015, "1st Prize in The Chinese Mathematics Competitions"]
talks:
  - ["Nov 2024", "13th National Conference on Probability and Statistics", "Xiamen, China"]
  - ["Aug 2024", "Math Machine Learning Seminar (Online)", "MPI MIS + UCLA"]
  - ["Jul 2024", "JCSDS 2024", "Kunming, China"]
  - ["2024", "ICSA China Conference 2024", "Wuhan, China"]
  - ["Apr 2024", "2nd China Youth Statistician Forum", "Xuzhou, China"]
  - ["Apr 2024", "School of STAT, ECNU", "Shanghai, China"]
  - ["Jan 2024", "IMS-APRM 2024", "Melbourne, Australia"]
  - ["Dec 2023", "Symposium on Data Science and Risk Analytics 2023 cum CUHK 60th Anniversary Alumni Homecoming", "Hong Kong SAR, China"]
  - ["Dec 2023", "9th National Forum for Young Statisticians at SUFE", "Shanghai, China"]
  - ["Aug 2023", "EcoSta 2023", "Tokyo, Japan"]
  - ["Jul 2023", "JCSDS 2023", "Beijing, China"]
  - ["Jul 2023", "ICSA International", "Hong Kong SAR, China"]
  - ["Jun 2023", "ICSA China", "Chengdu, China"]
---
{% include base_path %}

<div class="cv">
  <nav class="cv-nav" aria-label="CV sections">
    <a href="#education">Education</a>
    <a href="#work-experience">Experience</a>
    <a href="#publications">Publications</a>
    <a href="#teaching">Teaching</a>
    <a href="#research-grants">Grants</a>
    <a href="#honors">Honors</a>
    <a href="#service">Service</a>
    <a href="#invited-talks">Talks</a>
  </nav>

  <div class="cv-columns">
    <section aria-labelledby="education">
      <h2 id="education">Education</h2>
      <ul class="cv-positions">
        <li>
          <div class="cv-role"><strong>Ph.D. in Statistics</strong> <time datetime="2022-03">Mar 2022</time></div>
          The Chinese University of Hong Kong
          <div class="cv-note">Supervisor: Professor <a href="https://www.sta.cuhk.edu.hk/peoples/ylin/">Yuanyuan Lin</a></div>
        </li>
        <li>
          <div class="cv-role"><strong>B.S. in Mathematics</strong> <time datetime="2018-06">Jun 2018</time></div>
          Sichuan University
        </li>
      </ul>
    </section>

    <section aria-labelledby="work-experience">
      <h2 id="work-experience">Work Experience</h2>
      <ul class="cv-positions">
        <li>
          <div class="cv-role"><strong>Assistant Professor</strong> <span>Sep 2023 – present</span></div>
          The Hong Kong Polytechnic University
        </li>
        <li>
          <div class="cv-role"><strong>Research Assistant Professor</strong> <span>Apr 2022 – Aug 2023</span></div>
          The Hong Kong Polytechnic University
        </li>
      </ul>
    </section>
  </div>

  <section class="publication-index" aria-labelledby="publications">
    <h2 id="publications">Publications</h2>
    <input type="checkbox" id="show-publication-citations" aria-controls="publication-list">
    <label for="show-publication-citations">Show full citations</label>
    <p class="publication-key"><sup>#</sup> Equal contribution. <sup>*</sup> Corresponding author.</p>
    <ul id="publication-list" class="publication-list">
      {% comment %}Some legacy records use placeholder dates. Group by the year shown on the CV.{% endcomment %}
      {% assign cv_papers = site.publications | reverse %}
      {% assign cv_years = "" | split: "," %}
      {% for paper in cv_papers %}
        {% assign year_string = paper.date | date: "%Y" %}
        {% assign year_string = paper.publication_year | default: year_string | append: "" %}
        {% assign cv_years = cv_years | push: year_string %}
      {% endfor %}
      {% assign cv_years = cv_years | uniq | sort | reverse %}
      {% for cv_year in cv_years %}
        {% assign first_in_year = true %}
        {% for post in cv_papers %}
          {% assign year_string = post.date | date: "%Y" %}
          {% assign year_string = post.publication_year | default: year_string | append: "" %}
          {% if year_string == cv_year %}
            {% include publication-entry.html cv="true" first_in_year=first_in_year %}
            {% assign first_in_year = false %}
          {% endif %}
        {% endfor %}
      {% endfor %}
    </ul>
  </section>

  <section aria-labelledby="teaching">
    <h2 id="teaching">Teaching</h2>
    <ul class="cv-columns">
      {% for course in site.teaching reversed %}
        <li>
          <strong>{{ course.type | escape_once }}</strong><br>
          <a href="{{ base_path }}{{ course.url }}">{{ course.title | remove_first: '@' | replace: 'Univeristy', 'University' | escape_once }}</a>
        </li>
      {% endfor %}
    </ul>
  </section>

  <section aria-labelledby="research-grants">
    <h2 id="research-grants">Research Grants</h2>
    <ul class="cv-columns cv-grants">
      <li>
        <div class="cv-role"><strong>RGC-GRF 15305523</strong> <span>2023–2025</span></div>
        <div class="cv-note">Principal Investigator · HKD 661,347</div>
        <p>On differentiable neural networks: generalization, approximation, and applications to nonparametric gradient estimation</p>
        <div class="cv-note">Hong Kong Research Grants Council</div>
      </li>
      <li>
        <strong>MOST National Key R&amp;D Program</strong>
        <div class="cv-note">Co-Investigator</div>
        <p>Deep Learning-Driven Big Data Association Analysis: Methods, Theories and Applications.</p>
        <div class="cv-note">Ministry of Science and Technology of the People's Republic of China</div>
      </li>
    </ul>
  </section>

  <div class="cv-columns">
    <section aria-labelledby="honors">
      <h2 id="honors">Honors</h2>
      <ul class="cv-honors">
        {% for honor in page.honors %}
          <li><span class="cv-date">{{ honor[0] }}</span> <span>{{ honor[1] | escape_once }}</span></li>
        {% endfor %}
      </ul>
    </section>
    <section aria-labelledby="service">
      <h2 id="service">Service</h2>
      <p><strong>Associate Editor</strong> · <i>Journal of Forecasting</i></p>
      <h3>Reviewer</h3>
      <ul class="cv-reviewers">
        <li>Journal of the Royal Statistical Society: Series B</li>
        <li>Journal of the American Statistical Association</li>
        <li>Journal of Machine Learning Research</li>
        <li>Bernoulli</li>
        <li>Statistica Sinica</li>
        <li>Statistics and Computing</li>
        <li>Journal of Multivariate Analysis</li>
        <li>Computational Statistics &amp; Data Analysis</li>
        <li>International Conference on Learning Representations (ICML)</li>
        <li>Neural Information Processing Systems (NeurIPS)</li>
      </ul>
    </section>
  </div>

  <section aria-labelledby="invited-talks">
    <h2 id="invited-talks">Invited Talks</h2>
    <ul class="cv-talks">
      {% for talk in page.talks %}
        <li>
          <span class="cv-date">{{ talk[0] }}</span>
          <span>{{ talk[1] | escape_once }}</span>
          <span class="cv-location">{{ talk[2] | escape_once }}</span>
        </li>
      {% endfor %}
    </ul>
  </section>
  <a class="cv-top" href="#main">Back to top ↑</a>
</div>
