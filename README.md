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

Esta cópia é **estática**: quem abrir lê, ninguém edita pela página.

A versão editável vive como artifact no claude.ai. Lá o Alexandre entra, adiciona uma
matéria, muda a bio e publica — mas essa mudança **não chega sozinha até aqui**. Para
sincronizar, é preciso gerar o `index.html` de novo a partir da versão do artifact e dar
commit.

Se o site mudar de endereço (domínio próprio, por exemplo), trocar também as URLs
absolutas nas tags `og:` e `canonical` do `<head>`, senão a prévia de link continua
apontando para o endereço antigo.

## Notas

- O e-mail `bezziassessoria@gmail.com` aparece no corpo da página. Em repositório
  público ele fica visível e coletável por robôs.
- Crédito do retrato: © Nadja Kouchi, 2024.
- Tipografia: Archivo e Newsreader, carregadas do Google Fonts.
- A página tem tema claro e escuro e acompanha a preferência do sistema de quem abre.
