# Matheus Vieira Advocacia

Landing page **one-page**, responsiva e pronta para publicação estática. Tudo está em um único `index.html` (CSS embutido em `<style>`, JavaScript em `<script>`); as fotos ficam em `assets/`.

## Arquivos

- `index.html` — página completa.
- `assets/hero-matheus-vieira.jpg` — fundo do hero.
- `assets/sobre-matheus-vieira.jpg` — retrato da seção "Sobre".
- `assets/cta-matheus-vieira.jpg` — fundo da CTA final.
- `README.md` — este arquivo.

## Como visualizar

Abra `index.html` no navegador ou sirva a pasta com um servidor estático. As fontes são carregadas do **Google Fonts** (requer internet); todos os demais recursos são locais. Sem JavaScript, a página permanece legível e os links de WhatsApp funcionam (`noscript` + `href` reais).

## Antes de publicar (obrigatório)

Os dados abaixo são **placeholders claramente marcados** no código (comentário no topo de `index.html`) e precisam ser substituídos pelos dados reais:

1. **WhatsApp**: altere `const WHATSAPP_NUMBER = "5598999999999"` no JS (e os `href` como fallback sem JS). Formato DDI + DDD + número, só dígitos. Os `data-message` já trazem mensagens contextuais prontas; o JS monta `https://wa.me/NUMERO?text=...`.
2. **Telefone**: `(98) 99999-9999` e `tel:+5598999999999`.
3. **E-mail**: `contato@matheusvieira.adv.br`.
4. **Instagram**: `@matheusvieira.adv`.
5. **Endereço**: `Calhau · São Luís/MA` — complete com endereço real (CEP, número, complemento).
6. **Domínio**: `www.matheusvieira.adv.br` no `canonical`, `og:url`, JSON-LD e URL da imagem `og:image`.
7. **OAB/MA**: confirme inscrição ativa e inclua o **número** no selo/signature (hoje apenas `OAB/MA ativa`). Não use número que não seja seu.
8. **Depoimentos**: os 3 são **ilustrativos**, com aviso visível; substitua por relatos reais e autorizados e remova a nota `Depoimentos ilustrativos...`.
9. **Fotos**: substitua mantendo os nomes em `assets/` ou ajuste os `src`/`alt`/`width`/`height`. As imagens foram copiadas da pasta original `C:\Users\Gabriel Ribeiro\Downloads\fotos`.

## Conformidade (revisar antes de publicar)

- Conteúdo informativo + aviso no rodapé sobre o **Código de Ética e Disciplina da OAB** e o **Provimento nº 205/2021**. Revise o *copy* com o advogado; **não prometa resultados**, não faça promessa de resultado nem veicule testimonial falso. O texto evita garantias explícitas de resultado, mas a validação final é responsabilidade do escritório.
- A **Política de Privacidade** (modal `<dialog>`) é um modelo em conformidade com a **LGPD**; revise com o jurídico.
- Site estático, sem *cookies* nem rastreamento; os únicos recursos externos são **Google Fonts** e os links de saída (WhatsApp/Instagram).

## O que foi validado

- HTML estrutural (sem erros de console no Chrome via Playwright); `lang="pt-BR"`, sem IDs duplicados, sem `alt` ausente, âncoras internas válidas, JSON-LD válido, `noscript`.
- Sem rolagem horizontal em **320/390/768/1024/1440/1920 px**; `prefers-reduced-motion`; `vh`→`svh` com *fallback*.
- **Mobile-first**: menu hamburguer lateral com *focus trap* + `inert`, botão **WhatsApp fixo** no mobile (aparece após 1º scroll, oculta com menu aberto), alvos de toque ≥ **48 px**, grid de áreas 1→2→3 colunas.
- **WCAG 2.1 AA**: `axe-core` sem violações; contraste revisado (≥4.5:1 texto, ≥3:1 controles); navegação por teclado, *skip link*, `aria-*`, `:focus-visible`, diálogo com *focus trap* + retorno de foco + `Esc`.
- **SEO local**: *title* `Matheus Vieira Advocacia | Previdenciário, Criminal e Cível em São Luís/MA`, *meta description*, `canonical`, Open Graph/Twitter, `LegalService` JSON-LD, favicon SVG.

## Funcionalidades

- *Scroll* suave + `scroll-padding-top`, *scroll-spy* com `aria-current`, revelação por `IntersectionObserver`, micro-interações (*hover*), *header* que muda ao rolar.
- Carrossel de depoimentos: setas, teclado (←/→), *swipe*, pontos, *autoplay* pausável (pausa em hover/foco/`visibilitychange`), oculto em *reduced motion*, `aria-live`, `inert` em slides inativos.
- Menu mobile acessível, modal de privacidade, ícones SVG inline (sem bibliotecas), ano dinâmico no rodapé, **CTAs de WhatsApp** com mensagens contextuais via `data-whatsapp`/`data-message`.

## Empacotamento

Copiar apenas `index.html` + `assets/` (+ este `README.md` opcional). Não são necessários bundlers, *frameworks* ou dependências npm para rodar. A fonte externa única em produção é o **Google Fonts**.
