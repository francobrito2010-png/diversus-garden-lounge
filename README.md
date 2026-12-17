# Diversus Garden Lounge — web demo

Proposta de demonstração (Franco Brito). Um só `index.html`, sem frameworks. `noindex` ativo.

## Mudar textos, horários, datas e fotos
Tudo está no bloco `CONFIG` no fim do `index.html` (primeiro `<script>`):
- `hours` — horário por dia (0 = domingo). `null` = encerrado. `"25:00"` = 01:00 do dia seguinte.
- `SPECIAL_DATES` — muda `status: "open"` ↔ `"soldout"` e a página mostra/retira o selo ESGOTADO e o aviso no formulário.
- `MENU` — carta (exemplo). `price: ""` mostra "—".
- `EVENTS`, `zones`, `i18n` (textos PT/EN), telefone, morada, links.
- `IMAGES` — fotos. Os marcadores estão em `assets/img/*.svg`. Para pôr fotos reais: coloca por ex. `assets/img/hero.jpg` e muda o `src` no `IMAGES`. Os layouts usam proporções fixas + `object-fit: cover`.

## Publicar no GitHub Pages
1. Criar repositório e fazer push (rama `main`).
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save.
3. Ao fim de 1–2 min fica em `https://<utilizador>.github.io/<repo>/`.

Modo desenvolvimento: em `localhost` ou com `?dev` no URL, cada envio aparece em `console.info`.

## A CONFIRMAR com o cliente (marcado com `<!-- CONFIRMAR -->` / comentários no CONFIG)
- **Diversus Eventos (Casamentos.pt) e Garden Lounge são o mesmo dono/espaço?** Todos os dados de eventos (salão, tenda ~200 pax, jardim ~4.500 m², capacidade 100–220, serviços) vêm de uma listagem pública.
- Horário de domingo e segunda (está "Encerrado").
- Datas e estado dos jantares de Natal e Réveillon; menu de Réveillon (exemplo do Instagram).
- Carta real e preços (atual é exemplo).
- Fotos reais (hero, jardim, bar, eventos, galeria).
- Texto de apresentação "O Espaço".
- URL exato da página de Facebook.
