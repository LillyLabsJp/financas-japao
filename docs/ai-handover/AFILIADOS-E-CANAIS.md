# Afiliados, canais e divulgação — Finanças no Japão

Escrito em **10 de dezembro de 2026**. Reúne o que estava espalhado em
conversas: contas de afiliado, etiquetas, canais cadastrados e o que a Amazon
Japão exige de divulgação.

> Qualquer ação **dentro** de uma conta (Amazon, Wise/Partnerize, Rakuten,
> YouTube, Facebook) é da Lilly. O assistente prepara e confere; ela clica.

---

## 1. Amazon Associates Japão

| | |
|---|---|
| Situação | **Conta aprovada** em 3/12/2026 |
| StoreID (etiqueta principal) | `financasnojap-22` |
| Painel | https://affiliate.amazon.co.jp (login da Lilly) |

### Sites cadastrados na conta (confirmado pela Amazon em 10/12/2026)

| Canal | URL cadastrada |
|---|---|
| Site | `https://financasnojapao.com` |
| Página do Facebook "Lian Alves" (criadora do Finanças no Japão) | `https://www.facebook.com/alves.lian` |
| Canal do YouTube "Finanças no Japão" (@FinançasnoJapão) | `https://www.youtube.com/channel/UCVjbZS7csMgog6H8X29pFJA` |

O YouTube foi cadastrado pelo endereço com o ID do canal, que não muda e não
tem acento. A página do Facebook é uma **Página**, não o perfil pessoal. Não
existe página separada chamada "Finanças no Japão" no Facebook; a "Lian Alves"
é a única que a Lilly administra.

### Etiquetas (tracking IDs), criadas em 10/12/2026

| Onde o link é publicado | Etiqueta |
|---|---|
| Site financasnojapao.com | `financasnojap-22` (principal e padrão) |
| YouTube | `fnjyoutube-22` |
| Facebook | `fnjfacebook-22` |

- Todo link da Amazon leva o parâmetro `?tag=` da etiqueta do canal onde vai
  ser publicado. Na dúvida, `financasnojap-22`.
- A etiqueta não muda a comissão nem o pagamento. Ela só separa as vendas por
  canal no relatório.
- Para gerar o link: entrar na amazon.co.jp logada na conta de afiliada e usar
  a barra **SiteStripe**, que tem a lista de etiquetas.

### Como os links estão no site hoje

- Só apontam para a **página de coleção** do Furusato na Amazon
  (`https://www.amazon.co.jp/fmc/furusato?tag=financasnojap-22`), nunca para um
  município ou produto (decisão congelada; ver `HANDOVER-SONNET` §13).
- Páginas com link: `amazon-furusato-nozei.html` e `furusato-nozei.html`.
- Todos com `rel="sponsored nofollow noopener"` e aviso em português no texto.

### Relatório (o que já se sabe)

Relatório baixado em 3/12/2026, com dados até 2/12. Os arquivos
`Tracking-Id-…`, `Category-…` e `Linked-Product-03Dec2026-100226.zip` estão na
pasta Downloads da Lilly.

| Etiqueta | Cliques | Pedidos | Enviados | Comissão |
|---|---|---|---|---|
| `financasnojap-22` (site) | 43 | 0 | 0 | — |
| "Other" | 11 | 4 | 3 | ¥552 (2%, categoria "Other") |

- **As vendas qualificadas não vieram pela etiqueta do site.** "Other" não é
  uma etiqueta criada na conta, e o relatório não mostra a origem exata.
  Hipótese não confirmada: link compartilhado sem `?tag=` ou gerado fora do
  site. As etiquetas por canal criadas em 10/12 servem para tirar essa dúvida
  daqui para a frente.
- Doação de Furusato pela Amazon **gera comissão**, de 2%.
- Em 5/12 havia mais ¥280 aguardando envio. Conclusão da época: o gargalo é
  volume de tráfego, não conversão.

---

## 2. Wise (via Partnerize)

| | |
|---|---|
| Situação | Ativa. Links publicados em 3/12/2026 (commit `091351f`) por decisão da Lilly |
| Campanha | JPY, `camref:1101l5R6eV` (campanha `1011l726`), ¥1.400 por ação |
| Página | `como-usar-wise-japao-brasil.html` (3 links, `rel="sponsored nofollow noopener"`, aviso no texto) |
| Deep link usado | `https://wise.prf.hn/click/camref:1101l5R6eV/destination:https%3A%2F%2Fwise.com%2Fbr%2Fsend-money%2Fsend-money-to-brazil-from-japan` |

**Isto muda a decisão nº 19 do `HANDOVER-KAI-2026-11-05.md`**, que condicionava
o link da Wise à aprovação do AdSense **e** da Wise. Em 3/12/2026 a Lilly
mandou pôr os links com a Wise aprovada e o AdSense ainda sem resultado
registrado. O comparador de remessa (`remessa-japao-brasil.html`) continua
**sem** afiliado. Ele só menciona que o guia da Wise tem link de afiliado.

## 3. Rakuten

Links de afiliado do Rakuten (`hb.afl.rakuten.co.jp`) em
`rakuten-furusato-nozei.html`, apontando para a página de coleção. Sem mudança
desde agosto.

---

## 4. Divulgação de afiliado: o que é regra e o que é recomendação

Conferido em 10/12/2026 nas fontes oficiais da Amazon Japão. Não é parecer
jurídico.

### 4.1 Regras oficiais da Amazon Japão

Fonte: **Amazonアソシエイト・プログラム運営規約** (revisão de 20/04/2026),
https://affiliate.amazon.co.jp/help/operating/agreement, e a página de ajuda
https://affiliate.amazon.co.jp/help/node/topic/GPXFHVYZMTGPUMPE.

1. **Frase obrigatória (§5 do contrato).** Exibir de forma destacada esta frase
   ou uma de conteúdo substancialmente igual (実質的に同じ文言):
   > 「Amazonのアソシエイトとして、［nome］は適格販売により収入を得ています。」

   Para este site: 「Amazonのアソシエイトとして、Finanças no Japãoは適格販売により収入を得ています。」
2. **Vale para redes sociais também.** O §1 define "サイト" (site) como o site,
   o **conteúdo em redes sociais** ou o aplicativo do associado. Então o canal
   do YouTube e a página do Facebook também precisam mostrar a frase.
3. **Junto do link, em rede social.** A página de ajuda pede duas coisas:
   - um aviso que cumpra a lei, sempre junto do link compartilhado;
   - a frase do item 1 publicada no "site".
4. **Cumprir a lei de publicidade (§4(b)).** O associado não pode violar
   regras aplicáveis, incluindo as de publicidade e marketing.
5. **Não exagerar a relação com a Amazon (§5).** Não se apresentar como
   parceiro oficial nem nada além de associado.

### 4.2 Anúncio pago e impulsionamento

Desde a revisão de **20/04/2026**, compras de quem chegou por **anúncio pago
ou post impulsionado** com link da Amazon são classificadas como venda **não
qualificada** e **não geram comissão**. A exceção são criadores aprovados
individualmente pela Amazon.

Fonte: Netshop Impress, 16/04/2026, sobre a revisão do contrato. O texto do
contrato consultado em 10/12 não traz essa cláusula com essas palavras; ela
deve estar em outro documento do programa (política ou tabela de comissões).
**Regra prática: nunca impulsionar post nem pagar anúncio com link da Amazon.**

### 4.3 A lei japonesa (ステマ規制)

A regra contra publicidade disfarçada entrou na Lei de Representações
(景品表示法) em 1/10/2023. Ela atinge o "anúncio do anunciante" disfarçado de
opinião de terceiro.

Pelo critério do Consumer Affairs Agency, um texto de afiliado **em que o
anunciante não interferiu** não é considerado anúncio do anunciante. É o caso
do Finanças no Japão com a Amazon. Por isso, a lei sozinha provavelmente não
obriga o selo "PR". A Amazon, porém, exige o aviso pelo contrato (4.1).

### 4.4 Recomendações para cada canal (boa prática, não exigência literal)

A Lilly escolheu esta frase em português em 10/12/2026:

> **"O Finanças no Japão participa do Programa de Associados da Amazon e
> recebe comissões por compras qualificadas feitas pelos links."**

Como a Amazon só fala em "substancialmente igual" e o texto do contrato é em
japonês, a recomendação é usar **a frase em português e, ao lado, a frase
oficial em japonês**.

| Canal | Onde pôr |
|---|---|
| **Site** | Uma vez no rodapé ou em `privacidade.html`/`sobre.html` (as duas frases), e manter os avisos em português que já existem junto dos links |
| **YouTube** | Na aba "Sobre" do canal **e** na descrição de cada vídeo que tiver link da Amazon, antes do corte "…mais" |
| **Página do Facebook** | No "Sobre"/apresentação da página **e** no texto de cada post com link (ou no comentário onde o link estiver): por exemplo "Link de afiliado" ou "#PR" + a frase |

### 4.5 Situação em 11/12/2026

- **Site: feito em 11/12/2026.** As duas frases estão no `footer-bottom` das
  33 páginas públicas, acima do aviso legal — a em português primeiro e a
  oficial em japonês em seguida, no mesmo parágrafo (`<span lang="ja">`). A
  classe `.footer-amazon` usa `--color-text-muted`, mais forte que o resto do
  rodapé, porque o contrato pede que a frase apareça de forma destacada. As
  duas páginas internas (`conceito-visual-novo.html`,
  `gerador-utm-facebook.html`) ficaram de fora de propósito: são `noindex` e
  não têm link de afiliado. Os avisos em português que já existiam junto dos
  links continuam onde estavam.
- **YouTube: feito em 11/12/2026.** A frase em português e a oficial em japonês
  estão no fim da descrição do canal (campo de 1000 caracteres, hoje em 994 —
  resta pouca folga para texto novo ali). A descrição dos vídeos com link da
  Amazon já trazia as duas frases antes do corte "...mais".
- **Facebook: feito em 11/12/2026, parcialmente.** A fanpage é
  **facebook.com/alves.lian** ("Lian Alves", 2.300 seguidores) — não existe
  Página com o nome "Finanças no Japão". Na bio entrou **só a frase oficial em
  japonês**: o campo aceita 255 caracteres, o texto já usava 152, e a frase em
  português tem cerca de 130. Se a frase em português precisar aparecer, será
  preciso encurtar a bio. A seção "Detalhes" da Página não tem campo de texto
  longo.
- Perfil pessoal do Facebook: a regra da casa é não pôr link de afiliado lá,
  só na Página. Isso **não** foi reconferido como cláusula oficial da Amazon
  Japão em 10/12; trate como precaução.

---

## 5. Rastreamento de cliques (UTM)

- Convenção do Facebook: `docs/marketing/utm-facebook.md` e a ferramenta
  interna `gerador-utm-facebook.html`.
- Padrão: `?utm_source=facebook&utm_medium=organic_social&utm_campaign=<tema>&utm_content=<post>`.
  Posts feitos a partir da página "Olho" levam o sufixo `_olho` no
  `utm_content`.
- O link do post do churrasco (novembro) usou `utm_medium=social`, fora do
  padrão. Para os próximos, use `organic_social`.
- Os links de afiliado **não** têm evento de clique no GA4. Foi sugerido em
  5/12 e não foi feito (ver `LEIA-PRIMEIRO` §7).
