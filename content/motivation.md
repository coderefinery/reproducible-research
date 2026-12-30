# Motivation

```{objectives}
- Understand why we are talking about reproducibility in this workshop
```

```{instructor-note}
- 10 min teaching/discussion
```

```{figure} img/research_comic_phd.gif
:alt: Research comic
:width: 100%
```

```{admonition} A scary anecdote
- A group of researchers obtain great results and submit their work to a high-profile journal.
- Reviewers ask for new figures and additional analysis.
- The researchers start working on revisions and generate modified figures, but find inconsistencies with old figures.
- The researchers can't find some of the data they used to generate the original results, and
  can't figure out which parameters they used when running their analyses.
- The manuscript is still languishing in the drawer ...
```

---

## Why talking about reproducible research?

A 2016
[survey](http://www.nature.com/news/1-500-scientists-lift-the-lid-on-reproducibility-1.19970)
in Nature revealed that irreproducible experiments are a problem across all
domains of science:

```{figure} img/reproducibility_nature.jpg
:alt: reproduciblity Nature
:width: 100%
```

This study is now few years old but the highlighted problem did not get
smaller.

---

## Levels of reproducibility

A published article is like the top of a pyramid. It rests on multiple
levels, each contributing to its reproducibility.

```{figure} img/repro-pyramid.png
:alt: Reproducibility pyramid
:width: 100%
```

[Steeves, Vicky (2017) in "Reproducibility Librarianship," Collaborative Librarianship: Vol. 9: Iss. 2, Article 4.
Available at: https://digitalcommons.du.edu/collaborativelibrarianship/vol9/iss2/4]

This also means that you can think about it from the beginning of your research life cycle!

```{admonition} FAIR principles for research data and software (FAIR4RS)
Reproducibility is closely connected to the **FAIR principles** — making
research outputs **Findable**, **Accessible**, **Interoperable**, and
**Reusable** — originally defined for research data
([Wilkinson et al., 2016](https://doi.org/10.1038/sdata.2016.18)) and
adapted specifically for research software by the FAIR4RS Working Group
([Chue Hong et al., 2022](https://doi.org/10.15497/RDA00068);
[Barker et al., 2022](https://doi.org/10.1038/s41597-022-01710-x)):

- **Findable**: assign persistent identifiers (such as DOIs via Zenodo
  releases), clear version tags, and descriptive metadata (`README`,
  `CITATION.cff`) so others can locate your code and data.
- **Accessible**: store code, data, and releases in repositories using
  standard protocols with clear access conditions.
- **Interoperable**: use standard file formats, explicit dependency
  specifications, documented workflows, and containers so components can
  work together across systems.
- **Reusable**: include a clear license, clean project structure, modular
  code or packages, tests, and documentation so others (and your future
  self) can understand, run, and build upon your work.

Note that **FAIR does not necessarily mean open**: sensitive or restricted
data can still be FAIR when metadata and access procedures are clearly
documented, while publicly posted code without documentation, dependency
information, or a license is not FAIR. For more on licensing, citation, and
sharing research software, see the CodeRefinery
[Social coding](https://coderefinery.github.io/social-coding/) lesson.
```

---

````{discussion} Discuss in collaborative document or with your team members
```markdown
- What are your experiences re-running or adjusting a script or a figure you
  created few months ago?
  - ...
  - ...
  - (share your experience)

- Have you continued working from a previous student's
  script/code/plot/notebook? What were the biggest challenges?
  - ...
  - ...
  - (share your experience, but constructively)
````

```{keypoints}
- Without reproducibility in scientific computing, everyone would have to start a new project / code from scratch.
```