# Notas do Projeto Claude (ago–out/2026) — arquivo

> **Arquivo histórico.** Até 10/12/2026 estas notas existiam só na área de
> documentos do Projeto "HUB FINANCEIRO BRASILEIROS NO JAPÃO" no claude.ai
> (`claude/estado-19-08-2026-e-plano-guia-wise.md`). Foram copiadas sem edição
> para o conteúdo não se perder se a assinatura do Claude acabar. Mais recente
> no topo.
>
> Partes já superadas: a "pendência do link de afiliado da Wise" foi resolvida
> em 3/12/2026 (ver `../AFILIADOS-E-CANAIS.md` §2). Os números de títulos e
> descriptions longos foram atualizados em `../LEIA-PRIMEIRO.md` §7. Menções a
> `device_bash`, `get_page_text` e `mcp__claude-in-chrome__*` são ferramentas do
> Claude. A seção "Nota técnica sobre o Git" vale para qualquer assistente que
> grave pelo terminal.

---

# Checagem de GEO em 12/10/2026 — página das eleições

Lilly confirmou: a página `eleicoes-brasil-2026-japao-nagoia/` foi feita
por ela mesma (ou por mim em outra sessão a pedido dela — o ponto é que
é legítima e faz parte do site). Resolve a dúvida de provenance que eu
tinha deixado aberta na checagem de 11/10 abaixo. Contexto da eleição:
1º turno em 04/10/2026, 2º turno (se houver) em 25/10/2026.

Lilly perguntou se o GEO está funcionando bem nessa página. Fui ver os
números reais de novo (Search Console, ao vivo) e o código da página:

**Desempenho (site inteiro, 29/07–09/10/2026):** 110 cliques, 3,94 mil
impressões, CTR média 2,8%, posição média 7,3.

**A página das eleições especificamente:** 17 cliques, 631 impressões,
CTR 2,7%, posição média 7,4 — é a **2ª página mais clicada do site
inteiro**, atrás só de `furusato-nozei.html` (20 cliques). Cresceu desde
a checagem de 11/10 (era 16/615).

**Estrutura GEO da página (verificada no código-fonte real):** schema
`FAQPage` válido com 8 pares Question/Answer, mais `Article`,
`BreadcrumbList`, `Place`/`PostalAddress` pros 5 locais de votação,
`Organization` e `Person`. Bloco "Resposta rápida" no topo, data de
atualização visível (29/09), fontes oficiais citadas no rodapé. É o
pacote completo que IA generativa e Google costumam priorizar — mais
completo, inclusive, que o guia da Wise em structured data (a Wise não
usa `Place`/`PostalAddress`, não se aplica lá).

**Sinal nas buscas:** no top de consultas do site inteiro aparecem
"local de votação em gifu" e a variante sem acento, somando 17
impressões, posição média ~8,5, mas **0 cliques** registrados nelas até
agora. Isso pode ser sinal positivo (o Google já responde direto no
snippet/AI Overview e a pessoa não precisa clicar) ou só significar que
a página ainda não "venceu" o clique nessa posição — **não tenho como
distinguir as duas coisas pelo Search Console**, porque ele mostra
cliques e impressões da Busca tradicional, não se a página está sendo
citada dentro de respostas geradas por IA (Google AI Overview, ChatGPT,
Perplexity etc.). Isso não é uma métrica que o Search Console expõe.

**O que eu não consegui verificar nesta checagem:** tentei abrir o
relatório nativo "Recursos de IA generativa da Pesquisa Google" que
aparece como link dentro do próprio Search Console (seria o dado mais
direto sobre GEO dentro do ecossistema Google), mas os cliques via
automação de navegador não conseguiram abrir esse relatório depois de
várias tentativas — parei de tentar pra não insistir numa ferramenta
que não estava respondendo. Se Lilly quiser, esse relatório pode ser
aberto manualmente dentro do Search Console (aparece como "Abrir
relatório" abaixo do gráfico principal de desempenho).

**Sugestão de teste rápido e gratuito (não executado, só sugerido):**
buscar no Google "local de votação em gifu eleições 2026" e ver se
aparece AI Overview citando financasnojapao.com; ou perguntar direto
num chatbot de IA "onde votar nas eleições 2026 pela jurisdição de
Nagoia" e ver se ele usa/cita a página. Isso dá um sinal mais direto de
GEO do que qualquer coisa disponível no Search Console hoje.

**Ação feita nesta checagem:** só leitura. Nenhuma alteração no site.

> Nota do handover (05/11): em 26/10 esta página foi reorientada para
> "como justificar" (commit `5e12041`); o FAQ hoje tem 12 perguntas.

---

# Checagem de desempenho em 11/10/2026 (Search Console)

Propriedade `sc-domain:financasnojapao.com`. Período: 29/07 a 06/10/2026.

**Totais do período:** 105 cliques, 3.660 impressões, CTR média 2,9%,
posição média 7,4.

**Indexação:** 29 páginas indexadas, 4 não indexadas — mas essas 4 são
duplicatas normais (3 variantes `http`/`www` redirecionando pra versão
canônica `https`, 1 página alternativa com tag canônica adequada,
provavelmente `/index.html` apontando pra `/`). Nenhum conteúdo real
fora do índice.

**Top páginas por clique:**
1. `furusato-nozei.html` — 20 cliques / 218 impressões
2. `eleicoes-brasil-2026-japao-nagoia/` — 16 cliques / 615 impressões
3. `licenca-parental-japao.html` — 12 / 426
4. Home (`/`) — 12 / 64
5. `meu-salario-no-japao.html` — 10 / 361
6. `aposentadoria-nenkin.html` — 5 / 280
7. `auxilio-infantil-japao.html` — 4 / 368
8. `amazon-furusato-nozei.html` — 4 / 73
9. `remessa-japao-brasil.html` — 3 / 163

**Guia da Wise** (`como-usar-wise-japao-brasil.html`): 0 cliques, 79
impressões, posição média 8,5.

**Buscas com mais impressões** (a maioria com 0 clique): "ajuda do leite
no japão 2026" (53), "holerite em japones" (48), variação de "é verdade
auxílio a maternidade no japão" (27), "tabela de aposentadoria no japão"
(25), "furusato nozei como fazer" (22), "cartão de remessa furusato"
(21), "licença paternidade no japão" (17), "local de votação em gifu"
(10+7).

**Ação feita nesta checagem:** só leitura.

---

# Estado em 19/08/2026 — guia da Wise publicado e corrigido

URL: `https://financasnojapao.com/como-usar-wise-japao-brasil.html`

1. **Commit `3207698`** — página completa, `img/hero-wise-mobile.webp`,
   `img/og-wise.jpg`, link contextual em `remessa-japao-brasil.html`
   ("Continue por aqui") e entrada no `sitemap.xml`. 3 blocos JSON-LD
   (`Article` + `BreadcrumbList` + `FAQPage`), FAQ visível idêntico ao
   schema.
2. **Commit `c58f053`** — correção factual pedida por auditoria externa.

O bloco "quatro números" em menta é exceção aprovada pela Lilly
**só nesta página**, sem mudar o padrão global.

## O que a correção `c58f053` mudou

1. Verificação de identidade no Japão: regra específica por tipo de
   residente (fonte `wise.com/help/articles/2968293/getting-verified-in-japan`).
2. Removida a afirmação de que pagar com saldo faz chegar "em minutos";
   entraram os prazos documentados nas páginas oficiais de JPY e BRL.
3. Cartão de débito japonês aceito em JPY; crédito, dinheiro e conta de
   terceiro não aceitos (fonte `wise.com/help/articles/2932156/guide-to-jpy-transfers`).
4. Removida afirmação não documentada sobre devolução de Pix/TED quando o
   nome não bate com o CPF.
5. Exemplo de custo reconferido no simulador real: 200.000 JPY → R$ 6.460,11
   pagando por furikomi (consulta de 19/08/2026), com data e aviso.
6. 5 fontes oficiais da Wise listadas.

## Link de afiliado da Wise — regra que continua valendo

Nenhum link real de afiliado da Wise entra antes de **duas aprovações
separadas** — AdSense E programa de afiliado da Wise (campanha JPY) —
confirmadas pela Lilly em conversa, nunca por dedução. Situação em 19/08:
campanhas GBP e JPY enviadas, aguardando análise. Se o AdSense for negado,
não inserir o link até analisar o motivo. **Não reconfirmado desde 19/08.**

## Git sem apagar arquivos (contorno usado quando `.git/index.lock` travava)

1. Índice temporário (`GIT_INDEX_FILE=...`) + `read-tree HEAD` +
   `update-index <arquivos>` + `write-tree`.
2. `git commit-tree <tree> -p <HEAD> -m "..."`.
3. Escrever o hash em `.git/refs/heads/main`.
4. Reconstruir o índice real a partir do novo HEAD e copiar por cima.

Só relevante em ambiente sandbox sem permissão de exclusão. Com Git normal
no Windows (GitHub Desktop), não é necessário.
