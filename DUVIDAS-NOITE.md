# *O surgimento da noite* (mi_trans_noite) — revisão de fechamento

**Estado em 5 ago. 2026:** dezesseis emendas aplicadas e **staged** (só os
`.tex`; o commit é do Luan). Compila igual ao `HEAD` — **64 pp** (múltiplo de 4),
zero `Missing character`, os mesmos 15 overfull/underfull.

Este é o **décimo** livro da coleção e não constava do `REIMPRESSAO-MI.md`. Tinha
ficado de fora das duas rodadas anteriores: o último commit era "atualizando
pretas MI". Por decisão do Luan (5 ago.) entrou na reimpressão **com o
atrasado** — a folha de rosto de 31/07 e os créditos de 03/08 vão junto.

Não versiona `LIVRO.pdf` nem auxiliares. Rodar `make` **depois** do commit, para
o carimbo bater.

---

## 1. O atrasado das rodadas anteriores (staged)

| # | Onde | O quê |
|---|------|-------|
| 0.1 | `2-creditos.tex:12` | coedição "{Suzana Salama}" → "{Suzana Salama **e Ana Laura Appy**}" |
| 0.2 | `2-creditos.tex:14` | assistência "{Paulo Henrique Pompermaier e **Ana Laura Appy**}" → "{… e **Luan Maitan**}" |
| 0.3 | `3-rosto.tex:71-73` | bloco da editora padronizado como nos outros nove: some o espaço depois do `\selectfont`, entra `\timesnewroman` na linha de São Paulo e o `\quad` vira vírgula ("São Paulo, \\the\\year") |
| 0.4 | `1-fronte.tex:66` e `3-rosto.tex:48` | "do**\_\_**grupo Parahiteri" → espaço simples |

Com isso o noite fica igual aos outros. O "Kröeff" dos créditos já estava certo,
e o ISBN 978-65-89705-71-0 tem dígito verificador válido; "3ª edição" na folha de
rosto bate com "3.\\,ed." da ficha.

---

## 2. Emendas de revisão (staged)

### Português

| # | Onde | Antes → depois | Por quê |
|---|------|----------------|---------|
| 2.1 | `TEXTO.tex:670` | "O buraco da colmeia está **em baixo**" → "**embaixo**" | o advérbio é palavra única (o "em cima" ao lado é que são duas — é essa assimetria que produz o erro). O próprio livro já grafa "embaixo" na l. 41 |
| 2.2 | `TEXTO.tex:1286` | "Foi lá, na região do *xapono* dos Esquilos **onde** não conseguiram comer" → "…dos Esquilos**,** **que** não conseguiram comer" | a clivada pede "que"; e faltava a vírgula do aposto |
| 2.3 | `TEXTO.tex:1295` | "Outros Yanomami, que ficaram na parte superior do cipó**\_**se transformaram" → "…do cipó**,** se transformaram" | a relativa abria com vírgula e não fechava |
| 2.4 | `TEXTO.tex:1280` | "Até a Anta também desistiu de comer, pois **pressentiam**" → "pois **todos** pressentiam" | o verbo estava no plural com "a Anta" à frente. Preferi dar sujeito ao plural do autor a mudar o verbo para o singular — quem pressente são os convidados, como a frase seguinte confirma ("todos eles se transformaram") |
| 2.5 | `TEXTO.tex:648` | "--- Ɨ̃ɨ̃! Estou comendo assim!" → "--- `\textit{Ɨ̃ɨ̃}`!" | todas as outras interjeições yanomami no texto português vão em itálico (l. 624, 637, 641, 669, 690…) |
| 2.6 | `FEITO.tex:54` | "de uso dos **y**anomami" → "dos **Y**anomami" | aqui é substantivo, e o livro reserva a minúscula para o adjetivo ("aldeias yanomami", "pajés yanomami") |
| 2.7 | `FEITO.tex:44` | "*Diccionario **enciclopedico***" → "***enciclopédico***" | o espanhol exige o acento |
| 2.8 | `PRETAS.tex:3` | "organizado pela Hutukara Associação Yanomami e **o** \\textsc{isa}" → "e **pelo** \\textsc{isa}" | faltava repetir a preposição no segundo termo |

### Marcação e espaçamento do texto yanomami

Nenhuma destas mexe em grafia — são travessão, chave de itálico e espaço.

| # | Onde | O quê |
|---|------|-------|
| 2.9 | `TEXTO.tex:482` | "Pahi kë kɨ! **--** e kuma" → "**---** e kuma". Era o único travessão de fala com dois hifens **em toda a coleção** |
| 2.10 | `TEXTO.tex:816` | "**-**`\textit{Ɨɨ̃! Õ}`!" → "**---** `\textit{Ɨɨ̃! Õ}`!". Único com um hifen só na coleção |
| 2.11 | `TEXTO.tex:535` | "`\textit{pẽe nahe wa kupë tao --- e kuhërɨma.}`" → "`\textit{…tao}` --- e kuhërɨma." O itálico engolia o travessão e a atribuição; em todas as outras falas a atribuição fica no redondo |
| 2.12 | `TEXTO.tex:106` | "taeotima**…A**i" → "taeotima… Ai" | espaço comido depois das reticências |

---

## 3. Decisões pendentes

### 3a. Dois caracteres quebrados — **saem impressos**

Estes dois são os mais urgentes do livro, porque aparecem no PDF.

**`TEXTO.tex:1336` — `?hete`.** É um ponto de interrogação **literal** (byte
`0x3f`), no meio de uma frase yanomami: "…hɨtɨtɨwë. **?hete** hei pë ora pata rë
tuore…". O livro traz "ahete" e "ahetea" nas l. 80, 120 e 127; como aqui abre
período depois de ponto, o mais provável é "**Ahete**". Não apliquei porque é
palavra yanomami e a lição do hup manda perguntar — mas alguma coisa tem de
entrar no lugar do `?`.

**`TEXTO.tex:904` — `ĩƗha`.** No arquivo são três caracteres: `ĩ` (U+0129,
i-com-til pré-composto) + `Ɨ` (U+0197, I maiúsculo cortado) + `ha`. Quase
certamente era **`Ɨ̃ha`** (Ɨ + til combinante) e o til se soltou, indo parar num
"i" fantasma **antes** do Ɨ. Reforça a leitura o fato de a mesma frase trazer
"ɨ̃ha" logo adiante. Também sai impresso como está.

Nenhum dos dois aparece em nenhum outro livro da coleção — varri os dez.

### 3b. Grafia yanomami — divergências internas

Não mexi em nenhuma. Todas são a mesma palavra escrita de dois jeitos dentro do
próprio livro.

| onde | uma forma | a outra |
|---|---|---|
| `TEXTO.tex:1135` | "**Proh**to" (1×) | "Proto" (3× na mesma linha; e 5× na lista paralela em português, l. 978-980) |
| `TEXTO.tex:564` | "Ha**xõ**riwënɨ" (1×) | "H**ã**xoriwë" (todo o resto do livro) — o til trocou de vogal |
| `TEXTO.tex:545, 552` | "Warahiko**ri**teri" | "Warahikoteri" (l. 546, 558, e sempre assim no português) |
| `TEXTO.tex:1329, 1330` | "Wayapaxi" | "Wayapaxi**ri**" (l. 1324, 1326, 1334) |

### 3c. Contradição sobre Penewakoari (`TEXTO.tex:206-217`)

Em três frases seguidas o texto diz que Penewakoari

1. "era o tuxaua e morava com o grupo dos **Kapurawëteri**" (l. 208);
2. "O tuxaua dos que moravam **com Horonamɨ** se chamava Penewakoari" (l. 209);
3. "morava no *xapono* **Kapurawëteri, vizinho** ao *xapono* Horona" (l. 216).

A 2 contradiz a 1 e a 3. Conferi o yanomami correspondente (l. 276-277) e ele
parece dizer o mesmo, então **isto vem do original** — é pergunta para a Anne
Ballester, não emenda.

No mesmo trecho: o *xapono* vizinho é chamado "**Menawakoari**" na l. 206-207 e
"**Kapurawë**/Kapurawëteri" nas l. 210 e 216. E "Menawakoari" e "Penewakoari"
diferem por uma letra, o que aumenta a chance de troca em algum ponto.

### 3c-bis. "Assim que foi" (`TEXTO.tex:1300`)

Cheguei a emendar para "Assim foi" — a fórmula aparece assim seis vezes no
livro — e **desfiz**. Ela reaparece em `mi_trans_terra/TEXTO.tex:310`, do mesmo
tradutor, e "[É] assim que foi" é construção lícita em português. Com dois
livros trazendo a mesma forma, deixou de parecer erro de digitação e passou a
parecer tique de tradução. Fica para você: uniformizar pelas seis ou manter.

### 3d. Menores

- **`TEXTO.tex:1303-1305`** — "Esse grande animal que anda no chão, quando
  estamos famintos de carne, nós **a** comemos, **ela** anda mesmo no chão." Os
  pronomes são femininos (a anta), o sintagma que os rege é masculino.
- **`TEXTO.tex:1258` × `:1314`** — a mesma onomatopeia da anta caindo:
  "Prã**ãã**õ" no português, "Prã**aã**o" no yanomami.
- **`TEXTO.tex:709`** — "--- `\textit{Taha}`! `\textit{Arrá}`!" põe em itálico
  também o "Arrá", que é português; na l. 415 o paralelo "Uau!" fica no redondo.
- **`TEXTO.tex:986`** — "Ali também dava cará, ariá, pimenta e **o** mamoeiro":
  artigo só no último termo, e o mamoeiro é a árvore ao lado de três alimentos.
- **`FEITO.tex:51`** — "\\textsc{secult**--**sp}" usa meia-risca; num acrônimo o
  esperado é hífen.
- **`INPUTS.tex:41`** — o `\input{Y-publicidade}` está **comentado**, e nos
  outros nove livros ele entra. Descomentar mudaria a paginação (hoje 64 pp), por
  isso não toquei. Decidir se é opção de diagramação ou esquecimento.
- **`YANOMAMI.tex`** — a tabela explica vogais e consoantes, mas não diz nada
  sobre o til nasalizante, que o texto usa o tempo todo (ã, õ, ẽ, ɨ̃). Os
  capítulos equivalentes do tatu e do folha divina explicam a nasalização.

---

## 4. Falsos alarmes — não "corrija"

- **`"-` em "Bicho`"-`Açu"** (`FEITO.tex:39`) — é o atalho de hifenização do
  babel, não aspas soltas. Imprime "Bicho-Açu".
- **Espaços duplos depois de `}` e de notas** no `TEXTO.tex` — o LaTeX colapsa.
  Só importaria para o EPUB.
- **Dois capítulos seguidos chamados "Horonamɨ"** (l. 153 e 224) — é o par
  português/yanomami, como "O surgimento da noite"/"Ruwëri". O nome é o mesmo
  nas duas línguas. Os seis pares batem.
- **"35 mil pessoas"** (`FEITO.tex:9`) e **"vinte anos"** (`PRETAS.tex:3`) —
  ambos dentro da norma da casa.
- **"através de"** (`PRETAS.tex:1`) — mantido, como no resto da coleção.
- **`\letra{O}{} tatu` e `\letra{A}{} história`** — a capitular de palavra de uma
  letra só; é assim mesmo.
