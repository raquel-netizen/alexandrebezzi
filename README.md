# Portfólio de Alexandre Bezzi

Site de uma página só, estático, sem dependências de servidor. Tudo — texto, trabalhos,
trajetória e o retrato — está dentro de `index.html`.

## Para colocar no ar (GitHub Pages, grátis)

O repositório nasceu **privado**, e o GitHub Pages só publica repositório privado em
plano pago. São dois passos:

1. **Tornar o repositório público**
   Settings → General → role até *Danger Zone* → **Change repository visibility** →
   *Change to public*.

2. **Ligar o Pages**
   Settings → Pages → em *Source* escolha **Deploy from a branch** →
   Branch `main`, pasta `/ (root)` → **Save**.

Em um ou dois minutos o site fica em:

    https://raquel-netizen.github.io/alexandrebezzi/

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O site inteiro: estilos, conteúdo e o retrato embutido como data URI |
| `retrato.jpg` | A mesma foto, solta, usada na prévia de link (WhatsApp, LinkedIn) e no favicon |
| `.nojekyll` | Impede o GitHub de processar os arquivos antes de servir |

## Como atualizar

Este repositório é a **versão oficial** do site. Não existe outra cópia editável:
o artifact que deu origem a ele não pode ser compartilhado fora da organização
MENDES JUNIOR, então não serve de origem.

O conteúdo mora dentro do `index.html`, num bloco JSON identificado por
`<script type="application/json" id="seed">`. Cada trabalho é um objeto:

```json
{
  "id": "w32",
  "date": "2026-12",
  "title": "Título da matéria",
  "sub": "Linha de apoio, ou string vazia",
  "outlet": "Music Non Stop / UOL",
  "kind": "Reportagem",
  "printed": false,
  "url": "https://...",
  "img": "",
  "featured": false
}
```

- `date` ordena a lista: `AAAA-MM-DD`, `AAAA-MM` ou `AAAA`.
- `featured` sobe o item para o bloco Destaques, no topo.
- `printed` liga a etiqueta rosa de material impresso.
- `url` vazio faz a página mostrar "material impresso — sem versão on-line".
- `img` aceita o nome de um arquivo de imagem commitado aqui ao lado.

Mesma lógica para `career` (trajetória) e `brands` (marcas).

A rotina combinada: o Alexandre manda o link da matéria nova, e a atualização é feita
aqui, com commit. O GitHub Pages republica sozinho em cerca de um minuto.

Se o site mudar de endereço (domínio próprio, por exemplo), trocar também as URLs
absolutas nas tags `og:` e `canonical` do `<head>`, senão a prévia de link continua
apontando para o endereço antigo.

## Notas

- O e-mail `bezziassessoria@gmail.com` aparece no corpo da página. Em repositório
  público ele fica visível e coletável por robôs.
- Crédito do retrato: © Nadja Kouchi, 2024.
- Tipografia: Archivo e Newsreader, carregadas do Google Fonts.
- A página tem tema claro e escuro e acompanha a preferência do sistema de quem abre.
