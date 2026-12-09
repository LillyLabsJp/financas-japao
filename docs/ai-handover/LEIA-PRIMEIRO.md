# LEIA PRIMEIRO — Finanças no Japão

Documento de entrada do projeto. Escrito em **3 de dezembro de 2026** para a
passagem da execução técnica ao **Kai**. Vale para qualquer assistente que
assumir o site.

> **Este arquivo substitui o estado descrito nos documentos anteriores.** Onde
> ele e outro documento divergirem sobre *estado* (commit, páginas, pendências),
> vale este. As *regras permanentes* continuam nos documentos de origem,
> indicados na seção 2.

---

## 1. O projeto em cinco linhas

- **Site:** https://financasnojapao.com — guias e calculadoras financeiras em
  português para brasileiros que moram no Japão.
- **Tecnologia:** HTML, CSS e JavaScript puros. Sem framework, sem build.
- **Hospedagem:** GitHub Pages, branch `main` do repositório
  https://github.com/LillyLabsJp/financas-japao. Deploy automático após o push
  (1 a 3 minutos).
- **Dona:** Lilly. Decide estratégia, redesenho, conteúdo fiscal e tudo que
  envolva conta (AdSense, afiliados, Search Console).
- **Papel do assistente:** executor técnico — editar, testar, publicar, conferir
  e relatar.

---

## 2. Ordem de leitura

1. **Este arquivo**, inteiro.
2. `COMO-TRABALHAR-COM-LILLY.md` — como ela gosta de trabalhar. Curto e
   essencial.
3. `HANDOVER-SONNET.md`, **somente as seções 9 a 17**: convenções de imagem,
   padrão visual, SEO, regras de conteúdo fiscal, **decisões congeladas (§13)**,
   limites de autonomia, protocolos. Essas regras continuam valendo.
   As seções 3, 6, 7, 18 e 19 desse arquivo estão **desatualizadas** (param em
   6 de agosto) — use a seção 5 abaixo no lugar delas.
4. `ROADMAP-E-IDEIAS.md` — só quando a tarefa for de planejamento. Ideia
   listada lá **não é** tarefa autorizada.
5. `ETAPA-6-PROXIMOS-PASSOS-2026-08-14.md` — diário de agosto a outubro. Útil
   como histórico e pelas lições (aviso "valide antes de afirmar", regras de
   imagem, bug da `deducaoTrabalho`). Não é lista de tarefas atual.

`START-SONNET.md`, as auditorias de agosto e a pasta `arquivo/` são histórico.

---

## 3. Onde está o quê

| | |
|---|---|
| Pasta do projeto no computador da Lilly | `C:\Users\lilia\GitHub\financas-japao` |
| Último commit publicado | `a435866` — 3 dez 2026 — "Atualiza faixa e pagina das Eleicoes 2026 para o prazo do 2o turno" |
| Páginas públicas | 33, todas no `sitemap.xml` |
| Páginas internas (noindex, bloqueadas no `robots.txt`) | `conceito-visual-novo.html`, `gerador-utm-facebook.html` |
| Redirecionamento | `onde-fazer-furusato-nozei.htm` → versão `.html` (noindex) |
| Índice para IAs | `llms.txt` — atualizar a linha da página quando o título ou a descrição mudarem |
| Regras fiscais usadas nas calculadoras | `tax-rules-2026.json` |

> ⚠ **Armadilha de pasta.** `C:\Users\lilia\GitHub` **também** é um repositório
> Git — uma cópia antiga, parada em agosto (commit `942490c`). O projeto de
> verdade é a subpasta `financas-japao`. Editar a pasta de cima não publica nada
> e cria confusão. Confira sempre o último commit antes de mexer.

---

## 4. Como publicar — o fluxo que funciona

1. Editar os arquivos na pasta `C:\Users\lilia\GitHub\financas-japao`.
2. No **GitHub Desktop**: conferir se a lista de alterações tem **só** os
   arquivos esperados → escrever o *Summary* → **Commit to main** →
   **Push origin**.
3. Esperar 1 a 3 minutos e abrir a URL publicada com parâmetro de cache
   (`?v=20261203a`) para conferir.

Detalhes que já custaram tempo:

- **Não rodar `git` de escrita (commit, status, pull) por terminal isolado/sandbox
  na pasta da Lilly.** Deixa `.git/index.lock` para trás e trava o GitHub
  Desktop. Para ler arquivos, tudo bem. Para gravar no Git, use o GitHub Desktop.
- O aviso amarelo do GitHub Desktop sobre **LF/CRLF** é normal. O repositório
  é LF; o Windows converte na saída. Não é erro e não precisa de commit próprio.
- **Controle de tela do GitHub Desktop funciona** (testado em 3/12/2026), mas
  exige liberar **dois** itens: o aplicativo "GitHub Desktop" **e** o processo
  `githubdesktop.exe` da pasta `app-3.6.10`. Só com o primeiro, a janela fica
  escondida. (O `ETAPA-6` diz que não funciona — estava desatualizado.)
- Quando a Lilly for commitar ela mesma, entregue **Summary e Description
  prontos**, em bloco de código, para copiar e colar.
- Convenção de commit: `COMO-TRABALHAR-COM-LILLY.md`, seção 3.1 (Summary sem
  acento, verbo no presente; Description explica o porquê). Uma tarefa por commit.

---

## 5. Inventário das 33 páginas públicas

Agrupadas por tema. ★ = tem calculadora/ferramenta interativa.

**Furusato Nozei (9)** — o núcleo do site
`furusato-nozei.html` ★ (pilar + calculadora de limite) ·
`o-que-e-furusato-nozei.html` · `furusato-nozei-vale-a-pena.html` ·
`onde-fazer-furusato-nozei.html` · `one-stop-furusato-nozei.html` ·
`como-conferir-desconto-furusato-nozei.html` ·
`melhores-presentes-furusato-nozei.html` · `amazon-furusato-nozei.html` ·
`rakuten-furusato-nozei.html`

**Salário e impostos (5)**
`meu-salario-no-japao.html` ★ · `entenda-seu-holerite-japao.html` ·
`imposto-residencial-juminzei.html` ★ · `nenmatsu-chosei-2026.html` ·
`dependentes-no-brasil.html` ★

**Família (7)**
`beneficios-familia-japao.html` · `auxilio-infantil-japao.html` ·
`auxilio-parto-japao.html` · `auxilio-mae-solo-japao.html` ·
`licenca-parental-japao.html` · `reducao-jornada-japao.html` ·
`isencao-nenkin-bebe.html`

**Dinheiro e aposentadoria (4)**
`aposentadoria-nenkin.html` ★ · `remessa-japao-brasil.html` ★ ·
`como-usar-wise-japao-brasil.html` · `kakeibo-japao.html` ★

**Vida no Japão (4)**
`working-holiday-japao.html` · `visto-permanente-japao-novas-regras.html` ·
`checklist-visto-japao.html` ·
`eleicoes-brasil-2026-japao-nagoia/` (página em pasta: caminhos internos
começam com `/`)

**Institucionais (4)**
`index.html` · `sobre.html` · `contato.html` · `privacidade.html`

O que entrou depois de 6 de agosto (e por isso não está no `HANDOVER-SONNET`):
Wise (19/08), menu reagrupado de 9 para 6 itens (03/09), Eleições 2026 (29/09,
virou "como justificar" em 26/10), visto permanente e checklist (07/10), tópico
"Vida no Japão" no menu e no rodapé (07/10), Kakeibo (09/10), nenmatsu chōsei
2026 (26/10), correção da tabela mensal de dezembro na calculadora de salário
(05/11).

---

## 6. Calendário — datas que pedem ação

| Data | O que acontece | O que fazer |
|---|---|---|
| até 31/12/2026 | Fim do ano do Furusato Nozei — pico de busca do site | Nenhuma mudança técnica pedida. Se a Lilly quiser divulgar, é decisão dela |
| 10/01/2027 | Prazo de **chegada** do formulário One-Stop em papel | Já está correto nas páginas. Não alterar |
| jan/2027 | A Embaixada do Japão prevê reabrir os pedidos do Working Holiday (cota de 2027: até 500) | Quando sair a data, atualizar `working-holiday-japao.html`: tabela "em números", linha do tempo, quadro "Situação das inscrições", FAQ "Quando abrem…" (visível **e** JSON-LD), datas, `sitemap.xml` e `llms.txt`. Conferir também os consulados além de Brasília e Rio |
| 01/01/2027 | A calculadora do jūminzei passa sozinha para a renda de 2026 (dedução de salário de ¥740.000) | Nada a fazer: a troca é por data, no código (`ANO_DA_RENDA`). Só conferir que o texto "Em dezembro de 2026..." da calculadora ainda faz sentido e atualizá-lo |
| quando o gensen de 2027 existir (dez/2027) | A simulação detalhada do Furusato pergunta "gensen de 2025 ou 2026" | Trocar as opções para 2026/2027 e a tabela `basicaIR2025` pela do ano anterior. Padrão sempre no ano **mais antigo** (o erro cai para o lado seguro) |
| renda de 2028 | Acaba o adicional de ¥50.000 na dedução de salário (¥740.000 volta a ¥690.000) e o adicional da dedução básica de 2026–2027 | Revisar `deducaoTrabalho` e `basicaIR` nas quatro calculadoras antes do nenmatsu de 2028 |
| **08/01/2027** | Vence o prazo de justificativa do **2º turno** das Eleições 2026 | **Depois dessa data:** (1) remover a faixa da home — bloco entre `AVISO TEMPORARIO ELEICOES 2026 — INICIO` e `— FIM` no `index.html`; (2) revisar a página de eleições para "perdeu os prazos: como regularizar" (multa de R$ 3,51 por turno; justificativa em cartório até 30 dias após voltar ao Brasil), conferindo de novo no TSE; (3) atualizar as 4 datas de atualização listadas no comentário do topo da página, o `lastmod` no `sitemap.xml` e a linha no `llms.txt` |

---

## 7. Pendências reais, em ordem

Conferidas em 3/12/2026 contra os arquivos (não só copiadas das notas antigas).

1. **AdSense — situação desconhecida.** A revisão foi pedida em 16/08; o
   resultado nunca foi registrado nos documentos. Perguntar à Lilly antes de
   qualquer trabalho de "valor de conteúdo". O clique de revisão é sempre dela.
2. **Jūminzei e a reforma de 2026 — lacuna assumida.** A página do nenmatsu
   chōsei declara que não afirma nada sobre o imposto residencial porque isso
   não foi conferido. Conteúdo fiscal: só com fonte oficial e aval da Lilly.
3. **Duas pautas do Furusato ainda não escritas:** "Furusato com financiamento
   imobiliário" e "Posso doar ganhando pouco?". Decisão editorial da Lilly.
4. **10 títulos acima de 65 caracteres** (amazon-, como-conferir-, vale-a-pena,
   index, melhores-presentes, o-que-e, onde-fazer, one-stop, rakuten-,
   working-holiday) e **8 descriptions acima de 165** (amazon-,
   beneficios-familia, furusato-nozei, index, isencao-nenkin-bebe, o-que-e,
   rakuten-, working-holiday). Editorial — várias dessas páginas já ranqueiam.
5. **Quatro padrões de hero convivem:** `.rk-hero-foto` (5 páginas, o melhor),
   `fam-hero--foto` (7), `hero-grid` (7), `holerite-hero` (5). Unificar é
   redesenho — precisa de autorização.
6. **Home mostra "Atualizado em julho de 2026".** Só trocar quando a home tiver
   mudança real de conteúdo — data de atualização não é enfeite.
7. **`og:image:alt` da página de eleições** ainda descreve a arte antiga ("onde
   votar"). A imagem social também. Baixa prioridade; some quando a página for
   revisada depois de 8/1.
8. `img/kakeibo-folha-exemplo.webp` existe e **não deve ser conectado** como
   está (motivo no `ETAPA-6`, nota de 26/10).

**Revisão fiscal das calculadoras feita em 3/12/2026** (commit `1a5a156`): Furusato
(simples e detalhada), jūminzei, dependentes e salário conferidos contra a NTA, o Kyōkai
Kenpo, o MHLW e as prefeituras. As quatro páginas dizem "Informações de dezembro de
2026". Nova regra fixa: **toda calculadora fiscal mostra a data em que as regras foram
conferidas**, e essa data só muda quando alguém conferir de novo na fonte.

**Amazon Associates: conta aprovada** (Lilly, 3/12/2026). A exigência das 3
vendas qualificadas até janeiro deixou de ser pendência. A tag do site é
`financasnojap-22`; os relatórios da Amazon ficam no painel dela.

**Resolvidos desde agosto** (constam como pendentes em documentos antigos):
botões de compartilhar no pilar · mudança de outubro/2026 no pilar · guia da
Wise · tabela mensal de dezembro na calculadora de salário · bug da
`deducaoTrabalho` nas três calculadoras.

---

## 8. As regras que mais importam

O resumo. A versão completa está nas seções indicadas.

1. **Valide antes de afirmar.** O erro mais repetido neste projeto foi dizer
   que algo "faltava" a partir de uma busca por texto. Presença de seção,
   classe ou âncora exige abrir o arquivo. (`ETAPA-6`, aviso de 17/08)
2. **Conteúdo fiscal, prazo, valor ou cálculo:** só com fonte oficial japonesa
   (ou TSE/Receita, quando for Brasil) e aval da Lilly. Para tabela do NTA, use
   as páginas Tax Answer em HTML, não o PDF. (`HANDOVER-SONNET` §12)
3. **Quando atualizar um valor de tabela fiscal, confira a faixa inteira**, não
   só o número. (`ETAPA-6`, nota de 26/10)
4. **`lastmod` só muda quando o conteúdo muda de verdade.**
5. **Não publicar o que não foi pedido. Uma tarefa por commit.**
6. **Decisões congeladas** — identidade visual, âncora `#onestop`, afiliado só
   para página de coleção, aviso de afiliado visível, anúncios automáticos do
   AdSense desligados etc. (`HANDOVER-SONNET` §13)
7. **Nada de página fina só para pendurar afiliado.** O site já foi recusado
   uma vez no AdSense por "conteúdo de baixo valor".
8. **Ação em conta (AdSense, afiliados, Search Console, pagamentos) é da
   Lilly.** O assistente prepara; ela clica.

---

## 9. Prompt para abrir a primeira conversa

> Você vai assumir a execução técnica do site Finanças no Japão
> (https://financasnojapao.com, repositório LillyLabsJp/financas-japao, branch
> `main`, pasta local `C:\Users\lilia\GitHub\financas-japao`).
>
> Leia, nesta ordem: `docs/ai-handover/LEIA-PRIMEIRO.md` inteiro;
> `docs/ai-handover/COMO-TRABALHAR-COM-LILLY.md`; e as seções 9 a 17 de
> `docs/ai-handover/HANDOVER-SONNET.md`.
>
> Antes da primeira tarefa, confirme: último commit, se há alterações não
> commitadas, se o site abre, e quais acessos você tem nesta sessão (arquivos,
> GitHub Desktop, navegador).
>
> Antes de cada tarefa, diga em até cinco linhas o que entendeu, quais arquivos
> vai mexer, o resultado esperado e o risco real, se houver. Depois execute,
> teste, publique (ou me entregue Summary e Description prontos para o GitHub
> Desktop) e informe: arquivos alterados, commit, URL conferida e pendências.
>
> Não mude conteúdo fiscal, design aprovado, domínio ou hospedagem sem minha
> autorização. Não me peça o que está no repositório ou nestes documentos.
