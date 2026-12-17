# Lista de Compras EUA · Canadá

Site para montar uma lista de compras por categoria e comparar preços nos EUA e no Canadá
(loja oficial, Amazon, Walmart, Target, Best Buy). Detalhes para usuários estão no `README.md`.

## Como trabalhar neste projeto

- Falar com a usuária em **português**.
- Rodar: `npm start` → http://localhost:3000 (porta vem do `.env`, padrão 3000).
- Desenvolvimento com recarga automática: `npm run dev`.
- Atualizar todos os preços pelo terminal: `npm run update-prices` (gasta buscas da SerpApi).
- Teste rápido: `curl localhost:3000/healthz` deve responder `ok`; `curl localhost:3000/api/items` lista os itens.
- Não há testes automatizados. Código no GitHub: https://github.com/LudmilaGuedes/wishList (público, branch main).
- Commits **sem** linha Co-Authored-By do Claude (pedido da usuária).
- **Publicação automática:** hook Stop (`.claude/settings.local.json`) roda `scripts/publicar.sh` ao fim de cada resposta:
  commit + push se houver mudança → Vercel atualiza o site sozinha.
- Nunca mostrar o conteúdo do `.env` (tem a `SERPAPI_KEY`).

## Ao adicionar um produto (pedido da usuária)

Sempre cadastrar com **foto e preços dos EUA e do Canadá**, do jeito grátis:
achar páginas oficiais/lojas físicas pela web → conferir preço com `checkDirect` (`src/direct.js`) →
foto pelo CDN da marca (conferir a cor) → gravar via `POST /api/items`, `PUT /api/items/:id` e `PUT /api/items/:id/prices/:country`
(com Node `fetch`) **no site online** https://lista-de-compras-blond.vercel.app, com header `x-app-key` = conteúdo de `.app-key.local`
(dados ficam no Neon e aparecem em todo aparelho). Não gravar no servidor local (`data/db.json` é cópia antiga). Só usar SerpApi se não achar de graça. The North Face CA bloqueia leitura automática (403);
a TNF EUA às vezes também.

## Estrutura

| Arquivo | O que faz |
|---|---|
| `server.js` | Express: API `/api/items`, edição manual de preços, atualização, senha opcional (`APP_PASSWORD`) |
| `src/db.js` | Banco: Postgres se `DATABASE_URL` existir, senão arquivo `data/db.json` |
| `src/prices.js` | Busca no Google Shopping via SerpApi + câmbio (open.er-api.com) |
| `src/direct.js` | Confere preço direto na página do produto (JSON-LD/metatags/Shopify), grátis; se falhar, cai na SerpApi |
| `scripts/update-prices.js` | Atualiza todos os preços (usado pelo Cron Job do Render) |
| `public/` | Front-end (`index.html`, `app.js`, `styles.css`) |
| `render.yaml` | Deploy no Render (site + Postgres + cron diário 09:00 UTC) |
| `lista-de-compras.html` | Versão antiga em arquivo único (anterior ao servidor) |

## Configuração atual (local)

- `SERPAPI_KEY`: preenchida → busca automática de preços ligada.
- `APP_PASSWORD`: vazia → site sem senha.
- `DATABASE_URL`: vazia → dados em `data/db.json`.

## Histórico de conversas

Ao fim de cada sessão, adicionar aqui um resumo curto (data, o que foi pedido, o que foi feito, pendências).

### 2026-11-05
- Usuária pediu para rodar o site. Iniciado com `npm start` (banco: json) e aberto no navegador.
  Verificado: `/healthz` → ok, página inicial carrega, `/api/items` retorna os itens
  (ex.: capinha iPhone 18 Pro Max Silicone Case com preço Apple US e Apple CA).
- Criado este `CLAUDE.md` para guardar contexto e histórico entre sessões.
- Objetivo do site: ver promoções quando for viajar. Lista ainda incompleta (5 itens). Não atualizar preços agora.
  SerpApi tem limite mensal: nunca estourar; sempre dar dicas e escolher a forma mais econômica.
- Discutido (nada implementado ainda — "vamos fazer depois"):
  - Hospedagem: recomendada **Vercel + Neon** (abre rápido, agendamento diário grátis, banco sem prazo)
    em vez de Render (dorme ~1 min, cron pago, Postgres grátis expira).
    Ajustes necessários: só Postgres na nuvem (db.json não persiste), atualizar em lotes (limite de tempo),
    `waitUntil` para tarefa em segundo plano, adaptar `server.js` e trocar `render.yaml` por config da Vercel.
  - Atualização 1x por dia ao abrir o site (se ainda não rodou no dia), em segundo plano, com trava contra execução dupla.
  - Modo viagem (só atualiza perto das datas), links grátis todo dia e SerpApi a cada X dias por item,
    teto mensal de consultas (+ checar saldo pela Account API da SerpApi, que não gasta), destaque "menor preço já visto".
  - Pendente da usuária: datas da viagem e limite mensal do plano SerpApi.
  - Obs.: README diz 2 consultas por item, mas o código gasta até 4.
- Adicionado item 9: Women's Snoga Pant (The North Face, NF0A87X3), roupas, nota "Tamanho M", sem cor definida.
  Adicionado pela API (sem busca de preço, 0 consultas SerpApi).
  Dica: ao mandar texto com acento via curl no Git Bash, os acentos quebram; usar Node `fetch`.
- Snoga Pant: cor definida como Black (nota "Tamanho M · cor TNF Black").
- `src/prices.js`: adicionadas lojas com loja física — EUA: REI, Dick's Sporting Goods, Academy Sports, Nordstrom;
  Canadá: Sport Chek, Sporting Life, MEC, Altitude Sports. (Só online, como Backcountry, ficam de fora.)
  Nome da loja agora casa por palavra inteira (evita "rei" casar com "Reitmans").
  Título aceita singular/plural ("Pant" = "Pants"); antes a Snoga Pant não seria encontrada.
  Testado offline, sem gastar SerpApi. Pendente: em que cidade do Canadá ela vai (Sporting Life é forte em Ontário).
- Adicionado item 10: Women's Apex Insulated Etip Gloves (The North Face, NF0A89RC), roupas, "Tamanho XS", cor pendente.
  Sem busca de preço. "insulated" entrou em VARIANT_WORDS para não confundir com a luva Apex Etip (sem isolamento).
- Fotos (preto, TNF Black/JK3) e preços adicionados de graça, 0 SerpApi:
  - Snoga Pant: EUA TNF oficial US$ 240 (página oficial); CA Altitude Sports C$ 299,99 (conferido pelo link).
  - Luvas: EUA TNF oficial US$ 65 (página oficial); CA TNF oficial C$ 44,98 (de C$ 80) — veio da busca na web, não conferido ao vivo.
  - Alerta: altitude-sportshub.it.com parece site falso imitando a Altitude Sports.
- Item 8 corrigido: a capa é do **iPhone 18 Pro** (não Pro Max). Agora "iPhone 18 Pro Silicone Case with MagSafe",
  Burgundy, código MK8U4ZM/A, foto MK8U4, links Apple US (US$ 49) e Apple CA (C$ 69) conferidos de graça.
  A busca já rejeita anúncios "Pro Max" para este item.
- Adicionado item 11: Women's Cirque Down Jacket (The North Face, NF0A87WS), Black, "Tamanho S", com foto.
  EUA TNF oficial US$ 490 (da busca na web; site bloqueou); CA Altitude Sports C$ 609,99 (conferido pelo link).
  Promoções vistas na web (não gravadas): Saint Bernard US$ 239,90 (final sale), Sommets C$ 479,99, Kunstadt C$ 359,99.
- Adicionado item 12: Women's Lenado Jacket (The North Face, NF0A8DDS = versão atual), Black, "Tamanho S", com foto.
  EUA TNF oficial US$ 370 (conferido pelo link, URL sem ?color); CA Altitude Sports C$ 489,99 (da busca na web).
  Ski Essentials anuncia a NF0A8DDS com 40% off (só online). Códigos antigos: NF0A87X0, NF0A4R1M, NF0A3M5B.
- **Publicação na Vercel + Neon (em andamento):**
  - Código: `src/app.js` (app Express, exportado por `server.js`; a Vercel detecta o Express sozinha, `public/` vai pela CDN).
  - Acesso: `APP_KEY` — a API só responde com `?k=CHAVE` no link (o navegador guarda a chave). Sem senha para digitar.
    A chave está em `.app-key.local` (fora do git/Vercel). Localmente não há APP_KEY → sem chave.
  - `src/auto.js`: antes de 2027-01-17 (`AUTO_REFRESH_FROM`) só atualiza pelos botões; depois, ao abrir o site,
    cada item é atualizado no máximo 1x por dia (dia no fuso America/Toronto). O servidor decide (`POST /api/items/:id/auto-refresh`).
  - Proteção da SerpApi na atualização automática: no máx. 1 busca a cada 3 dias por item (`SERPAPI_AUTO_DAYS`)
    e nada se restarem ≤ 20 consultas (`SERPAPI_RESERVE`); saldo via Account API (grátis), mostrado no topo do site.
    Saldo em 2026-11-05: 218 consultas.
  - "Atualizar todos" agora vai item por item (pedidos curtos para a Vercel).
  - `scripts/migrate-to-postgres.js` copia `data/db.json` para o Neon.
  - Vercel: projeto `ludmila17/lista-de-compras` criado; `SERPAPI_KEY` e `APP_KEY` configuradas (Production).
  - Pendente: usuária criar o banco Neon pelo painel da Vercel (o comando `vercel integration add neon` foi bloqueado
    pela permissão automática); depois: `vercel env pull`, migrar dados, `vercel --prod`.

### 2026-11-06
- Projeto colocado no GitHub (LudmilaGuedes/wishList, público), commit só no nome da usuária, sem co-autor Claude.
  Fora do git: .env*, .app-key.local, data/, node_modules, .vercel. Conferido que nenhuma chave está no código.
- Pendente: ligar o repositório à Vercel (deploy automático a cada push) e criar o banco Neon.
- Vercel ligada ao GitHub (cada push = deploy). Neon criado; 9 itens e 30 preços copiados para o Neon.
- Site no ar: https://lista-de-compras-blond.vercel.app (lista-de-compras.vercel.app é de outra pessoa).
  Corrigido: `entrypoint` no vercel.json; banco tenta reconectar (erro de TLS no 1º acesso); páginas não esperam o banco.
- Problema: APP_KEY da Vercel não bate com a local. `vercel env pull` NÃO traz variáveis "Sensitive" (vem "[sensitive]"),
  e por engano isso sobrescreveu `.app-key.local`. Trocar APP_KEY na Vercel foi bloqueado pela permissão automática.
  Resolvido: usuária definiu nova APP_KEY no painel (salva em .app-key.local). Testado: 9 itens no ar, SerpApi ok (saldo 218).
  Dica: nunca usar `vercel env pull` para ler APP_KEY/SERPAPI_KEY; nunca escrever a chave no CLAUDE.md (repo público).
- Criada publicação automática (hook Stop + scripts/publicar.sh). Produtos novos passam a ser gravados direto no site online.
- Visual: topo compacto no celular (some ao rolar), sem contadores, sem "Como funciona". Card de câmbio no fim (real, 1x/dia, open.er-api).
  Dólar exibido SEM imposto (igual à loja); valor em R$ COM imposto (TAX em public/app.js: EUA 8,25% Houston TX; CA 13% HST Toronto).
- Botão "comprado" (check no canto do card): grava `bought_at` no banco (PUT /api/items/:id/bought), vale em todo aparelho;
  card comprado vai para o final, apagado, foto cinza, nome riscado. Botões do rodapé do card foram removidos (editar/remover = pedir ao Claude).
- Adicionado item 13: Tree Hut Vanilla Shea Sugar Scrub 510 g (beleza), foto CDN Tree Hut, gravado no site online, 0 SerpApi.
  EUA: Ulta US$ 9,99 (conferido) e Walmart US$ 8,94 (busca web). CA: Well.ca C$ 17,47 (conferido; só online). Tree Hut não vende direto.
  Sem preço achado de graça em Shoppers/Walmart.ca/London Drugs/Amazon.ca.
- Adicionado item 14: Maybelline Colossal Waterproof Mascara, Glam Black 240 (beleza), foto oficial (embalagem igual em todos os pretos).
  EUA: Walmart US$ 8,98 (busca web), Maybelline oficial US$ 10,99 (conferido). CA: Maybelline CA C$ 10,99 (conferido, mas a página CA é a versão 36H, sem Glam Black listado).
  Your Independent Grocer apareceu com preços conflitantes (C$ 9,99 ou 14,99) — não gravado. Pharmasave bloqueia (IP).

### 2026-11-07
- Ordem dos produtos agora é aleatória (`shuffleKey` em `public/app.js`): sorteada a cada abertura da página,
  fixa enquanto a página está aberta (cards não pulam ao marcar comprado/atualizar). Comprados continuam no final.
- Adicionado item 15: Women's Nike Hybrid RN Training Shoes (IO3815-102, White/Laser Crimson), roupas, "Tamanho 7", foto CDN Nike (conferida a cor).
  EUA: Nike oficial US$ 145 (conferido). CA: Nike oficial C$ 180 (conferido), Altitude Sports C$ 185 (conferido). 0 SerpApi.
  Nike avisa que forma pequeno (sugere meio número acima). Não há categoria "calçados" (ficou em roupas).
- Adicionado item 16: Women's adidas Adizero Dropset Pro Training Shoes (KK1555, Cloud White/Silver Metallic), roupas, "Tamanho 7", 0 SerpApi.
  Foto: CDN Shopify da loja Toby's (adidas bloqueia leitura automática, 403). EUA: ALS US$ 119,95 (de 150, conferido),
  Road Runner Sports US$ 149,95 (busca web). CA: Sport Chek C$ 169,99 (busca web; lá se chama "Dropset Pro"). adidas US/CA sem preço lido.
  Obs.: chamada direta à API da adidas foi bloqueada pela permissão automática (anti-bot) — não insistir.
- Adicionado item 17: Women's PUMA x HYROX Deviate NITRO 4 (314154-01, Intense Mint/Light Lavender — trocada a pedido, antes era rosa 312905-01), roupas, "Tamanho 7", foto CDN PUMA (conferida), 0 SerpApi.
  EUA: PUMA oficial US$ 180 (conferido). CA: PUMA oficial C$ 230 (conferido; a página CA 314154 existe, mas não aparece na busca).

### 2026-12-17
- Regra nova (pedido da usuária): produto **abaixo de US$ 20** (menor preço nos EUA; sem preço nos EUA, converte o do Canadá) só gasta SerpApi
  na primeira vez, para descobrir o preço. Depois, só conferência grátis pelos links. Código: `isCheap` e `refreshItem` em `src/prices.js`;
  limite ajustável por `SERPAPI_MIN_USD` (padrão 20). Vale para botões, atualização automática e `npm run update-prices`.
  Exceção: busca completa (`?full=1`), usada só ao cadastrar item pelo formulário do site. Testado offline, 0 SerpApi.
- Adicionado item 18: Kodak Charmera Keychain Digital Camera (KDKRK0601, edição 1987, 1 caixa surpresa avulsa — sem kit com cartão/HD), eletrônicos,
  foto CDN Shopify da The Camera Store (caixa), 0 SerpApi. EUA: Staples US$ 34,99 (conferido), Glazer's Camera US$ 34,95 (Shopify .js).
  CA: The Camera Store C$ 53 e Riley Grae C$ 62 (Shopify .js; `checkDirect` não lê essas páginas). Walmart.ca C$ 51,99 só na busca web (não gravado).
  Dica: lojas Shopify → `URL.js` dá preço e foto de graça.
- Adicionado item 19: e.l.f. Humidity Hero Anti-Frizz Styling Spray (SKU 300276, 6.7 fl oz/200 mL, não o mini), beleza, foto CDN e.l.f., 0 SerpApi.
  EUA: e.l.f. oficial US$ 9 (conferido), Target US$ 9 (busca web). CA: e.l.f. oficial C$ 12 (conferido; ca.elfcosmetics.com).
  Abaixo de US$ 20 → regra nova: não gasta mais SerpApi, só conferência pelos links (os da e.l.f. funcionam no `checkDirect`).
- Criada a categoria **Remédios** (`remedios`, em `src/db.js` CATEGORIES e `public/app.js` CATS).
- Adicionado item 20: New-Skin Liquid Bandage 1 fl oz/30 mL (pincel, não spray), remédios, pacote com 1 (antes "quero 2"), foto Well.ca, 0 SerpApi.
  EUA: CVS US$ 9,39 (busca web; CVS/Walmart bloqueiam leitura). Walmart pacote com 2 US$ 16,59 (busca web, não gravado).
  CA: Well.ca C$ 9,29 (conferido), Walmart.ca C$ 7,97 (busca web).
  Depois: EUA + Walmart US$ 5,97 e Target US$ 5,99 (pacote com 1, busca web; Target também bloqueia leitura).
- Adicionado item 21: L'Oréal Elvive 8 Second Wonder Water Lamellar Rinse-Out 6.8 fl oz/200 mL (UPC 071249408346, versão original), beleza, foto Ulta, 0 SerpApi.
  EUA: L'Oréal oficial US$ 10,99 e Ulta US$ 11,99 (conferidos); Walmart US$ 10,97 e Target US$ 11,59 (busca web).
  CA: Shoppers C$ 18,19 preço normal (busca web; promoções vistas de C$ 11,99 a 15,46). lorealparis.ca não mostra preço.
- Adicionado item 22: L'Oréal EverPure Sulfate Free Glossing 5-Min Lamination Hair Mask 5.1 fl oz/150 mL (UPC 071249689677), beleza, foto Ulta, 0 SerpApi.
  EUA: L'Oréal oficial e Ulta US$ 12,99 (conferidos); Walmart US$ 9,97 ("Mirror Shine Mask") e Target US$ 9,99 (busca web).
  CA: não existe EverPure; equivalente "Hair Expertise Glycolic Gloss 5 Minute Lamination" 200 mL — Walmart.ca C$ 10,97 e Familiprix C$ 11,99 (busca web; Familiprix bloqueia, 403).
- Adicionado item 23: COSRX Clear Fit Master Patch (18 patches), beleza, foto CDN COSRX, 0 SerpApi.
  EUA: COSRX oficial US$ 6 (conferido via Shopify .js), Ulta US$ 6 (busca web, só online). CA: Well.ca C$ 5,48 (conferido),
  Korean Shop Brampton C$ 4,99 (busca web). Sem Shoppers/Walmart.ca.
- Adicionado item 24: Trader Joe's Hair Oil (1 fl oz/29 mL), beleza, só lembrete (vende só na loja física TJ's nos EUA), foto incidecoder, 0 SerpApi.
  EUA: US$ 5,99 aproximado (blogs), sem link. CA: linha "Não vende no Canadá" sem preço — assim a regra de barato impede gastar SerpApi.
- Adicionado item 25: The Ordinary Hyaluronic Acid 2% + B5 (with Ceramides) 60 mL (o grande), beleza, foto oficial 60 mL, 0 SerpApi.
  EUA: oficial US$ 17,50; CA: oficial C$ 21,10 (ambos conferidos). Links com `?dwvar_100637_size=60ml` — sem isso a página mostra o 30 mL (US$ 9,90).
  Preço da variação: `/on/demandware.store/Sites-deciem-us-Site/en_US/Product-Variation?dwvar_100637_size=60ml&pid=100637` (CA: Sites-deciem-Site/en_CA).
- Adicionado item 26: Trader Joe's Vanilla Lip Mask (0.7 oz/20 g), beleza, lembrete (só loja física TJ's EUA), foto incidecoder, 0 SerpApi.
  EUA: US$ 5,99 aproximado (blogs), sem link. CA: "Não vende no Canadá".
- Adicionado item 27: Trader Joe's Dewy Skin Serum (1 fl oz/28 g, niacinamida + hialurônico), beleza, lembrete (só loja física TJ's EUA),
  foto incidecoder (mostra a etiqueta da prateleira US$ 9,99), 0 SerpApi. CA: "Não vende no Canadá".
- Item 24 (Hair Oil TJ's): foto trocada por recorte do rótulo, hospedado no próprio site (`public/img/trader-joes-hair-oil.jpg`,
  URL completa https://lista-de-compras-blond.vercel.app/img/...). Fotos muito altas/estreitas ficam pequenas no card (object-fit: contain);
  recortar com Python/PIL e salvar em `public/img/`. `image_url` só aceita URL com http(s).
- Item 27 (Dewy Skin Serum TJ's): foto trocada (antes tinha mão segurando) por caixa inteira recortada sobre fundo branco, `public/img/trader-joes-dewy-skin-serum-v4.jpg` (nome novo a cada troca p/ não pegar cache). Padrão do site: foto só do produto, sem pessoa.
- Item 13 (Tree Hut Vanilla): foto trocada por packshot oficial fundo branco (Raven-1x1Size-21.png, embalagem nova). Dica: `treehutshea.com/products/<slug>.js` lista todas as fotos.
- CSS das fotos (`public/styles.css` .photo img): agora `position:absolute; inset:11%` para a foto sempre caber inteira no quadro. Conferido no navegador.
