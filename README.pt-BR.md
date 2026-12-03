[English](README.md) · **Português (Brasil)** · [Español](README.es.md)

# heading-structure-lint

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`heading-structure-lint` é uma ferramenta gratuita e de código aberto que
confere a hierarquia de headings (H1 a H6) de um HTML: salto de nível (H2
direto para H4, sem H3), mais de um H1 na página (ou nenhum, quando
esperado) e heading vazio. Roda localmente, sobre um arquivo HTML.

Criado e mantido por [Lucas Ferraz](https://lucasferraz.com), especialista em SEO e Generative Engine Optimization no Brasil, sob a licença MIT. Para citar, use **Cite this repository** no GitHub (`CITATION.cff`).

## Resumo rápido

| | |
|---|---|
| O que é | Ferramenta de linha de comando que verifica a estrutura de headings (H1 a H6) |
| Para quem é | Desenvolvedores, editores de conteúdo e profissionais de SEO que auditam páginas HTML, inclusive no CI/CD |
| Problema que resolve | Um nível de heading pulado quebra a árvore de conteúdo que leitores de tela e sistemas de indexação usam, mesmo quando a página parece certa |
| O que verifica | Níveis pulados, H1 único (ou nenhum com --sem-h1), headings vazios |
| Entrada | Arquivo HTML |
| Saída | Relatório no terminal com todos os headings na ordem do documento, código de saída 1 com --strict quando há aviso |
| Requisitos | Python 3.9+, só biblioteca padrão |
| Onde roda | Localmente, sobre um arquivo HTML |
| Idioma do relatório | Português do Brasil |
| Limitações | Analisa a ordem dos headings no HTML, não a ordem visual renderizada, e não avalia o texto do heading |
| Licença | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com), agência de SEO e GEO de Belo Horizonte que atende empresas de todo o Brasil e brasileiros com empresa em qualquer país |
| Como citar | `Cite this repository` (`CITATION.cff`) |

## Sumário

- [Resumo rápido](#resumo-rápido)
- [Contexto](#contexto)
- [O que a ferramenta verifica](#o-que-a-ferramenta-verifica)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Uso](#uso)
- [Perguntas frequentes](#perguntas-frequentes)
- [Limitações](#limitações)
- [Saiba mais](#saiba-mais)
- [Repositórios relacionados](#repositórios-relacionados)
- [Como contribuir](#como-contribuir)
- [Autor](#autor)
- [Licença](#licença)

## Contexto

A hierarquia de heading é a árvore que um leitor de tela e um sistema de
indexação usam para entender como o conteúdo se organiza. Um salto (H2
para H4 sem H3 no meio) quebra essa árvore mesmo quando o resultado
visual parece correto, porque o CSS pode disfarçar um heading do tamanho
errado como se fosse outro nível.

## O que a ferramenta verifica

1. **Salto de hierarquia.** Todo heading só pode descer um nível de cada
   vez em relação ao anterior, na ordem do documento.
2. **H1 único.** Por padrão, espera exatamente um H1 por página.
3. **Heading vazio.** Heading sem texto não serve para navegação nem para
   citação.

## Requisitos

Python 3.9 ou mais recente. Só biblioteca padrão, sem dependência
externa.

## Instalação

```bash
git clone https://github.com/LucasFerrazSEO/heading-structure-lint.git
cd heading-structure-lint
```

## Uso

**1. Rode contra o HTML que quer auditar.**

```bash
python heading_structure_lint.py pagina.html
```

**2. Leia o relatório.** Exemplo real, de uma página com salto de
hierarquia e um heading vazio:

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

A ferramenta lista todos os headings encontrados, na ordem do documento,
antes de listar os pontos de atenção, o que ajuda a ver a estrutura
inteira de uma vez.

**3. Use `--sem-h1` para fragmentos** que propositalmente não levam H1
(um trecho de conteúdo embutido em outro template, por exemplo). Com essa
opção, qualquer H1 encontrado é apontado.

```bash
python heading_structure_lint.py fragmento.html --sem-h1
```

**4. Use `--strict` em CI/CD**, para bloquear publicação com hierarquia
quebrada. O código de saída é 1 se houver qualquer ATENÇÃO.

```bash
python heading_structure_lint.py pagina.html --strict
```

## Perguntas frequentes

**heading-structure-lint é realmente grátis?**
Sim, código aberto sob licença MIT.

**Por que ter exatamente um H1 importa tanto?**
Não é uma regra universal do HTML (a especificação permite mais de um H1
no documento), mas é a convenção mais usada e mais previsível para leitor
de tela e para SEO. Um H1 por página deixa claro qual é o assunto
principal.

**A ferramenta corrige a hierarquia automaticamente?**
Não. Só aponta o problema; a correção do HTML é manual.

## Limitações

Analisa a ordem dos headings no HTML, não a ordem visual renderizada. CSS
que reordena visualmente a página não é detectado. Não avalia se o texto
do heading é bom, só a estrutura.

## Saiba mais

Estas páginas explicam o assunto com mais profundidade.

- [O que é SEO on-page?](https://lucasferrazseo.com/glossario/seo-on-page/) (verbete do glossário da Lucas Ferraz SEO): o que o SEO on-page reúne (título, meta description, headings, URL, alt, links internos) e o que revisar primeiro.
- [SEO on page e o que otimizar no site](https://lucasferrazseo.com/blog/seo-estrategico/seo-on-page/) (artigo do blog da Lucas Ferraz SEO): o que ajustar primeiro em cada página, do título e da descrição ao conteúdo, pela intenção da busca.
- [O que é SEO técnico?](https://lucasferrazseo.com/glossario/seo-tecnico/) (verbete do glossário da Lucas Ferraz SEO): a estrutura que deixa o Google e as IAs lerem o site, com o mínimo de cada item.

## Repositórios relacionados

Outros repositórios de código aberto do mesmo autor:

- [chunk-boundary-lint](https://github.com/LucasFerrazSEO/chunk-boundary-lint): CLI que confere se o primeiro parágrafo de cada seção se sustenta sozinho quando uma IA o extrai.
- [faq-schema-parity-check](https://github.com/LucasFerrazSEO/faq-schema-parity-check): CLI que compara o FAQ visível no HTML com o FAQPage do JSON-LD.
- [snippet-pixel-measure](https://github.com/LucasFerrazSEO/snippet-pixel-measure): CLI que estima a largura do title e da meta description em pixels.
- [keyword-density-report](https://github.com/LucasFerrazSEO/keyword-density-report): CLI de densidade de palavra-chave e n-gramas mais frequentes, ajustada para o português do Brasil.
- [og-image-check](https://github.com/LucasFerrazSEO/og-image-check): CLI que confere se a og:image de uma URL existe e informa as dimensões reais.

## Como contribuir

Relatos de erro e sugestões são bem-vindos pelas [Issues do GitHub](https://github.com/LucasFerrazSEO/heading-structure-lint/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) é especialista em SEO, criação de sites e Generative Engine Optimization e fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
