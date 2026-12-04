---
layout: page
title: "Community"
---
## Research-inspired game

Head to <a href="https://sudocuble.com" target="_blank" rel="noopener noreferrer">sudocuble.com</a> for your daily sudoku-on-a-cube puzzle that was inspired by our research of correlations on networks.

<br>

## Ethical Reporting

### Incorrect citations for Springer Nature articles

In 2025, while checking the proofs prior to publication of one of our recent works, I realized something was off in automatically generated references in my bibliography. With a bit of digging, I realized that the problem is systematic, and affect all online-only Springer Nature articles (those using article numbers), leading to an incredible number of incorrect references in the scientific literature. In particular Article Number 1s were accidentally getting references instead of other articles, most probably due to an error in the SpringerLink API. The issue has most probably been around since 2011 and affects millions of authors.

<figure style='display: table'>
  <img src="assets/img/nature_communications_crossref_2025_individual.png" alt="Incorrect citation example" style='max-width: 400px'>
  <figcaption style='display: table-caption; caption-side: bottom;'>
    Example of citation count histogram of Nature Communications Vol. 16 (volume of year 2025). Comparison articles were published on same day as Article #1
  </figcaption>
</figure>


Read about it at [Retraction Watch](https://retractionwatch.com/2025/11/11/bug-in-springer-nature-metadata-may-be-causing-significant-systemic-citation-inflation/){:target="_blank" rel="noopener noreferrer"}, [Chemistry World](https://www.chemistryworld.com/news/why-are-the-first-papers-of-some-online-only-journals-cited-significantly-more/4022504.article){:target="_blank" rel="noopener noreferrer"}, [Il Foglio](https://www.ilfoglio.it/scienza/2025/11/21/news/un-piccolo-fraintendimento-puo-alterare-la-distribuzione-delle-citazioni-scientifiche-su-scala-globale-8346325/){:target="_blank" rel="noopener noreferrer"} (IT), or see the details on [SciRate](https://scirate.com/arxiv/2511.01675){:target="_blank" rel="noopener noreferrer"} or [arXiv](https://arxiv.org/abs/2511.01675){:target="_blank" rel="noopener noreferrer"}.

In March 2026, Crossref updated their reference matching algo in order to accomodate this error. See [their post on it here.](https://community.crossref.org/t/improving-our-reference-matching-strategy-to-reduce-incorrect-citation-links/15417){:target="_blank" rel="noopener noreferrer"}


### Security vulnerability

In 2024, I exploited a technical vulnerability to siphon funds from one account to another on the cryptocurrency exchange Kraken. I analyzed and reported the critical security vulnerability.

<br>

## Invited talks

{% for section in site.data.cv.invitedtalks %}
- {{ section.title }}  
  {{ section.description }}
{% endfor %}

<br>

## Contributed talks

{% for section in site.data.cv.contributedtalks %}
- {{ section.title }}  
  {{ section.description }}
{% endfor %}

<br>

## Committee, Jury memberships

{% for committee in site.data.committees %}
- {{ committee.name }} - {{ committee.role }} ({{ committee.year }}){% if committee.organization %}, {{ committee.organization }}{% endif %}
{% endfor %}

<br>

## Peer review

In general, I aim at reviewing at least as many articles as I published. In the spirit of transparency (and due to the lack of a commonly used peer review tracking system), I am tracking my review activity here.

### Journals

{% for journal in site.data.peer_review.journals %}
- {{ journal.journal }}: {% for review in journal.reviews %}{{ review.year }}{% if review.count > 1 %} (×{{ review.count }}){% endif %}{% unless forloop.last %}, {% endunless %}{% endfor %}
{% endfor %}

### Conferences and Workshops

{% for conf in site.data.peer_review.conferences %}
- {{ conf.name }} - {{ conf.role }} ({{ conf.year }})
{% endfor %}

### Grants

{% for grant in site.data.peer_review.grants %}
- {{ grant.name }} - {{ grant.role }} ({{ grant.year }})
{% endfor %}
