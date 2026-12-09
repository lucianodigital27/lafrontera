# La Frontera · Cardápio online

Cardápio da pizzaria La Frontera com pedido pelo WhatsApp. Site simples (HTML, CSS e JavaScript puro), sem instalação.

## Como editar

Abra o `index.html` e procure o bloco **DADOS DA PIZZARIA**. Nele ficam:

- `LOJA`: WhatsApp, horário, endereço, taxa de entrega, formas de pagamento e redes sociais
- `P_TRAD`, `P_ESP`, `P_DOCE`: preços das pizzas tradicionais, especiais e doces
- `TRADICIONAIS`, `ESPECIAIS`, `DOCES`: sabores e ingredientes
- `BEBIDAS`: bebidas

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O site inteiro |
| `manifest.webmanifest`, `sw.js` | Permitem salvar o site na tela do celular |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Ícone do atalho no celular |
| `.nojekyll` | Diz ao GitHub Pages para publicar os arquivos como estão |

Mantenha todos os arquivos juntos na mesma pasta.

## Publicar no GitHub Pages

1. No GitHub, crie um repositório novo (por exemplo `la-frontera`), público.
2. Clique em **Add file → Upload files** e envie todos os arquivos desta pasta (inclusive `.nojekyll`).
3. Vá em **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, branch **main** e pasta **/ (root)**, e salve.
5. Em 1 a 2 minutos o site fica em `https://SEU-USUARIO.github.io/la-frontera/`.
