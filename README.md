# Site-modelo — Setor de TI (Secretaria Municipal de Educação)

Site institucional **estático**, feito **somente com HTML e CSS** (sem
JavaScript, sem frameworks e sem etapa de build). Serve como referência visual
para estagiários que estão aprendendo HTML e CSS recriarem o resultado.

## Como abrir

Basta **dar duplo-clique no arquivo `index.html`** — ele abre direto no
navegador. Não é preciso instalar nada nem rodar servidor.

> As fontes (Inter) vêm do Google Fonts via `<link>`. Sem internet, o navegador
> usa automaticamente uma fonte do sistema parecida — o layout continua íntegro.

## Estrutura de pastas

```
/
├─ index.html            Início (herói, serviços em destaque, avisos, CTA)
├─ sobre.html            O Setor (missão, visão, valores)
├─ servicos.html         Grade com os 6 serviços
├─ contato.html          Formulário + dados de contato
├─ links.html            Links úteis / Transparência
│
├─ css/                  Um arquivo de CSS por componente
│  ├─ base.css           Reset leve, variáveis (:root), estilos globais, botões,
│  │                     foco, modo escuro e movimento reduzido
│  ├─ cabecalho.css      Cabeçalho fixo com efeito de vidro (glassmorphism)
│  ├─ rodape.css         Rodapé
│  ├─ hero.css           Herói com gradiente animado
│  ├─ secao.css          Seções, grades responsivas, CTA, destaques, utilitários
│  ├─ card-servico.css   Cartão de serviço
│  ├─ card-link.css      Cartão de link
│  ├─ aviso.css          Bloco de aviso/notícia (3 variantes)
│  └─ formulario.css     Formulário e cartões de contato
│
├─ componentes/          Markup isolado de cada componente (referência/reuso)
│  ├─ cabecalho.html
│  ├─ rodape.html
│  ├─ hero.html
│  ├─ card-servico.html
│  ├─ card-link.html
│  ├─ aviso.html
│  └─ formulario-contato.html
│
└─ assets/               Imagens e ícones locais
   └─ favicon.svg        Logomarca (usada no cabeçalho, no rodapé e como favicon)
```

## Como o CSS é organizado

- **Um componente, um arquivo de CSS.** Nada de folha de estilo gigante.
- Cada página carrega o `base.css` e, em seguida, apenas os CSS dos componentes
  que ela usa, por meio de várias tags `<link>` no `<head>`.
- As cores, a tipografia e os espaçamentos ficam centralizados em **variáveis
  CSS** no `:root` do `base.css`. Mudar o tema é mudar num lugar só.

A pasta `componentes/` contém cada bloco isoladamente, pronto para abrir e ver
o componente sozinho. Para reaproveitar o markup numa página, copie o trecho
entre os marcadores indicados no arquivo e ajuste os caminhos relativos.

## Recursos "wow" — só com CSS

- Gradiente índigo → ciano **animado** no herói (`@keyframes`).
- Cabeçalho fixo translúcido com `backdrop-filter: blur()` (glassmorphism).
- Cartões com sombra suave e **elevação no `:hover`** (`transition`).
- Grades **responsivas** (mobile-first) com `grid` e `@media`.
- Rolagem suave (`scroll-behavior: smooth`) e **foco visível** acessível.
- **Modo escuro automático** via `prefers-color-scheme`.
- Respeito a `prefers-reduced-motion` (reduz animações quando o usuário pede).

## Paleta

| Uso         | Cor                                   |
| ----------- | ------------------------------------- |
| Primária    | `#4F46E5` (índigo)                    |
| Secundária  | `#06B6D4` (ciano)                     |
| Acento      | `#F59E0B` (âmbar — só em CTAs)        |
| Títulos     | `#0F172A`                             |
| Texto       | `#475569`                             |
| Superfícies | `#FFFFFF` e `#F8FAFC`                 |
| Borda       | `#E2E8F0`                             |

## Acessibilidade

- HTML5 semântico (`header`, `nav`, `main`, `section`, `article`, `footer`).
- Headings em ordem, `alt` em imagens e `label` associado a cada campo.
- Link "Pular para o conteúdo", navegação por teclado e anel de foco visível.
- Contraste adequado nos modos claro e escuro.

## Observações

- O formulário de contato usa `action="mailto:..."` por ser um site sem
  back-end: ao enviar, abre o programa de e-mail do usuário. Em produção, isso
  apontaria para um endpoint do servidor.
- Todo o conteúdo (nomes, endereço, telefone e e-mail) é **fictício**, apenas
  para fins didáticos.
