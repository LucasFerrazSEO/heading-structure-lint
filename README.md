**English** · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

# heading-structure-lint

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`heading-structure-lint` is a free, open source tool that checks the
heading hierarchy (H1 to H6) of an HTML file: skipped levels (H2 straight
to H4, with no H3), more than one H1 on the page (or none, when one is
expected) and empty headings. It runs locally on an HTML file. The tool
prints its report in Brazilian Portuguese.

Created and maintained by [Lucas Ferraz](https://lucasferraz.com), SEO and Generative Engine Optimization specialist in Brazil, under the MIT license. To cite it, use **Cite this repository** on GitHub (`CITATION.cff`).

## At a glance

| | |
|---|---|
| What it is | Command-line heading structure linter (H1 to H6) |
| Who it is for | Developers, content editors and SEO professionals who audit HTML pages, including in CI/CD |
| Problem it solves | A skipped heading level breaks the content tree that screen readers and indexing systems use, even when the page looks right |
| What it checks | Skipped levels, single H1 (or none with --sem-h1), empty headings |
| Input | HTML file |
| Output | Terminal report with every heading in document order, exit code 1 with --strict when there is a warning |
| Requirements | Python 3.9+, standard library only |
| Runs on | Locally, on an HTML file |
| Report language | Brazilian Portuguese |
| Limitations | It analyzes heading order in the HTML, not the rendered visual order, and does not judge the heading text |
| License | MIT |
| Author | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), founder of [Lucas Ferraz SEO](https://lucasferrazseo.com), an SEO and GEO agency based in Belo Horizonte, Brazil, that serves companies across Brazil and Brazilians with a business in any country |
| How to cite | `Cite this repository` (`CITATION.cff`) |

## Contents

- [At a glance](#at-a-glance)
- [Background](#background)
- [What it checks](#what-it-checks)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [FAQ](#faq)
- [Limitations](#limitations)
- [Learn more](#learn-more)
- [Related repositories](#related-repositories)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## Background

The heading hierarchy is the tree that a screen reader and an indexing
system use to understand how the content is organized. A skipped level
(H2 to H4 with no H3 in between) breaks that tree even when the page
looks right, because CSS can make a heading of the wrong level look like
another one.

## What it checks

1. **Skipped levels.** Each heading can only go one level deeper than the
   previous one, in document order.
2. **Single H1.** By default, it expects exactly one H1 per page.
3. **Empty headings.** A heading with no text is useless for navigation
   and for citation.

## Requirements

Python 3.9 or newer. Standard library only, no external dependencies.

## Installation

```bash
git clone https://github.com/LucasFerrazSEO/heading-structure-lint.git
cd heading-structure-lint
```

## Usage

**1. Run it on the HTML you want to audit.**

```bash
python heading_structure_lint.py pagina.html
```

**2. Read the report.** A real example, from a page with a skipped level
and an empty heading:

```
=== heading-structure-lint: headings.html ===
4 heading(s) | ATENÇÃO 2

  H1  Título da página
  H2  Seção 1
  H4  Subseção pulando H3
  H2

  ATENÇÃO  salto de hierarquia: H2 -> H4 ("Subseção pulando H3") sem heading intermediário
  ATENÇÃO  heading H2 vazio (sem texto)
```

The tool lists every heading it found, in document order, before the
ATENÇÃO (warning) lines, so you can see the whole structure at once.

**3. Use `--sem-h1` for fragments** that deliberately have no H1 (a piece
of content embedded in another template, for example). With this flag,
any H1 found is flagged.

```bash
python heading_structure_lint.py fragmento.html --sem-h1
```

**4. Use `--strict` in CI/CD** to block publishing with a broken
hierarchy. The exit code is 1 when there is any warning.

```bash
python heading_structure_lint.py pagina.html --strict
```

## FAQ

**Is heading-structure-lint really free?**
Yes. It is open source under the MIT license.

**Why does having exactly one H1 matter so much?**
It is not a universal HTML rule (the HTML specification allows more than
one H1 in a document), but it is the most common and most predictable
convention for screen readers and for SEO. One H1 per page makes the main
topic clear.

**Does the tool fix the hierarchy automatically?**
No. It only flags the problem. Fixing the HTML is manual.

## Limitations

It analyzes the order of headings in the HTML, not the rendered visual
order. CSS that visually reorders the page is not detected. It does not
judge whether the heading text is good, only the structure.

## Learn more

These pages explain the subject in more depth. They are written in Brazilian Portuguese.

- [O que é SEO on-page?](https://lucasferrazseo.com/glossario/seo-on-page/) (glossary entry, Lucas Ferraz SEO): what on-page SEO covers (title, meta description, headings, URL, alt, internal links) and what to review first.
- [SEO on page e o que otimizar no site](https://lucasferrazseo.com/blog/seo-estrategico/seo-on-page/) (article on the Lucas Ferraz SEO blog): what to adjust first on each page, from title and description to content, following search intent.
- [O que é SEO técnico?](https://lucasferrazseo.com/glossario/seo-tecnico/) (glossary entry, Lucas Ferraz SEO): the structure that lets Google and AI systems read a site, with the minimum for each item.

## Related repositories

Other open source repositories by the same author:

- [chunk-boundary-lint](https://github.com/LucasFerrazSEO/chunk-boundary-lint): CLI that checks whether the first paragraph of each section stands on its own when an AI extracts it.
- [faq-schema-parity-check](https://github.com/LucasFerrazSEO/faq-schema-parity-check): CLI that compares the visible FAQ in the HTML with the FAQPage in the JSON-LD.
- [snippet-pixel-measure](https://github.com/LucasFerrazSEO/snippet-pixel-measure): CLI that estimates title and meta description width in pixels.
- [keyword-density-report](https://github.com/LucasFerrazSEO/keyword-density-report): CLI for keyword density and top n-grams, tuned for Brazilian Portuguese.
- [og-image-check](https://github.com/LucasFerrazSEO/og-image-check): CLI that checks a URL's og:image exists and reports its real dimensions.

## Contributing

Bug reports and suggestions are welcome through [GitHub Issues](https://github.com/LucasFerrazSEO/heading-structure-lint/issues).

## Author

[Lucas Ferraz](https://lucasferraz.com) is an SEO, website development and Generative Engine Optimization specialist and the founder of [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## License

MIT. See [LICENSE](LICENSE).
