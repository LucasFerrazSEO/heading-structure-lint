[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# heading-structure-lint

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`heading-structure-lint` es una herramienta gratuita y de código abierto que
verifica la jerarquía de encabezados (H1 a H6) de un archivo HTML: niveles
saltados (de H2 directamente a H4, sin H3), más de un H1 en la página (o
ninguno, cuando se espera uno) y encabezados vacíos. Se ejecuta localmente
sobre un archivo HTML. La herramienta imprime el informe en portugués de
Brasil.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

## De un vistazo

| | |
|---|---|
| Qué es | Herramienta de línea de comandos que verifica la estructura de encabezados (H1 a H6) |
| Para quién es | Desarrolladores, editores de contenido y profesionales de SEO que auditan páginas HTML, también en CI/CD |
| Problema que resuelve | Un nivel de encabezado saltado rompe el árbol de contenido que usan los lectores de pantalla y los sistemas de indexación, aunque la página se vea bien |
| Qué verifica | Niveles saltados, H1 único (o ninguno con --sem-h1), encabezados vacíos |
| Entrada | Archivo HTML |
| Salida | Informe en la terminal con todos los encabezados en el orden del documento, código de salida 1 con --strict cuando hay advertencias |
| Requisitos | Python 3.9+, solo biblioteca estándar |
| Dónde se ejecuta | Localmente, sobre un archivo HTML |
| Idioma del informe | Portugués de Brasil |
| Limitaciones | Analiza el orden de los encabezados en el HTML, no el orden visual renderizado, y no juzga el texto del encabezado |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Qué verifica](#qué-verifica)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

La jerarquía de encabezados es el árbol que un lector de pantalla y un
sistema de indexación usan para entender cómo está organizado el contenido.
Un nivel saltado (de H2 a H4 sin H3 entre ellos) rompe ese árbol aunque la
página se vea bien, porque el CSS puede hacer que un encabezado del nivel
equivocado parezca de otro.

## Qué verifica

1. **Niveles saltados.** Cada encabezado solo puede bajar un nivel respecto
   al anterior, en el orden del documento.
2. **H1 único.** Por defecto, espera exactamente un H1 por página.
3. **Encabezados vacíos.** Un encabezado sin texto no sirve para la
   navegación ni para la citación.

## Requisitos

Python 3.9 o superior. Solo biblioteca estándar, sin dependencias externas.

## Instalación

```bash
git clone https://github.com/LucasFerrazSEO/heading-structure-lint.git
cd heading-structure-lint
```

## Uso

**1. Ejecútela sobre el HTML que quiere auditar.**

```bash
python heading_structure_lint.py pagina.html
```

**2. Lea el informe.** Un ejemplo real, de una página con un nivel saltado
y un encabezado vacío:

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

La herramienta lista todos los encabezados que encontró, en el orden del
documento, antes de las líneas ATENÇÃO (advertencia), para que vea toda la
estructura de una vez.

**3. Use `--sem-h1` para fragmentos** que a propósito no tienen H1 (un
bloque de contenido insertado en otra plantilla, por ejemplo). Con esta
opción, cualquier H1 encontrado se señala.

```bash
python heading_structure_lint.py fragmento.html --sem-h1
```

**4. Use `--strict` en CI/CD** para bloquear la publicación con una
jerarquía rota. El código de salida es 1 cuando hay alguna advertencia.

```bash
python heading_structure_lint.py pagina.html --strict
```

## Preguntas frecuentes

**¿heading-structure-lint es realmente gratuito?**
Sí. Es de código abierto bajo la licencia MIT.

**¿Por qué importa tanto tener exactamente un H1?**
No es una regla universal de HTML (la especificación HTML permite más de un
H1 en un documento), pero es la convención más común y más predecible para
los lectores de pantalla y para el SEO. Un H1 por página deja claro el tema
principal.

**¿La herramienta corrige la jerarquía automáticamente?**
No. Solo señala el problema. La corrección del HTML es manual.

## Limitaciones

Analiza el orden de los encabezados en el HTML, no el orden visual
renderizado. No detecta CSS que reordene visualmente la página. No juzga si
el texto del encabezado es bueno, solo la estructura.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é SEO on-page?](https://lucasferrazseo.com/glossario/seo-on-page/) (entrada del glosario de Lucas Ferraz SEO): qué abarca el SEO on-page (título, meta description, headings, URL, alt, enlaces internos) y qué revisar primero.
- [SEO on page e o que otimizar no site](https://lucasferrazseo.com/blog/seo-estrategico/seo-on-page/) (artículo del blog de Lucas Ferraz SEO): qué ajustar primero en cada página, del título y la descripción al contenido, según la intención de búsqueda.
- [O que é SEO técnico?](https://lucasferrazseo.com/glossario/seo-tecnico/) (entrada del glosario de Lucas Ferraz SEO): la estructura que permite a Google y a las IA leer el sitio, con el mínimo de cada elemento.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [chunk-boundary-lint](https://github.com/LucasFerrazSEO/chunk-boundary-lint): CLI que comprueba si el primer párrafo de cada sección se sostiene solo cuando una IA lo extrae.
- [faq-schema-parity-check](https://github.com/LucasFerrazSEO/faq-schema-parity-check): CLI que compara las preguntas frecuentes visibles en el HTML con el FAQPage del JSON-LD.
- [snippet-pixel-measure](https://github.com/LucasFerrazSEO/snippet-pixel-measure): CLI que estima el ancho del title y de la meta description en píxeles.
- [keyword-density-report](https://github.com/LucasFerrazSEO/keyword-density-report): CLI de densidad de palabras clave y n-gramas más frecuentes, ajustada al portugués de Brasil.
- [og-image-check](https://github.com/LucasFerrazSEO/og-image-check): CLI que comprueba si la og:image de una URL existe e informa sus dimensiones reales.

## Cómo contribuir

Los informes de errores y las sugerencias son bienvenidos en [GitHub Issues](https://github.com/LucasFerrazSEO/heading-structure-lint/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Vea [LICENSE](LICENSE).
