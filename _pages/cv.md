---
layout: archive
title: "CV"
permalink: /cv/
redirect_from:
  - /resume

# This page follows the PDF CV (academia_resume.typ) but leaves out what the
# site already shows elsewhere: research profile, key figures and software (homepage),
# projects (/portfolio/), teaching and supervision (/teaching/), publications.
# Open-source software is on the homepage. Awards come from _data/awards.yml.
cv_pdf: "/files/CV_Jin.pdf"
# Header band: lead line and download button (_includes/page-band.html)
lead: "Postdoctoral Researcher, Electrical Energy Systems group, Eindhoven University of Technology"
actions:
  - label: "Download full CV (PDF)"
    url: /files/CV_Jin.pdf
    icon: "fas fa-file-arrow-down"
    download: true
subtitle: "Postdoctoral Researcher, Electrical Energy Systems group, Eindhoven University of Technology"

# ── Academic positions (most recent first) ───────────────────────
positions:
  - period: "01/2024 – present"
    role: "Postdoctoral Researcher"
    place: "Electrical Energy Systems (EES) group, Department of Electrical Engineering, Eindhoven University of Technology, Eindhoven (NL)"
    bullets:
      - "Task leader in the RVO-MOOI projects <strong>ORKEST</strong> (with Stedin) and <strong>NO-GIZMOS</strong> (with Enexis) on grid congestion management; leader of the optimization module (Result 4) of ORKEST."
      - "Co-supervision of %N_PHD% PhD students and supervision of %N_MSC% MSc theses; co-lecturer of <em>Electricity Markets: Modeling and Optimization</em>."
      - "Task leader (Tasks 2.3 and 4.2) in the Erasmus+ project <strong>SG-SKILL</strong>; member of the EES group's strategic funding task force; proposal writing."
  - period: "03/2023 – 07/2023"
    role: "Visiting PhD Researcher"
    grant: "Erasmus+ Campus World grant"
    place: "Electrical Energy Systems group, Eindhoven University of Technology, Eindhoven (NL)"
    note: "Host: <a href='https://www.tue.nl/en/research/researchers/christina-papadimitriou' target='_blank' rel='noopener noreferrer'>Dr. Christina Papadimitriou</a>. Output: battery degradation as a KPI for multi-objective optimization."
  - period: "03/2022 – 09/2022"
    role: "Visiting PhD Researcher"
    grant: "Erasmus+ Campus World grant"
    place: "DTU Energy, Technical University of Denmark, Copenhagen (DK)"
    note: "Host: <a href='https://orbit.dtu.dk/en/persons/henrik-lund-frandsen/' target='_blank' rel='noopener noreferrer'>Prof. Henrik Lund Frandsen</a>; co-host: <a href='https://orbit.dtu.dk/en/persons/rafael-nogueira-nakashima/' target='_blank' rel='noopener noreferrer'>Dr. Rafael Nogueira Nakashima</a>. Output: thermo-electrochemical modelling of alkaline electrolysis."

# %N_PHD% and %N_MSC% in a bullet are filled in from the supervision lists on
# _pages/teaching.md (TU/e entries only), so the two pages always agree.

# ── Education (most recent first) ────────────────────────────────
education:
  - period: "10/2020 – 03/2024"
    degree: "Ph.D. in Energy Systems"
    place: "Department of Industrial Engineering and Mathematical Sciences, Università Politecnica delle Marche, Ancona (IT)"
    thesis: "Energy storage in multi-energy carrier communities: Li-ion batteries and hydrogen multi-physical details for integration into the planning stage"
    thesis_url: "https://tesidottorato.depositolegale.it/handle/20.500.14242/307237"
    note: "Supervisor: <a href='https://www.univpm.it/Entra/Engine/RAServePG.php/P/320710010421/idsel/590/docname/GABRIELE%20COMODI' target='_blank' rel='noopener noreferrer'>Prof. Gabriele Comodi</a>. <strong>Finalist, AIMSEA best PhD thesis award (selected 2025).</strong>"
  - period: "09/2017 – 10/2019"
    degree: "M.Sc. in Mechanical Engineering"
    grade: "110/110 cum laude"
    place: "Università Politecnica delle Marche, Ancona (IT)"
    thesis: "Feasibility study and preliminary design of an offshore wind farm in the Mediterranean Sea: Wind resource assessment"
    note: "Supervisor: Prof. Renato Ricci"
  - period: "09/2014 – 07/2017"
    degree: "B.Sc. in Mechanical Engineering"
    grade: "106/110"
    place: "Università Politecnica delle Marche, Ancona (IT)"
    thesis: "Sensitivity analysis of a blind processing method for continuous scanning laser Doppler vibrometry"
    note: "Supervisor: Prof. Paolo Castellini; co-supervisors: Prof. Milena Martarelli, Prof. Paolo Chiariotti"

# ── Academic service and outreach ────────────────────────────────
organization:
  - "Co-organizer and chair of the workshop <a href='https://ees-tue.github.io/congestion-management-nl/home/' target='_blank' rel='noopener noreferrer'><em>Congestion Management in the Netherlands 2025</em></a>, TU/e."
  - "EIRES (Eindhoven Institute for Renewable Energy Systems) representative at the EU Sustainable Energy Week (EUSEW) Energy Fair 2026."
  - "Member of the strategic Intelligent Energy Systems monitoring task force of the EES group, TU/e."
reviewer_journals:
  - IEEE Transactions on Smart Grid
  - IEEE Transactions on Intelligent Transportation Systems
  - IEEE Systems Journal
  - Applied Energy
  - Energy Conversion and Management
  - Journal of Energy Storage
  - Sustainable Energy, Grids and Networks
  - Sustainability
reviewer_conferences:
  - IEEE ISGT Europe
  - IEEE PowerTech
  - SEST
  - ECOS
outreach: "Speaker at 20+ venues for academic, industrial and general audiences, incl. Enlit Europe, EUSEW and DTU Wind and Energy Systems. See <a href='/talks/'>events and talks</a>."
memberships:
  - "IEEE Power &amp; Energy Society (since 2024)"
  - "Italian Association of Turbomachinery and Energy Systems, AIMSEA (2020 – 2024)"
  - "Order of Engineers, Italy (2020 – 2024)"
  - "SAE International (2018 – 2019)"

# ── Funding schemes involved (as in the PDF) ─────────────────────
# name: shown as a link to url; note: short context (projects, role)
funding_schemes:
  - name: "Horizon Europe, Cluster 5"
    url: "https://research-and-innovation.ec.europa.eu/funding/funding-opportunities/funding-programmes-and-open-calls/horizon-europe/cluster-5-climate-energy-and-mobility_en"
    note: "Climate, energy and mobility (EU)"
  - name: "RVO MOOI"
    url: "https://www.rvo.nl/subsidies-financiering/mooi"
    note: "Netherlands Enterprise Agency; ORKEST and NO-GIZMOS"
  - name: "NWO Take-off"
    url: "https://www.nwo.nl/en/researchprogrammes/take-off"
    note: "Dutch Research Council, valorisation"
  - name: "CETPartnership"
    url: "https://cetpartnership.eu/"
    note: "Clean Energy Transition Partnership (EU)"
  - name: "Driving Urban Transitions (DUT)"
    url: "https://dutpartnership.eu/calls/dut-call-2026#documents-1249"
    note: "DUT Partnership, call 2026"

# ── Technical skills ─────────────────────────────────────────────
# Abbreviations use <abbr class="tip" tabindex="0" data-tip="..."> so the
# tooltip also works on touch screens and with keyboard focus.
skills:
  - title: "Energy Systems & Multi-Physics Modeling"
    items:
      - label: "System-level simulation"
        text: "Multi-physics modeling of <abbr class='tip' tabindex='0' data-tip='Power-to-Hydrogen: converting electrical power into hydrogen via electrolysis'>P2H</abbr> systems, alkaline electrolyzers and lithium-ion batteries (electrochemical modeling and degradation analysis)."
      - label: "Power systems analysis"
        text: "Transmission and distribution power flow (<abbr class='tip' tabindex='0' data-tip='Optimal Power Flow: optimization of power generation and network flows'>OPF</abbr>), grid congestion management and DER asset management."
      - label: "Thermodynamic assessment"
        text: "Fluid property modeling with <strong>CoolProp</strong>, <strong>REFPROP</strong> and <strong>Cantera</strong>."
  - title: "Optimization & Mathematical Modeling"
    items:
      - label: "Paradigms"
        text: "LP, MILP, <abbr class='tip' tabindex='0' data-tip='Mixed-Integer Conic Programming: convex non-linear problems with integer decisions'>MICP</abbr> and bilevel optimization."
      - label: "Applications"
        text: "Planning and scheduling of complex energy networks."
      - label: "Solvers"
        text: "<strong>Gurobi</strong>, <strong>CPLEX</strong>, <strong>MOSEK</strong>, <strong>HiGHS</strong> and <strong>Ipopt</strong>."
  - title: "AI, Machine Learning & Data Science"
    items:
      - label: "Data science pipeline"
        text: "Exploratory data analysis, feature engineering, dimensionality reduction and end-to-end ML pipelines."
      - label: "AI for energy"
        text: "<abbr class='tip' tabindex='0' data-tip='Graph Neural Networks: deep learning on graph-structured data such as power grids'>GNNs</abbr> for optimization; supervised and unsupervised learning for load, weather and price forecasting."
      - label: "Explainability"
        text: "Model interpretation with <strong>SHAP</strong> and <strong>LIME</strong> for stakeholder reporting."
  - title: "Mechanical Design & Prototyping"
    items:
      - label: "CAD"
        text: "3D modeling in <strong>SolidWorks</strong> and <strong>Solid Edge</strong>; 2D drafting in <strong>AutoCAD</strong> and <strong>Rhinoceros</strong>."
      - label: "CFD"
        text: "<strong>Ansys Fluent</strong> and <strong>STAR-CCM+</strong>."
      - label: "Workshop"
        text: "CNC programming, manual machining and milling, carbon-fiber lamination."
  - title: "Programming & Software Engineering"
    items:
      - label: "Python"
        text: "Pandas, NumPy, SciPy, PyTorch, Pyomo, GeoPandas."
      - label: "Visualization"
        text: "<strong>Plotly</strong>, <strong>Seaborn</strong> and <strong>Streamlit</strong> dashboards."
      - label: "DevOps"
        text: "<strong>Git/GitHub</strong>, <strong>Docker</strong>/<strong>Podman</strong>, <strong>GitHub Actions</strong>, <strong>MLflow</strong> experiment tracking and <strong>Sphinx</strong> documentation."

# ── Languages and certificates ───────────────────────────────────
# flag: ISO country code for the flag icon (flag-icons library)
languages:
  - language: "Chinese"
    flag: "cn"
    level: "Native"
  - language: "Italian"
    flag: "it"
    level: "Native"
  - language: "English"
    flag: "gb"
    level: "C1, professional working language"
  - language: "Dutch"
    flag: "nl"
    level: "A2, learning"
certificates:
  - year: "2022"
    text: "<strong>Cambridge C1 Advanced (CAE)</strong>, English"
  - year: "2019"
    text: "<strong>Cambridge B2 First (FCE)</strong>, English"
  - year: "2019"
    text: "<strong>Professional engineering licence</strong> (Abilitazione all'esercizio della professione di Ingegnere, Sezione A), Italy"

# ── References ───────────────────────────────────────────────────
references:
  - name: "Dr. Nikolaos Paterakis"
    url: "https://www.tue.nl/en/research/researchers/nikolaos-paterakis"
    affiliation: "Electrical Energy Systems group, Eindhoven University of Technology (NL)"
    relation: "Postdoctoral supervisor for NO-GIZMOS (2024 – 2025)"
  - name: "Dr. Phuong Nguyen"
    url: "https://www.tue.nl/en/research/researchers/phuong-nguyen"
    affiliation: "Electrical Energy Systems group, Eindhoven University of Technology (NL)"
    relation: "Postdoctoral supervisor for ORKEST (2025 – present)"
  - name: "Dr. Christina Papadimitriou"
    url: "https://www.tue.nl/en/research/researchers/christina-papadimitriou"
    affiliation: "Electrical Energy Systems group, Eindhoven University of Technology (NL)"
    relation: "Postdoctoral supervisor for SG-SKILL (2026 – present); host of PhD visit (2023)"
  - name: "Prof. Gabriele Comodi"
    url: "https://www.univpm.it/Entra/Engine/RAServePG.php/P/320710010421/idsel/590/docname/GABRIELE%20COMODI"
    affiliation: "Dept. of Industrial Engineering and Mathematical Sciences, Università Politecnica delle Marche (IT)"
    relation: "PhD supervisor (2020 – 2024)"
  - name: "Dr. Rafael Nogueira Nakashima"
    url: "https://orbit.dtu.dk/en/persons/rafael-nogueira-nakashima/"
    affiliation: "DTU Energy, Technical University of Denmark (DK)"
    relation: "Co-host of PhD visit (2022)"
---

<style>
  /* Flag icons (flag-icons 7.2.3, MIT), self-hosted in /assets/vendor/flags/.
     Add the SVG there when a new flag code is used above. */
  .fi { display: inline-block; width: 1.333333em; line-height: 1em; position: relative;
        background-size: contain; background-position: 50%; background-repeat: no-repeat; }
  .fi::before { content: "\00a0"; }
  {% for l in page.languages %}.fi-{{ l.flag }} { background-image: url("{{ '/assets/vendor/flags/' | append: l.flag | append: '.svg' | relative_url }}"); }
  {% endfor %}

  /* All rules are scoped to .cv so they don't affect other pages */
  .cv {
    /* Colors follow the shared tokens in _sass/layout/_academic.scss */
    --muted: var(--ac-muted);
    --border: var(--ac-line);
    --accent: var(--ac-accent);
    --panel: var(--ac-panel);
  }


  /* Date column + content (positions, education, projects, awards) */
  .cv-timeline { list-style: none; margin: 0 0 1rem; padding: 0; }
  .cv-timeline > li {
    display: grid;
    grid-template-columns: 9.5rem 1fr;
    gap: 1rem;
    padding: 0.6rem 0;
    border-bottom: 1px solid var(--border);
    line-height: 1.45;
  }
  .cv-timeline > li:last-child { border-bottom: none; }
  .cv-timeline__date { color: var(--muted); font-size: 0.85em; white-space: nowrap; }
  .cv-timeline__title { font-weight: bold; }
  .cv-timeline__sub { font-size: 0.9em; }
  .cv-timeline__note { font-size: 0.82em; color: var(--muted); margin-top: 0.15rem; }
  .cv-timeline ul { margin: 0.3rem 0 0 1.1rem; padding: 0; font-size: 0.88em; }
  .cv-timeline ul li { margin-bottom: 0.2rem; }

  /* Plain compact lists */
  .cv-list { margin: 0 0 1rem 1.1rem; padding: 0; }
  .cv-list li { margin-bottom: 0.35rem; line-height: 1.45; }

  .cv-subhead { font-size: 0.95em; margin: 1rem 0 0.4rem; }

  /* Links to the projects and teaching pages */
  .cv-links { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 0.9rem; margin: 0.4rem 0 1.2rem; }
  .cv-link {
    display: flex; flex-direction: column; gap: 0.3rem;
    padding: 0.8rem 1rem;
    border: 1px solid var(--border);
    border-radius: 12px 3px 12px 3px;
    color: var(--ac-ink) !important;
    text-decoration: none !important;
    font-size: 0.88em;
    transition: box-shadow 0.2s ease, transform 0.2s ease;
  }
  .cv-link strong { color: var(--accent); }
  .cv-link span { color: var(--muted); line-height: 1.4; }
  .cv-link:hover { box-shadow: 4px 4px 0 0 var(--ac-accent-2); transform: translate(-2px, -2px); }

  /* Card grid shared by funding schemes, skills and references */
  .cv-cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 0.9rem; margin: 0.4rem 0 1.2rem; }
  .cv-card {
    padding: 0.8rem 1rem;
    border: 1px solid var(--border);
    border-radius: 12px 3px 12px 3px;
    background: var(--panel);
    font-size: 0.86em;
    line-height: 1.4;
    text-align: left;
  }

  /* Funding schemes: one card each, linked name and a short note */
  .cv-funding { list-style: none; padding: 0; }
  .cv-funding li { margin: 0; }
  .cv-funding a { font-weight: 600; }
  .cv-funding a .fa-arrow-up-right-from-square { font-size: 0.7em; margin-left: 0.2rem; opacity: 0.7; }
  .cv-funding span { display: block; color: var(--muted); font-size: 0.92em; }

  /* Technical skills: open cards, two or three per row */
  .cv-skills { grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); }
  .cv-skill h3 { margin: 0 0 0.5rem; font-size: 1em; line-height: 1.3; color: var(--accent); }
  .cv-skill ul { margin: 0 0 0 1.1rem; padding: 0; }
  .cv-skill li { margin-bottom: 0.4rem; text-align: left !important; }

  /* Accessible tooltips: hover, keyboard focus or tap */
  .cv abbr.tip {
    position: relative;
    text-decoration: none;
    border-bottom: 1px dotted var(--accent);
    color: var(--accent);
    cursor: help;
  }
  .cv abbr.tip::after {
    content: attr(data-tip);
    position: absolute;
    bottom: 135%;
    left: 50%;
    transform: translateX(-50%);
    width: max-content;
    max-width: 240px;
    padding: 0.35rem 0.6rem;
    border-radius: 6px;
    background: #333;
    color: #fff;
    font-size: 0.75em;
    font-weight: normal;
    line-height: 1.35;
    text-align: center;
    white-space: normal;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.2s;
    z-index: 10;
  }
  .cv abbr.tip:hover::after,
  .cv abbr.tip:focus::after { opacity: 1; }

  /* Languages with country flags */
  .cv-langs { display: flex; flex-wrap: wrap; gap: 0.5rem; list-style: none; margin: 0 0 0.8rem; padding: 0; }
  .cv-langs li {
    display: inline-flex;
    align-items: center;
    gap: 0.45rem;
    padding: 0.3rem 0.8rem 0.3rem 0.5rem;
    border: 1px solid var(--border);
    border-radius: 999px;
    font-size: 0.85em;
  }
  .cv-langs .fi { width: 1.35em; line-height: 1em; border-radius: 2px; box-shadow: 0 0 0 1px var(--border); }
  .cv-langs span { color: var(--muted); }

  /* References */
  .cv-ref a { font-weight: bold; }
  .cv-ref p { margin: 0.2rem 0 0 !important; text-align: left !important; }
  .cv-ref em { color: var(--muted); }

  @media (max-width: 600px) {
    .cv-timeline > li { grid-template-columns: 1fr; gap: 0.15rem; }
  }
</style>


<div class="cv" markdown="1">

## Academic positions

{% assign teaching_page = site.pages | where: "permalink", "/teaching/" | first %}
{% assign n_phd = teaching_page.phd_supervision | size | append: "" %}
{% assign n_msc = teaching_page.msc_supervision | where: "institution", "TU/e" | size | append: "" %}

<ul class="cv-timeline">
{% for x in page.positions %}
  <li>
    <div class="cv-timeline__date">{{ x.period }}</div>
    <div>
      <div class="cv-timeline__title">{{ x.role }}{% if x.grant %} <span class="cv-timeline__note">({{ x.grant }})</span>{% endif %}</div>
      <div class="cv-timeline__sub">{{ x.place }}</div>
      {% if x.bullets %}<ul>{% for b in x.bullets %}<li>{{ b | replace: "%N_PHD%", n_phd | replace: "%N_MSC%", n_msc }}</li>{% endfor %}</ul>{% endif %}
      {% if x.note %}<div class="cv-timeline__note">{{ x.note }}</div>{% endif %}
    </div>
  </li>
{% endfor %}
</ul>

## Education

<ul class="cv-timeline">
{% for x in page.education %}
  <li>
    <div class="cv-timeline__date">{{ x.period }}</div>
    <div>
      <div class="cv-timeline__title">{{ x.degree }}{% if x.grade %}<span style="font-weight:normal">, grade</span> {{ x.grade }}{% endif %}</div>
      <div class="cv-timeline__sub">{{ x.place }}</div>
      <div class="cv-timeline__sub">Thesis: <em>{% if x.thesis_url %}<a href="{{ x.thesis_url }}" target="_blank" rel="noopener noreferrer">{{ x.thesis }}</a>{% else %}{{ x.thesis }}{% endif %}</em></div>
      {% if x.note %}<div class="cv-timeline__note">{{ x.note }}</div>{% endif %}
    </div>
  </li>
{% endfor %}
</ul>

## Projects and teaching

<div class="cv-links">
  <a class="cv-link" href="{{ '/portfolio/' | relative_url }}">
    <strong><i class="fas fa-diagram-project" aria-hidden="true"></i> Research projects &rarr;</strong>
    <span>SG-SKILL, ORKEST, NO-GIZMOS, eNeuron and Italian ministry projects: role, partners and outputs.</span>
  </a>
  <a class="cv-link" href="{{ '/teaching/' | relative_url }}">
    <strong><i class="fas fa-chalkboard-user" aria-hidden="true"></i> Teaching and supervision &rarr;</strong>
    <span>Courses at TU/e and UNIVPM, lectures, MSc theses and PhD co-supervision.</span>
  </a>
</div>

<h2 id="funding">Funding schemes</h2>

<ul class="cv-funding cv-cards">
{% for f in page.funding_schemes %}
  <li class="cv-card"><a href="{{ f.url }}" target="_blank" rel="noopener noreferrer">{{ f.name }}<i class="fas fa-arrow-up-right-from-square" aria-hidden="true"></i></a>{% if f.note %}<span>{{ f.note }}</span>{% endif %}</li>
{% endfor %}
</ul>

<h2 id="awards">Awards and grants</h2>

{% include awards-timeline.html %}

## Academic service and outreach

<h3 class="cv-subhead">Organization and leadership</h3>
<ul class="cv-list">
{% for o in page.organization %}<li>{{ o }}</li>{% endfor %}
</ul>

<h3 class="cv-subhead">Reviewing</h3>
<ul class="cv-list">
  <li><strong>Journals:</strong> {{ page.reviewer_journals | join: ", " }}.</li>
  <li><strong>Conferences:</strong> {{ page.reviewer_conferences | join: ", " }}.</li>
</ul>

<h3 class="cv-subhead">Invited talks and dissemination</h3>
<ul class="cv-list"><li>{{ page.outreach }}</li></ul>

<h3 class="cv-subhead">Memberships</h3>
<ul class="cv-list"><li>{{ page.memberships | join: "; " }}.</li></ul>

## Technical skills

<div class="cv-skills cv-cards">
{% for group in page.skills %}
<section class="cv-skill cv-card">
  <h3>{{ group.title }}</h3>
  <ul>
  {% for item in group.items %}
    <li><strong>{{ item.label }}:</strong> {{ item.text }}</li>
  {% endfor %}
  </ul>
</section>
{% endfor %}
</div>

## Languages and certificates

<ul class="cv-langs">
{% for l in page.languages %}
  <li><span class="fi fi-{{ l.flag }}" role="img" aria-label="{{ l.language }}"></span><strong>{{ l.language }}</strong> <span>· {{ l.level }}</span></li>
{% endfor %}
</ul>

<ul class="cv-timeline">
{% for c in page.certificates %}
  <li><div class="cv-timeline__date">{{ c.year }}</div><div>{{ c.text }}</div></li>
{% endfor %}
</ul>

## References

<div class="cv-refs cv-cards">
{% for r in page.references %}
  <div class="cv-ref cv-card">
    <a href="{{ r.url }}" target="_blank" rel="noopener noreferrer">{{ r.name }}</a>
    <p>{{ r.affiliation }}</p>
    <p><em>{{ r.relation }}</em></p>
  </div>
{% endfor %}
</div>

</div>
