# Marmoraria Mundo das Rochas

![Hero — Marmoraria Mundo das Rochas](assets/img/hero-preview.jpg)

Site one-page para a **Marmoraria Mundo das Rochas** (Mauá – SP).  
Stack: HTML semântico + Tailwind CSS CDN + CSS/JS customizados puros.

---

## Estrutura de arquivos

```
MundodasRochas/
├── index.html
├── 404.html
├── robots.txt
├── sitemap.xml
├── llms.txt
├── README.md
├── .gitignore
└── assets/
    ├── styles.css          → tokens CSS, animações, componentes
    ├── app.js              → menu, scroll-reveal, GoatCounter
    ├── tailwind-config.js  → extensão de cores e fonte
    ├── logo.webp           → logotipo do cliente
    ├── video/
    │   └── HeroAnimadoMundodasRochas.mp4
    └── img/
        ├── area-gourmet.jpg
        ├── cozinha-com-ilha.jpg
        ├── cozinha-granito-preto.jpg
        ├── escadas-granito-claro.jpg
        ├── escadas-granito-escuro.jpg
        ├── lavatorio-marmore-travertino.jpg
        ├── og-image.jpg
        ├── favicon.ico          ← PENDENTE: gerar do logo
        ├── favicon-32x32.png    ← PENDENTE: gerar do logo
        ├── apple-touch-icon.png ← PENDENTE: gerar do logo
        └── site.webmanifest     ← PENDENTE: criar
```

---

## Seções

| # | Seção          | Âncora         |
|---|----------------|----------------|
| 1 | Navbar fixa    | —              |
| 2 | Hero (vídeo)   | `#hero`        |
| 3 | Materiais      | `#materiais`   |
| 4 | Projetos       | `#projetos`    |
| 5 | Sobre          | `#sobre`       |
| 6 | Avaliações     | `#avaliacoes`  |
| 7 | FAQ            | `#faq`         |
| 8 | Localização    | `#contato`     |
| 9 | Footer + Float | —              |

---

## Tecnologia

- **HTML5** semântico com landmarks e ARIA
- **Tailwind CSS** via CDN (v3) + config customizado
- **CSS** puro em `assets/styles.css` (tokens, layout, componentes)
- **JavaScript** puro em `assets/app.js` (sem dependências)
- **GoatCounter** para analytics sem cookies
- **Google Fonts** — Outfit (300–700)
- **JSON-LD** — `HomeAndConstructionBusiness` + `FAQPage`

---

## Design tokens

```css
--azul:        #1A3366   /* Cor principal */
--azul-escuro: #0F1E3C   /* Footer, hover */
--dourado:     #C5973A   /* Acento mineral */
--branco:      #FFFFFF
--cinza-claro: #F5F7FA   /* Fundo de seções alternadas */
--cinza-medio: #64748B   /* Textos secundários */
--preto-suave: #111827   /* Textos principais */

--font-display: 'Outfit', sans-serif
--radius-card:  12px
--radius-btn:   9999px (pill)
--section-py:   4.5rem
```

---

## Deploy e GoatCounter

**Deploy recomendado:** [Netlify](https://netlify.com), [Cloudflare Pages](https://pages.cloudflare.com) ou [GitHub Pages](https://pages.github.com) — todos gratuitos.

**Domínio próprio:** configure o domínio do cliente e atualize:
- `robots.txt` → URL do sitemap
- `sitemap.xml` → `<loc>`
- `index.html` → `canonical`, `og:url`, `og:image` e JSON-LD `url`
- Remover `<meta name="robots" content="noindex, nofollow">` de `index.html` e `404.html`

**GoatCounter:** o script está no `<head>` do `index.html`:
```html
<script data-goatcounter="https://teocode.goatcounter.com/count"
        async src="//gc.zgo.at/count.js"></script>
```

**Eventos de CTA rastreados:**

| Evento          | Localização                   |
|-----------------|-------------------------------|
| `cta-nav`       | Botão da navbar               |
| `cta-hero`      | Orçamento Gratuito (hero)     |
| `cta-hero-ver`  | Ver Projetos (hero)           |
| `cta-mat`       | Qual é o certo? (Materiais)   |
| `cta-projetos`  | Quero um projeto assim        |
| `cta-sobre`     | Falar com a equipe            |
| `cta-faq`       | Ainda tem dúvida?             |
| `cta-localizacao` | Como chegar               |
| `cta-footer`    | Pedir orçamento (footer)      |
| `cta-flutuante` | Botão WhatsApp flutuante      |

Ver em: **GoatCounter Dashboard → Events**

---

## Pendências para o cliente

- [ ] Gerar favicons do logo (`favicon.ico`, `favicon-32x32.png`, `apple-touch-icon.png`, `site.webmanifest`)
- [ ] Definir domínio e atualizar canonical/sitemap/JSON-LD
- [ ] Remover `noindex` antes de publicar com domínio definitivo
- [ ] Cadastrar domínio no GoatCounter (panel.goatcounter.com)
- [ ] Enviar `sitemap.xml` ao Google Search Console após deploy definitivo
