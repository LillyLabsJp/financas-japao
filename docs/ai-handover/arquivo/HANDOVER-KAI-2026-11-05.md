> **Arquivo histórico.** Cópia fiel do `HANDOVER-KAI.md` entregue à Lilly em
> 5/11/2026 (guardado no OneDrive dela, pasta `GERAL\FINANCAS NO JPN`). O
> **estado** descrito aqui foi substituído por `../LEIA-PRIMEIRO.md`. As
> decisões (seção 5) e o design (seção 7) continuam valendo, menos a decisão
> nº 19: ver `../AFILIADOS-E-CANAIS.md` §2. "Este pacote" e `site/` se referem
> ao ZIP de 5/11, não ao repositório.

# HANDOVER-KAI — Finanças no Japão

Transferência do desenvolvimento e da continuidade do site
**financasnojapao.com** para o Kai.

- **Data do pacote:** 5 de novembro de 2026
- **Estado capturado:** commit `88462c1` da branch `main` (26/10/2026, "Registra no handover a pagina nova e o bug da deducao"). A pasta local da Lilly estava limpa e sincronizada com o GitHub nesse commit. Nada foi alterado no site para montar este pacote.
- **Dona do projeto:** Lilly (Lian Alves). Ela decide estratégia, design, conteúdo fiscal e publicação.

> **Regra de ouro herdada de todas as sessões anteriores:** o repositório e o
> site publicado são a fonte da verdade. Antes de afirmar que "falta X na
> página Y", abra o arquivo. Busca por texto literal já produziu seis falsos
> positivos neste projeto — o mesmo bloco existe com classes e títulos
> diferentes em páginas diferentes (ver "SEO/GEO" abaixo).

---

## 0. O que tem neste pacote

```
financas-japao-handover-2026-11-05/
├── HANDOVER-KAI.md                  este documento
├── site/                            o projeto inteiro, no commit 88462c1
│   ├── *.html, style.css, main.js, calculadora-remessa.js, tax-rules-2026.json
│   ├── img/                         159 imagens (WebP, JPEG, PNG, SVG)
│   ├── eleicoes-brasil-2026-japao-nagoia/index.html
│   ├── robots.txt, sitemap.xml, llms.txt, ads.txt, CNAME, favicon.svg, .gitignore
│   ├── 65f6609c370ba3edfac2cb817cf05058.txt   chave pública do IndexNow (Bing)
│   ├── inter-variable.woff2         fonte auto-hospedada
│   ├── PLANO-HOLERITE-V1.md, PLANO-QUIZ-TRIAGEM-FAMILIA.md
│   └── docs/
│       ├── ai-handover/             toda a documentação operacional existente
│       └── marketing/               posts e UTM do Facebook
└── documentacao-extra/              NÃO está no repositório
    ├── NOTAS-PROJETO-CLAUDE-ago-out-2026.md   Search Console, GEO, guia da Wise
    ├── HISTORICO-GIT-COMPLETO.txt             215 commits com a explicação de cada um
    ├── INVENTARIO-PAGINAS.csv                 35 páginas medidas por script
    └── IMAGENS-SEM-REFERENCIA-APARENTE.txt    59 imagens que nada cita (não apagar sem conferir)
```

**Use o pacote para ler e entender. Para trabalhar, clone o repositório**
(`https://github.com/LillyLabsJp/financas-japao`). O pacote não tem a pasta
`.git`, e a cópia de `docs/ai-handover/ETAPA-6-...md` tem uma linha diferente
do repositório (ver seção 11).

### Ordem de leitura sugerida

1. Este arquivo.
2. `site/docs/ai-handover/COMO-TRABALHAR-COM-LILLY.md` — como ela gosta de trabalhar. Curto e importante.
3. `site/docs/ai-handover/ETAPA-6-PROXIMOS-PASSOS-2026-08-14.md` — é o handover **vivo**: começa em 14/08 e recebeu notas até 26/10. As últimas três seções são o estado mais recente.
4. `site/docs/ai-handover/HANDOVER-SONNET.md` — base técnica e as 18 decisões congeladas. **Escrito em 6/08**: o inventário de páginas, o sitemap ("10 URLs") e o fluxo de publicação dele estão desatualizados. Este documento substitui essas partes.
5. `site/docs/ai-handover/ROADMAP-E-IDEIAS.md` — só para estratégia. Nada ali é tarefa autorizada.
6. `START-SONNET.md` — prompt de abertura usado com o Claude. O "último commit conhecido" dele (`37a1949`) está velho.

---

## 1. Estado atual

### Arquitetura e tecnologia

| | |
|---|---|
| Tipo | Site estático, arquivos planos na raiz do repositório |
| Tecnologia | HTML, CSS e JavaScript puros. **Sem framework, sem build, sem gerador estático, sem `package.json`, sem dependências** |
| CSS | Um `style.css` compartilhado (≈57 KB). Várias páginas têm também um bloco `<style>` local com prefixo próprio (`onp-`, `rk-`, `fam-`, `vp-` etc.). Ao mexer em estilo, olhe os dois lugares |
| JS compartilhado | `main.js` — só o cabeçalho: menu sanduíche, submenus que abrem no toque, busca |
| JS de página | Calculadoras ficam em `<script>` inline na própria página. Exceção: `calculadora-remessa.js` |
| Dados | `tax-rules-2026.json` — tabelas de seguro social e imposto retido, lidas por `meu-salario-no-japao.html` via `fetch` |
| APIs externas | Só a remessa: cotação em tempo real de `api.frankfurter.app` e `open.er-api.com`, públicas, **sem chave** |
| Fonte | Inter variável, auto-hospedada (`inter-variable.woff2`) |
| Rastreamento | GA4 `G-SXT07923FC` em todas as páginas públicas |
| Anúncios | Carregador do AdSense (`ca-pub-7619725083686359`) em todas as páginas públicas, exceto a de eleições. Anúncios automáticos **desligados** |

Nenhum dado digitado pelo leitor sai do navegador: as calculadoras não
fazem `fetch` com os valores. O Kakeibo e o checklist do visto salvam no
`localStorage` do próprio leitor (`fnj-kakeibo-v2` e a chave do checklist).
Isso está declarado nas páginas e na política de privacidade — **não mudar
sem atualizar `privacidade.html`**.

### Onde fica cada tipo de arquivo

| O quê | Onde |
|---|---|
| Páginas | Raiz (`*.html`). Única exceção: `eleicoes-brasil-2026-japao-nagoia/index.html` (URL com barra final) |
| Imagens | Sempre `img/`, caminho **relativo e sem barra inicial** (`img/hero-wise.webp`) |
| Ícones da família | `img/icones-familia/` (SVG + sprite) |
| Estilo | `style.css` + `<style>` local da página |
| Documentação | `docs/ai-handover/` (operacional), `docs/ai-handover/arquivo/` (histórico), `docs/marketing/` |
| Planos antigos | `PLANO-HOLERITE-V1.md`, `PLANO-QUIZ-TRIAGEM-FAMILIA.md` na raiz (já executados; ficam como registro) |

Cuidado com cache: `style.css` e `main.js` são chamados com parâmetro
(`style.css?v=2026-08-13b`). A página de eleições usa `/style.css?v=2026-08-19`
com barra inicial, porque está numa subpasta.

### Como rodar e testar localmente

Não há build. Basta um servidor HTTP na raiz do projeto:

```bash
cd financas-japao
python3 -m http.server 8000
# abrir http://localhost:8000/
```

Não abra os HTML com duplo clique (`file://`): o link "Início" usa `/`, a
página de eleições usa caminhos com barra inicial, e o `fetch` do
`tax-rules-2026.json` é bloqueado fora de um servidor.

Testes que o projeto sempre fez antes de publicar (todos por script, não por
captura de tela):

- tags HTML balanceadas;
- todo bloco JSON-LD com `json.loads` válido;
- **FAQ visível idêntico ao `FAQPage` do schema** (pergunta e resposta, na mesma ordem);
- links internos, âncoras e imagens locais existentes;
- desktop e celular (390 px de largura), conferindo os breakpoints;
- depois do deploy: abrir a URL publicada com `?v=N` e medir por JavaScript (`document.title`, `naturalWidth` das imagens).

Estado medido em 05/11 neste pacote: **0 links ou imagens locais quebrados,
0 blocos JSON-LD inválidos, 0 canonicals divergentes da URL** nas 35 páginas.

### Como publicar

| | |
|---|---|
| Hospedagem | GitHub Pages servindo a branch `main` do repositório `LillyLabsJp/financas-japao` |
| Deploy | Automático depois do push. Leva 1 a 3 minutos. Não há etapa extra |
| Verificação | Abrir a URL com `?v=N` (há cache de CDN) |

Fluxo real hoje:

1. Editar os arquivos na pasta local da Lilly: `C:\Users\lilia\GitHub\financas-japao`.
2. Ela faz o commit e o push pelo **GitHub Desktop** (Summary + Description). As credenciais ficam no Windows dela; nenhum assistente fez `git push` direto até hoje.
3. Esperar o deploy e conferir a URL publicada.

**Atenção a duas pastas:** existe uma cópia **velha** do repositório em
`C:\Users\lilia\GitHub` (a pasta-mãe), parada em 17/08 e com arquivos
aparecendo como modificados. **Não trabalhe nela.** A correta é a subpasta
`financas-japao`. A pasta antiga no OneDrive foi apagada em 19/08 de propósito.

Convenção de commit (visível no histórico e pedida pela Lilly):
**Summary** em uma linha, português **sem acento**, verbo no presente,
dizendo o que a mudança faz. **Description** com o porquê, o que foi
verificado e o que ficou de fora, linhas de até ~75 caracteres. Uma tarefa
por commit. Quando ela for commitar, entregue os dois campos prontos em
bloco de código.

Armadilha conhecida no Windows: `core.autocrlf=true`. Diferença só de quebra
de linha (LF/CRLF) não é mudança — não commitar sem falar com ela.

### Domínio e hospedagem (sem credenciais)

| | |
|---|---|
| Domínio | `financasnojapao.com` (arquivo `CNAME` na raiz) |
| URL canônica | `https://financasnojapao.com/` — `http` e `www` redirecionam para ela |
| Search Console | propriedade de domínio `sc-domain:financasnojapao.com` |
| Analytics | GA4 `G-SXT07923FC` (a propriedade antiga `G-1E9NS612TP` foi removida de propósito em 14/08) |
| AdSense | `ca-pub-7619725083686359`, autorizado em `ads.txt` |
| IndexNow (Bing) | chave pública no arquivo `65f6609c...txt` da raiz — não apagar |
| E-mail público | `contato@financasnojapao.com` |
| Visibilidade do repositório | não confirmada formalmente; conferir no GitHub antes de assumir |

Onde o domínio foi registrado e a configuração de DNS **não estão
documentados** em nenhum arquivo. Não mexer em `CNAME`, DNS ou nas
configurações do GitHub Pages sem a Lilly.

---

## 2. Estrutura atual do conteúdo

33 URLs públicas no `sitemap.xml`, mais 2 páginas internas `noindex`
(`conceito-visual-novo.html`, `gerador-utm-facebook.html`, bloqueadas no
`robots.txt`) e 1 redirecionamento (`onde-fazer-furusato-nozei.htm` →
`.html`, por meta refresh). Detalhes medidos de cada página em
`documentacao-extra/INVENTARIO-PAGINAS.csv`.

### Clusters, páginas-pilar e URLs

Todas as URLs começam com `https://financasnojapao.com/`.

**Furusato Nozei** — o cluster que mais importa (temporada out–dez)

| Página | Papel |
|---|---|
| `furusato-nozei.html` | **Pilar e hub do site.** Guia + calculadora de limite + tabela comparativa. Página mais clicada |
| `o-que-e-furusato-nozei.html` | Entrada do zero, para quem nunca ouviu falar |
| `onde-fazer-furusato-nozei.html` | Comparativo de portais |
| `amazon-furusato-nozei.html` | Passo a passo pela Amazon (afiliado) |
| `rakuten-furusato-nozei.html` | Passo a passo pelo Rakuten, 6 cards (afiliado) |
| `melhores-presentes-furusato-nozei.html` | Como escolher o presente |
| `furusato-nozei-vale-a-pena.html` | Quando compensa, os ¥2.000 |
| `one-stop-furusato-nozei.html` | Formulário One-Stop campo a campo |
| `como-conferir-desconto-furusato-nozei.html` | Onde ver a dedução no aviso do jūminzei |

**Impostos e salário**

| Página | Papel |
|---|---|
| `nenmatsu-chosei-2026.html` | Ajuste de fim de ano 2026 (nova, 26/10) |
| `imposto-residencial-juminzei.html` | Jūminzei + simulador |
| `dependentes-no-brasil.html` | Dependentes no exterior + calculadora |
| `entenda-seu-holerite-japao.html` | Holerite anotado campo a campo |
| `meu-salario-no-japao.html` | Calculadora de salário líquido |

**Família** — pilar: `beneficios-familia-japao.html` (quiz de triagem)

`auxilio-parto-japao.html`, `isencao-nenkin-bebe.html`,
`auxilio-infantil-japao.html` (calculadora por idade),
`licenca-parental-japao.html`, `reducao-jornada-japao.html`,
`auxilio-mae-solo-japao.html`.

**Aposentadoria, remessa e orçamento** (no menu: "Trabalho")

`aposentadoria-nenkin.html` (calculadora), `remessa-japao-brasil.html`
(comparador **sem afiliado**), `como-usar-wise-japao-brasil.html` (guia da
Wise), `kakeibo-japao.html` (planejador).

**Vida no Japão**

`visto-permanente-japao-novas-regras.html`, `checklist-visto-japao.html`,
`working-holiday-japao.html`, `eleicoes-brasil-2026-japao-nagoia/`.

**Institucionais:** `/` (home), `sobre.html` (autoria e método, E-E-A-T),
`contato.html`, `privacidade.html`.

### Calculadoras e ferramentas

| Página | Ferramenta | Observação técnica |
|---|---|---|
| `furusato-nozei.html` | Limite de doação | Função `deducaoTrabalho` inline; margem de segurança e arredondamento para baixo **de propósito** |
| `imposto-residencial-juminzei.html` | Simulador do jūminzei | Mesma `deducaoTrabalho` (cópia) |
| `dependentes-no-brasil.html` | Redução por dependente | Mesma `deducaoTrabalho` (cópia) |
| `meu-salario-no-japao.html` | Salário líquido | Lê `tax-rules-2026.json`; **vigência declarada: jan–nov 2026** |
| `aposentadoria-nenkin.html` | Resgate × aposentadoria | — |
| `remessa-japao-brasil.html` | Comparador de remessa | `calculadora-remessa.js`, cotação ao vivo |
| `auxilio-infantil-japao.html` | Valor por idade dos filhos | — |
| `beneficios-familia-japao.html` | Quiz de triagem | Lógica ramificada |
| `kakeibo-japao.html` | Planejador em 3 abas + folha A4 | `localStorage` `fnj-kakeibo-v2` |
| `checklist-visto-japao.html` | Checklist renovação/permanente | `localStorage`, imprimir |
| `gerador-utm-facebook.html` | Gerador de UTM (interno, `noindex`) | Ver `docs/marketing/utm-facebook.md` |

> **Dívida técnica importante:** `deducaoTrabalho` existe em **três cópias**.
> Em 26/10 um bug nela (piso novo com teto e faixa velhos) inflava o
> imposto residencial em até ¥19.000 e o limite do Furusato em até ¥4.000
> para salários entre ¥1.625.000 e ¥2.200.000. Foi corrigido nas três
> (commit `75f9c9f`). Qualquer atualização fiscal precisa tocar as três e
> conferir **a faixa inteira**, não só o número que mudou. Unificar em um JS
> compartilhado faz sentido, mas é mudança de arquitetura em conteúdo fiscal:
> só com autorização.

### Menu (igual em todas as páginas, controlado por `main.js`)

```
Início
Furusato Nozei ▾  pilar, o que é, Amazon, Rakuten, onde fazer, presentes, vale a pena, One-Stop, conferir desconto
Impostos ▾        nenmatsu chōsei 2026, imposto residencial, dependentes, holerite, salário
Família ▾         todos os benefícios, parto, isenção nenkin, auxílio infantil, licença, redução de jornada, mãe solo
Trabalho ▾        aposentadoria, remessa
Vida no Japão ▾   visto permanente, checklist do visto, Working Holiday, Eleições 2026
Sobre
```

O rodapé repete os tópicos. **Kakeibo e Wise não estão no menu** e recebem
poucos links do corpo de texto (Kakeibo: 2 páginas; Wise: 3). Ver pendências.

### Links internos que importam

- `furusato-nozei.html` é o hub: todo o cluster aponta para ele e para `#calculadora`.
- Âncora do One-Stop no Rakuten é **`#onestop`**, sem hífen.
- `remessa-japao-brasil.html` → `como-usar-wise-japao-brasil.html` ("Continue por aqui").
- Working Holiday e Mãe solo ganharam links editoriais em 13/08 porque estavam isoladas (motivo AdSense).
- Regra: quando a dúvida se resolve dentro do site, usar link interno ou âncora, não link externo.

---

## 3. SEO e GEO — o que já está implementado

| Item | Como está |
|---|---|
| `<title>` e meta description | Próprios em todas as páginas. Sufixo ` \| Finanças no Japão` |
| Canonical | Absoluto `https://financasnojapao.com/...` em todas. 0 divergências em 05/11 |
| Robots | Páginas internas com `noindex`; muitas páginas de conteúdo com `index,follow,max-image-preview:large,max-snippet:-1,max-video-preview:-1` |
| `sitemap.xml` | 33 URLs. **`lastmod` só muda quando o conteúdo muda de verdade** (já foi inflado por um commit de rodapé e revertido) |
| `robots.txt` | Libera tudo, bloqueia `conceito-visual-novo.html`, `og-source.html`, `gerador-utm-facebook.html`, aponta o sitemap e cita o `llms.txt` |
| `llms.txt` | Índice em markdown para modelos de linguagem (convenção llmstxt.org), com autoria, método e todas as páginas por tema. **Atualizar a cada página nova** |
| IndexNow | Arquivo de chave na raiz, para avisar o Bing |
| Um `<h1>` por página | Sim, com hierarquia coerente |
| Texto rastreável | Todo conteúdo importante em HTML. Títulos e números dos cards **nunca** dentro de imagem |
| `alt` | Descritivo, em português, em todas as imagens |

### Dados estruturados (JSON-LD, sempre inline no `<head>`)

Não há arquivo de schema separado.

| Tipo | Onde |
|---|---|
| `WebSite` + `Organization` | Home |
| `Article` + `BreadcrumbList` + `Person` + `Organization` | Guias em geral |
| `WebPage` (+ `BreadcrumbList`) | Maior parte do cluster Furusato e da Família |
| `FAQPage` | 29 páginas com FAQ visível — **sempre idêntico ao FAQ visível** |
| `WebApplication` (+ `Offer` grátis) | Furusato, nenkin, jūminzei, dependentes, remessa, Kakeibo |
| `HowTo` + `HowToStep` | Amazon, Rakuten, One-Stop, conferir desconto, auxílio-parto |
| `CreativeWork` (citações) | Fontes oficiais citadas no schema de várias páginas |
| `AboutPage` / `ContactPage` | Sobre / Contato |
| `Place` + `PostalAddress` + `ItemList` | Eleições (locais de votação) |
| `GovernmentOrganization` | O que é Furusato Nozei |

Lacuna medida: `furusato-nozei.html`, `amazon-furusato-nozei.html` e
`remessa-japao-brasil.html` não têm `BreadcrumbList`.

### Blocos editoriais de GEO

- **Resposta Rápida** — resposta direta em 2 ou 3 frases logo após a introdução. Existe com **três marcações diferentes**: `.resposta-rapida` (17 páginas), `.fam-resposta` (7, família) e `.holerite-resposta` (5). Quem procurar só uma classe vai achar que falta.
- **Fontes oficiais** — fonte primária japonesa (総務省, 国税庁/NTA, 出入国在留管理庁, 日本年金機構) ou brasileira (TSE, Planalto), com data de consulta e declaração do que **não** deu para reconferir. Também com marcações diferentes: `<h2>Fontes`, `<div class="fontes">` (nenkin), "O que reconferimos e o que não reconferimos" (remessa).
- **Autoria** — "Escrito e mantido por Lian Alves" visível no corpo, `Person` no schema, e `sobre.html` com método de trabalho e declaração de conflito de interesse (afiliados).
- **Datas** — "Última atualização: ..." visível + `dateModified` no schema. Mudar só quando o conteúdo muda.
- **Método da calculadora aberto** — premissas, margem e o que ela não cobre, no pilar do Furusato.
- **Aviso de afiliado** visível em toda página com link de afiliado; links com `rel="sponsored nofollow noopener"`.

Para métodos de pesquisa fiscal: as páginas *Tax Answer* do NTA em HTML
(`taxanswer/shotoku/NNNN.htm`) saem com tabela limpa; o PDF embaralhou
colunas e gerou dois números errados em 26/10. Use o HTML.

### Imagens de compartilhamento (Open Graph)

- Padrão: **JPEG 1200×630**, em `img/og-*.jpg`. O Facebook não mostra WebP na prévia — por isso as 11 páginas que usavam WebP foram trocadas em 16/08.
- O corte do `og:image` é diferente do hero: assunto centrado, não metade vazia.
- Hoje 10 páginas ainda usam o genérico `og-image.jpg` e 5 do cluster Furusato usam o PNG 1400×900 do hero (lista no CSV, coluna `og_image`).

### Números conhecidos (Search Console)

- 29/07–09/10/2026: 110 cliques, 3,94 mil impressões, CTR 2,8%, posição média 7,3.
- 29 páginas indexadas em 11/10; as 4 "não indexadas" eram duplicatas normais.
- Mais clicadas: `furusato-nozei.html`, eleições, licença-parental, home, meu-salário.
- Dados posteriores a 09/10 não foram coletados. Detalhes em `documentacao-extra/NOTAS-PROJETO-CLAUDE-ago-out-2026.md`.

---

## 4. AdSense

### Histórico

| Data | O que aconteceu |
|---|---|
| até 06/08/2026 | Carregador do AdSense em todas as páginas, anúncios automáticos desligados (decisão: blocos manuais depois da aprovação). Status "Preparando" |
| **13/08/2026** | **Recusa com motivo "Conteúdo de baixo valor"** (e-mail e print do Google). É a única recusa documentada |
| 13–14/08 | Resposta à recusa — ver abaixo |
| **16/08/2026** | **Lilly pediu nova revisão** (marcou "Confirmo que corrigi os problemas") |
| depois de 16/08 | **Nenhum registro de resposta** em documento do repositório nem do Projeto |
| 26/10/2026 | O handover lista um "lembrete do AdSense para 5 de novembro" que nunca foi criado. O conteúdo exato do lembrete não foi registrado |

### O que foi alterado depois da recusa de 13/08

1. Auditoria de valor diferencial de todas as páginas (`AUDITORIA-ADSENSE-VALOR-2026-08-13.md`).
2. Cinco páginas reescritas com 3 a 5 vezes mais profundidade: `melhores-presentes` (668 → 3.540 palavras), `onde-fazer` (691 → 3.194), `como-conferir-desconto` (612 → 2.561), `sobre` (554 → 1.339), `remessa-japao-brasil` (829 → 2.224).
3. `sobre.html` com método, processo de verificação e declaração de conflito de interesse.
4. `privacidade.html` corrigida — ela negava usar Google Analytics, e o site usava.
5. Analytics apontado para a propriedade certa (`G-SXT07923FC`).
6. Resposta Rápida onde faltava (`meu-salario`, `remessa`).
7. Bloco de fontes oficiais nas três páginas sem ele (`amazon-`, `rakuten-`, pilar). A `amazon-` tinha zero links `.go.jp`.
8. `FAQPage` que faltava no Rakuten (8 perguntas).
9. Menu reorganizado: Furusato Nozei virou tópico próprio.
10. Links editoriais para páginas isoladas (Working Holiday 0 → 2, Mãe solo 1 → 6).
11. Assinatura visível nas 4 páginas em que o autor só aparecia no schema.

Documentos: `AUDITORIA-ADSENSE-VALOR-2026-08-13.md`,
`RESULTADO-ACOES-ADSENSE-2026-08-13.md`, `CONFERENCIA-ADSENSE-2026-08-14.md`
(o que a Lilly leu antes de clicar).

### Hipóteses e pendências abertas

- **O status atual é desconhecido.** Perguntar à Lilly antes de qualquer ação (aprovado, negado de novo, ainda em análise).
- Se veio nova recusa, o motivo específico do e-mail guia o trabalho — não palpite. A lição de agosto: o problema era profundidade e fonte, não quantidade de páginas. **Não responder a uma recusa criando muitas páginas novas.**
- A página de eleições não tem o carregador do AdSense (as outras 32 públicas têm). Não há registro se foi intencional.
- Quando aprovar: criar os blocos manualmente, longe da calculadora e dos links de afiliado. Só então liberar o acordeão do FAQ e o link de afiliado da Wise (este também depende da aprovação da Wise).
- **Quem clica em qualquer botão de revisão ou declaração no AdSense é a Lilly.** É declaração do titular da conta.

---

## 5. Decisões que NÃO devem ser revertidas

Todas foram discutidas e aprovadas pela Lilly. Mudar qualquer uma exige
autorização explícita dela.

### Arquitetura

1. Site estático, HTML/CSS/JS puros, GitHub Pages servindo `main`. Nada que exija servidor (processamento de calculadora no servidor já foi avaliado e descartado).
2. Um `style.css` compartilhado; cabeçalho e rodapé únicos via markup + `main.js`. Não duplicar componentes (cabeçalho, rodapé, e-mail de contato).
3. Imagens em `img/`, caminho relativo, sem barra inicial.
4. Página nova é construída **dentro** do sistema real do site (cabeçalho, rodapé, `style.css`, `main.js`, AdSense, GA, favicon). Pacotes de HTML autossuficientes, incluindo os que vieram do próprio Kai, nunca foram usados como estão — foram reconstruídos.
5. Dados digitados nas ferramentas não saem do navegador.
6. Não criar redirecionamento 301 de `/index.html` (ideia descartada).

### Conteúdo e fiscal

7. Nenhum número fiscal, prazo, limite ou regra sem fonte oficial conferida. Não usar conhecimento geral de modelo de IA no lugar da fonte.
8. Calculadoras estimam para baixo de propósito (margem de segurança). Estimativa nunca vira garantia.
9. Prazo do One-Stop em papel é **chegada** até 10 de janeiro (必着), não postagem.
10. Nada de superlativo sem comprovação ("o maior catálogo", "o portal com mais municípios" já foram removidos).
11. Números inventados do relatório do Haiku (13/08) estão proibidos em qualquer publicação.
12. Não publicar resultado de eleição; o ângulo é consequência prática para quem mora no Japão.
13. Declarar o que não deu para verificar, em vez de omitir.
14. Fora do escopo: qualquer monetização com serviço regulado (advogado, empréstimo, consultoria, intermediação financeira).
15. Página nova só com evidência de demanda real (busca, grupo, pergunta recorrente) — regra proposta pelo Kai e aceita.
16. Não fazer página fina para pendurar link de afiliado.

### Afiliados

17. Amazon (tag `financasnojap-22`) e Rakuten ativos. Links apontam para a **página de coleção**, nunca para município ou produto específico (norma do Sōmushō).
18. Na tabela comparativa, só Amazon e Rakuten têm botão "Ir ao site"; Furusato Choice, Satofull e Furunavi ficam sem link.
19. O comparador de remessa fica **sem afiliado**. O guia da Wise é quem receberá o link, e só depois de duas aprovações confirmadas pela Lilly: AdSense **e** programa da Wise (campanha JPY).
20. Aviso de afiliado visível em toda página com link de afiliado.

### Design

21. Identidade visual congelada: preto, vermelho e verde, Inter. **O vermelho age, o verde é valor positivo** — não trocar os papéis. Não introduzir cor nova (o azul-marinho foi recusado mais de uma vez: logo navy guardado em `img/` e deliberadamente não conectado; Kakeibo redesenhado em grafite, não navy).
22. Não redesenhar páginas aprovadas nem trocar o hero aprovado do Rakuten.
23. Os 6 cards do Rakuten são recriações (não capturas), com número e título em HTML. Os SVGs esquemáticos antigos não voltam.
24. Hero e imagem social têm cortes diferentes; `og:image` em JPEG 1200×630.
25. No celular o hero usa `<picture>` com corte próprio até 860 px.
26. O padrão de hero "keyword + gancho" foi aprovado só em `auxilio-mae-solo-japao.html`. Expandir **página por página**, com autorização, cluster Furusato por último.
27. Bloco "quatro números" em menta é exceção só do guia da Wise.
28. Menu com tópico "Vida no Japão" (e não "Geral") para assuntos fora de finanças.

### Processo

29. Uma tarefa por commit, mensagem explicando o porquê.
30. Nunca `force push`. Não apagar arquivo sem autorização.
31. Não mexer em domínio, `CNAME`, DNS ou hospedagem sem autorização.
32. Anúncios automáticos do AdSense desligados.
33. Mala direta para a lista de e-mails antiga congelada (o Japão exige opt-in prévio).

---

## 6. Pendências

Reconfira cada item no arquivo antes de transformar em trabalho — várias
pendências antigas deste projeto estavam erradas quando foram reabertas.

### Urgente (próximas semanas)

1. **Tabela do imposto retido muda em 1º de dezembro de 2026.** `meu-salario-no-japao.html` calcula pelo `tax-rules-2026.json`, que se declara válido de janeiro a novembro. O NTA publica tabela nova a partir de dezembro e ninguém abriu ainda. Conferir e atualizar **antes de 1/12**, revisando a faixa inteira.
2. **Status do AdSense.** Perguntar à Lilly. O "lembrete de 5 de novembro" do último handover é hoje e o conteúdo dele não foi registrado.
3. **Eleições, prazo de 3 de dezembro.** Depois de 3/12 o prazo do 1º turno vence. A página `eleicoes-brasil-2026-japao-nagoia/` precisa de revisão e o aviso da home (`index.html`, entre os comentários `AVISO TEMPORARIO ELEICOES 2026 — INICIO` e `— FIM`) diz "até 3 de dezembro" e fica errado nesse dia. O aviso sai de vez depois de 8/1/2027 (prazo do 2º turno). Fonte usada: página de justificativa eleitoral do TSE.
4. **Temporada do Furusato Nozei.** Doação até 31/12, One-Stop chegando até 10/01. É o período que gera receita de afiliado (cookie de 24 h). Manter o cluster correto e evitar mudanças arriscadas nele até janeiro. A Amazon Associates exige 3 vendas qualificadas até o fim de janeiro de 2027 para manter a conta.

### Importante

5. **Jūminzei e a reforma de 2026.** Não foi conferido se as deduções do imposto residencial mudaram. `nenmatsu-chosei-2026.html` declara que não afirma nada sobre isso; `imposto-residencial-juminzei.html` e a calculadora do Furusato podem precisar de atualização junto.
6. **Kakeibo e Wise fora do menu** e com poucos links de entrada. Decidir com a Lilly onde entram.
7. **10 títulos acima de 65 caracteres e 8 descriptions acima de 165** (medido em 05/11, contando o sufixo; lista no CSV). Decisão editorial dela, em páginas que já ranqueiam.
8. **`BreadcrumbList` ausente** em `furusato-nozei.html`, `amazon-furusato-nozei.html` e `remessa-japao-brasil.html`.
9. **Link de afiliado da Wise** — esperando as duas aprovações (status da Wise não reconfirmado desde 19/08).
10. **Unificar `deducaoTrabalho`** em um só lugar (só com autorização; ver seção 2).
11. Buscas com muitas impressões e zero clique ("ajuda do leite", "holerite em japonês", "tabela de aposentadoria"): três títulos foram reescritos em 07/10; medir o efeito antes de mexer de novo.

### Futuro / opcional

12. Unificar os quatro padrões de hero (ver Design).
13. `og:image` próprio em JPEG 1200×630 para as 10 páginas com o genérico e as 5 com PNG.
14. 59 imagens sem referência aparente (`documentacao-extra/IMAGENS-SEM-REFERENCIA-APARENTE.txt`) — limpeza só depois de conferir uma a uma.
15. Guardar fora do repositório as imagens originais em tamanho cheio (hoje só há WebP cortado).
16. `img/kakeibo-folha-exemplo.webp` está desatualizada em relação à folha atual — não conectar.
17. Padrão de hero "keyword + gancho" nas outras páginas, uma por vez.
18. Blocos manuais do AdSense e acordeão do FAQ, depois da aprovação.
19. Vídeo sobre Furusato Nozei (roteiro pronto fora do repositório, depende da narração da Lilly) e vídeo do Kakeibo.
20. Versão em inglês do pilar do Furusato.
21. Campo de inscrição de e-mail — **a Lilly não decidiu**.
22. Experimento "momentos de vida" no Facebook (3 testes com UTM) — ver `ROADMAP-E-IDEIAS.md` 1.2.
23. Conteúdo: Furusato com financiamento imobiliário; "posso doar ganhando pouco?".
24. Cartões visuais restantes do Rakuten; infográfico da Amazon (não recomendado como veio: paleta fora da identidade); glossário recolhível com CSS puro.
25. Hero de `o-que-e-furusato-nozei.html` foi registrado em 06/08 como imagem provisória; não reconferido desde então.

---

## 7. Design

### Identidade visual

Preto da marca, vermelho de ação, verde de valor positivo, fundo creme. Tipografia
Inter. Cantos arredondados, sombras leves. Variáveis no `:root` do `style.css`:

| Papel | Variável | Valor |
|---|---|---|
| Preto da marca | `--color-primary` | `#16181d` |
| Preto escuro | `--color-primary-dark` | `#0b0c0f` |
| Vermelho de ação | `--color-red` | `#e02b25` |
| Vermelho escuro | `--color-red-dark` | `#b81f1a` |
| Vermelho claro | `--color-red-soft` | `#fdecea` |
| Verde de valor | `--color-accent` | `#00a866` |
| Verde escuro | `--color-accent-dark` | `#00854f` |
| Verde vivo | `--color-accent-bright` | `#00c47a` |
| Verde claro | `--color-accent-soft` | `#e8faf1` |
| Link | `--color-link` | `#b81f1a` |
| Fundo | `--color-bg` | `#f7f6f4` |
| Superfície | `--color-surface` | `#ffffff` |
| Borda | `--color-border` | `#e7e4df` |
| Texto | `--color-text` | `#16181d` |
| Texto secundário | `--color-text-muted` | `#5c6169` |
| Texto fraco | `--color-text-faint` | `#8d939b` |
| Aviso | `--color-warning-bg` / `--color-warning-border` | `#fff6e5` / `#f0c869` |

Outros tokens: `--radius: 16px`, `--radius-sm: 10px`, `--max-width: 1200px`,
`--shadow-rest`, `--shadow-hover`, `--ease: 180ms`.
Logo: círculo com traço tipo monte/onda (SVG inline `.logo-marca`) + texto
"FINANÇAS NO JAPÃO".

A única cor fora da paleta é o aviso das eleições na home (verde e amarelo
da bandeira, estilo inline), temporário de propósito.

### Componentes reutilizáveis

| Componente | Classe |
|---|---|
| Botão principal / secundário | `.btn` (vermelho) / `.btn-secondary` (contorno) |
| Container | `.container` |
| Cabeçalho e menu | `.main-nav`, `.tem-sub` (submenu), `.nav-toggle` (sanduíche) |
| Resposta Rápida | `.resposta-rapida`, `.fam-resposta`, `.holerite-resposta` |
| FAQ | `<details class="faq-item">` (29 páginas) |
| Destaque / aviso | `.callout`, `.callout.warning` |
| Fontes | `<h2>Fontes` ou `.fontes` |
| Breadcrumb | `.breadcrumb` |
| Compartilhar (WhatsApp, LINE, Facebook, X) | `.fu-share` |
| Cards passo a passo | `.rk-cards`, `.rk-card`, `.rk-card-num`, `.rk-card-tela`, `.rk-card-jp`, `.destaque` |
| Aviso de afiliado | `.rk-af-nota` |

### Padrão dos heroes

Hoje convivem quatro padrões, mais páginas com hero próprio:

| Padrão | Páginas | Situação |
|---|---|---|
| `.rk-hero.rk-hero-foto` | home, Rakuten, Amazon, remessa, Wise | **O melhor e o alvo da unificação**: foto de verdade com `alt`, `fetchpriority="high"`, texto sobre degradê, `<picture>` no celular |
| `.fam-hero--foto` | 7 páginas da família | — |
| `.hero-grid` | 6 páginas do cluster Furusato | — |
| `.holerite-hero` | holerite, salário, Working Holiday, visto, checklist | — |
| próprio | pilar Furusato, nenkin, jūminzei, dependentes, Kakeibo (caderno em HTML), nenmatsu, eleições | — |

Unificar é pendência opcional, nunca iniciativa própria.

### Padrão das imagens

| Uso | Formato e tamanho | Peso |
|---|---|---|
| Hero desktop | WebP, 1672×941 (às vezes 1600×1029 ou 1600×900) | 45–130 KB |
| Hero celular | WebP, 900×500 (ou 900×693), corte fechado, via `<picture>` até 860 px | 30–60 KB |
| Open Graph | **JPEG 1200×630**, assunto centrado | 50–170 KB |
| Cards de passo | WebP, 760 px de largura | 20–45 KB |
| Ícones e diagramas | SVG feito à mão (cores da paleta) | < 5 KB |

Regras: nomes em minúsculas, sem acento, com hífen, descrevendo a função;
exportar a ~2× a largura exibida; nunca esticar; sempre `width` e `height`
no HTML; `loading="lazy"` abaixo da primeira dobra, `eager` +
`fetchpriority="high"` no hero; trocar `?v=N` ao substituir mantendo o nome;
texto importante em HTML, não na imagem. Foto com metade vazia vira imagem
vazia no celular; hero com pouco texto precisa de altura mínima.

### Desktop e celular

- Largura máxima 1200 px (`--max-width`).
- Breakpoints em uso (CSS global + blocos locais): de 1100 a 400 px, cerca de 20 valores diferentes. Os que mais importam: **1024** (menu vira sanduíche), **860** (hero vira imagem em cima e texto embaixo) e **640** (uma coluna).
- Menu: barra com submenus no hover em telas largas; sanduíche com acordeão por toque em celular, tablet e qualquer tela sem hover (`main.js` testa se o botão sanduíche está visível, não a largura).
- Tabela comparativa vira cartões empilhados no celular só com CSS.
- Cards do Rakuten: 3 colunas → 2 até 1000 px → 1 até 640 px.

---

## 8. Histórico recente

Do mais recente para o mais antigo. Mensagens completas em
`documentacao-extra/HISTORICO-GIT-COMPLETO.txt`.

| Data | Commit | Mudança | Por quê |
|---|---|---|---|
| 26/10 | `75f9c9f` | Corrige `deducaoTrabalho` nas três calculadoras | Piso novo com teto velho fazia a dedução cair quando o salário subia |
| 26/10 | `e4fb3dc` | Cria `nenmatsu-chosei-2026.html` | Reforma de 2026 na dedução básica e de dependente; indexação solicitada |
| 26/10 | `ea46ff7`, `d5e291a` | Encurta título do pilar; fecha 4 lacunas nas páginas novas | Título cortava no meio da palavra |
| 26/10 | `5e12041` | Eleições: de "onde votar" para "como justificar" | Eleição acabou; a busca passou a ser "não votei, e agora?". Mesmo endereço para manter a autoridade |
| 09/10 | `55337a8`, `c07d655` | Página do Kakeibo com planejador; redesenho em 3 abas | Base para vídeo do YouTube; ferramenta vale mais que texto genérico |
| 07/10 | `9d77da3` | Cria o tópico "Vida no Japão" no menu e no rodapé | Abrigar visto, Working Holiday e eleições sem diluir os tópicos de finanças |
| 07/10 | `9c14e8d` | Furusato atualizado para as regras de out/2026 + 3 títulos reescritos | Critérios de presente mudaram em 1/10/2026; teto de ¥1,93 milhão a partir de 2027; títulos com CTR baixo |
| 07/10 | `f4e32a7` | Páginas de visto permanente e checklist do visto | Novas regras da Imigração |
| 07/10 | `3ebb71a` | Iguala FAQ do holerite entre página e schema | Divergência entre texto visível e JSON-LD |
| 29/09 | `93513af` → `ac8b66e` | Página de serviço das Eleições 2026 (Nagoia), SEO/GEO, aviso na home, chave IndexNow | Página com mais impressões do site no período |
| 09/09 | `56a083d` | Encurta title/description em 6 páginas | Muita impressão e CTR de 1,3–2,7% no Search Console, contra 8%+ no cluster Furusato |
| 03/09 | `198d3e5` | Menu de 9 para 6 itens; sanduíche passa a entrar em 1024 px (era 1279 px) | Com 9 itens, notebooks comuns caíam no menu sanduíche sem necessidade |
| 19–21/08 | `3207698`, `c58f053`, `f2a3bfe`, `172580d`, `0dedcfd`… | Guia da Wise (e correção factual), compartilhar com WhatsApp/LINE no pilar, mudança de outubro no pilar, novas imagens sociais | Fechar as pendências abertas em 14–17/08 (guia separado do comparador, pilar sem a regra nova, prévias no Facebook) |
| 16–17/08 | `301a810`, `3c66e3e`, `942490c` | `og:image` de WebP para JPEG; hero fotográfico na home e na remessa | Facebook não mostrava prévia; páginas sem imagem |
| 13–14/08 | vários | Resposta à recusa do AdSense (seção 4) | "Conteúdo de baixo valor" |

---

## 9. Contexto de colaboração

- Lilly não é desenvolvedora. Explicar em português claro, sem jargão solto, sem esconder risco e sem elogio exagerado.
- Quando a tarefa está clara, executar. Quando há risco de alterar algo aprovado, explicar em poucas linhas e confirmar antes.
- Antes de cada tarefa, dizer em até cinco linhas: o que entendeu, quais arquivos vai mexer, o resultado, o risco real.
- Ao terminar: arquivos criados e alterados, commit, URL, testes feitos, pendências reais.
- Sugestões de outras ferramentas (inclusive auditorias externas) precisam ser verificadas contra o site real antes de aplicar. Mais de uma vez continham número errado ou analisavam uma versão em cache.
- Sugestão não é autorização. Ideia no roadmap não é tarefa.

---

## 10. Segurança

- **Não há credenciais no projeto.** Varredura de 05/11 no código atual e no histórico do Git: nenhuma senha, token, cookie, chave de API ou chave privada.
- **Não há `.env`**, porque o site não usa nenhuma variável secreta. Por isso o pacote não traz `.env.example` — não existe variável para listar.
- Os identificadores que aparecem no código são **públicos por natureza** (ficam no HTML que qualquer visitante vê): GA4 `G-SXT07923FC`, AdSense `ca-pub-7619725083686359`, tag da Amazon `financasnojap-22`, links do Rakuten Afiliados, chave do IndexNow.
- Acesso a GitHub, Search Console, Analytics, AdSense, Amazon, Rakuten e Wise é da Lilly. **Nunca pedir que ela cole senha ou token em chat.**

---

## 11. O que não está no pacote e diferenças em relação ao repositório

| Item | Motivo |
|---|---|
| Pasta `.git` | Histórico fica no GitHub; clonar o repositório. As mensagens de commit estão em `documentacao-extra/HISTORICO-GIT-COMPLETO.txt` |
| `_to_delete/` | Ignorada pelo Git: travas antigas do Git e uma imagem social descartada |
| Configurações do GitHub Pages, registro do domínio e DNS | Ficam nas contas, não em arquivo |
| Dados do Search Console, Analytics e AdSense | Ficam nas contas. Só os números já registrados estão nas notas |
| Roteiro e gráficos do vídeo do Furusato | Fora do repositório, não localizados |
| Imagens originais em tamanho cheio | Não existem no repositório |
| Status atual do AdSense e da Wise | Não registrado depois de 16/08 e 19/08 |
| Linha 232 de `docs/ai-handover/ETAPA-6-PROXIMOS-PASSOS-2026-08-14.md` | A URL do perfil pessoal da Lilly no Facebook foi substituída por `[URL do perfil pessoal removida do pacote de handover]`. No repositório ela continua. É a única diferença de conteúdo entre `site/` e o commit `88462c1` |
