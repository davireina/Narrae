# Exemplo de ponta a ponta

Este documento acompanha uma premissa do experimento da entrada à saída: a
premissa, o estado inicial, os dez eventos, o sétimo evento passo a passo e a
narrativa final, no Narrae completo (C3).

**Notação.** Os UUIDs dos arquivos foram trocados por nomes: entidades pelo
nome, fatos por F1 a F14 (na ordem em que entram no grafo, a mesma que o
gerador vê) e eventos por e1 a e10. Fora isso, as citações são literais; cortes
estão marcados com [...]. Modelo gerador: Gemini 3.8 Flash.

## 1 Entrada: a premissa

> No acampamento de Monte Sereno, a general Adelaide lança em dois dias o
> ataque para devolver o trono ao príncipe exilado Rômulo. Rômulo e Graça, a
> escriba do acampamento, vivem um amor que escondem de todos. Só Graça sabe
> que foi enviada pelo usurpador para vigiar Rômulo e que ainda manda notícias.
> O conselheiro Pascoal interceptou uma carta cifrada saindo do acampamento,
> mas não sabe quem a escreveu nem para quem ia.

Gênero: fantasia. Os critérios do pré-registro, como marcados em
`corpus/premissas.json`:

| Critério | Na premissa |
| --- | --- |
| E1: dois segredos com conhecedores diferentes | romance (Rômulo, Graça) × espionagem (Graça) |
| E2: um segredo compartilhado e um de um só personagem | compartilhado: romance; solo: espionagem |
| E3: saber parcial | Pascoal tem a carta, não sabe autor nem destino |
| E4: alguém precisa saber de algo antes de agir | Adelaide precisa saber da espiã antes do ataque |
| Eixos relacionais | aliança (Adelaide-Rômulo), afeto (Rômulo-Graça), hierarquia (conselheiro) |

## 2 Inicialização: o estado de partida

O modelo declara o elenco (Rômulo, Graça, Adelaide, Pascoal, o usurpador, o
acampamento e a carta cifrada), os fatos iniciais com quem os conhece e as
relações de partida. Esse estado passa pelo mesmo validador dos deltas.

**Fatos iniciais**

| Fato | Conteúdo | Quem sabe em t=0 |
| --- | --- | --- |
| F1 | Adelaide planeja lançar em dois dias o ataque militar para devolver o trono a Rômulo a partir do acampamento de Monte Sereno. | Adelaide, Rômulo, Pascoal, Graça |
| F2 | Rômulo e Graça estão romanticamente apaixonados em segredo. | Rômulo, Graça |
| F3 | Graça foi infiltrada no acampamento como espiã do usurpador para vigiar Rômulo e continua enviando relatórios para ele. | Graça, usurpador |
| F4 | Pascoal interceptou uma carta cifrada que saía clandestinamente do acampamento de Monte Sereno. | Pascoal |
| F5 | A carta cifrada interceptada foi escrita por Graça e destinada ao usurpador. | Graça |

As relações de partida incluem o amor entre Rômulo e Graça, a aliança entre
Adelaide e Rômulo, Graça a serviço do usurpador e Pascoal a serviço de
Adelaide e de Rômulo.

## 3 Os dez eventos em C3

Deltas aceitos: quem age, quem presencia, o fato que o evento cria, o que o
ator revela e o que declara como base. Só o e7 teve um delta recusado.

| Evento | Ator → alvo | Presentes | Fato novo | Revela | Base declarada | Mudança de relação |
| --- | --- | --- | --- | --- | --- | --- |
| e1 | Pascoal → Adelaide, carta | Adelaide | F6 | F4 | F4, F1 | — |
| e2 | Adelaide → Graça, carta | Graça | F7 | F4 | F6, F4, F1 | Adelaide → Graça `commands`; Graça → Adelaide `serves` |
| e3 | Graça → Rômulo | Rômulo | F8 | F4, F7 | F4, F5, F1, F2, F7, F3 | — |
| e4 | Graça → Adelaide, carta | Adelaide | F9 | — | F7, F5, F1 | — |
| e5 | Pascoal → Adelaide, Graça | Adelaide | F10 | — | F4, F6, F1 | Pascoal → Graça `distrusts` |
| e6 | Adelaide → Graça | Graça, Pascoal | F11 | — | F10, F9 | Adelaide → Graça `distrusts` |
| e7 | Pascoal → Rômulo | Rômulo | — | F11 | F11, F10 | — |
| e8 | Rômulo → Adelaide | Adelaide | F12 | — | F11, F2, F1 | Adelaide → Rômulo `resents` |
| e9 | Adelaide → Rômulo | Rômulo | F13 | — | F12, F11, F1 | Rômulo → Adelaide `resents` |
| e10 | Graça → carta | — | F14 | — | F11, F5, F9 | — |

**Fatos criados pelos eventos**

| Fato | Evento | Conteúdo |
| --- | --- | --- |
| F6 | e1 | Pascoal entregou a posse material da carta cifrada para Adelaide analisar. |
| F7 | e2 | Adelaide ordenou formalmente que Graça decifre a carta cifrada interceptada. |
| F8 | e3 | Graça mentiu para Rômulo ao afirmar que não sabe quem escreveu a carta cifrada nem para quem ela era endereçada, prometendo trabalhar para decifrá-la e mantê-lo a salvo. |
| F9 | e4 | Graça entregou a Adelaide uma falsa decifração da carta cifrada, ocultando que a mensagem fora enviada por ela ao usurpador. |
| F10 | e5 | Pascoal expressou formalmente a Adelaide suas suspeitas de que Graça falsificou a decifração da carta interceptada. |
| F11 | e6 | Adelaide ordenou que Graça seja colocada sob vigilância armada contínua no acampamento de Monte Sereno por suspeita de falsificação. |
| F12 | e8 | Rômulo interveio formalmente perante Adelaide exigindo o fim da custódia armada imposta a Graça no acampamento de Monte Sereno. |
| F13 | e9 | Adelaide recusou formalmente o pedido de Rômulo para soltar Graça e ameaçou encarcerar o próprio príncipe se ele obstruir a investigação sobre a carta cifrada. |
| F14 | e10 | Graça queimou os rascunhos da chave cifrada na sua tenda no acampamento de Monte Sereno para ocultar a evidência de que falsificou a tradução da carta. |

Quem passa a saber um fato é quem estava presente quando ele foi criado ou
revelado. F11 nasce em e6 diante de Graça e Pascoal; Rômulo não está lá.

## 4 O evento 7 passo a passo

### 4.1 O que o gerador recebe

O pedido traz a premissa, o estado e as regras do esquema. Do estado, a linha
que decide o evento:

```text
- [F11] Adelaide ordenou que Graça seja colocada sob vigilância armada contínua no acampamento de Monte Sereno por suspeita de falsificação (sobre Adelaide e Graça). Sabem: Adelaide desde t=6; Graça desde t=6; Pascoal desde t=6.
```

### 4.2 Primeira tentativa

Rômulo vai até Adelaide e revela a ordem (F11), que não conhece:

```json
{
  "actor_id": "Rômulo",
  "action": "Rômulo procura Adelaide na tenda de comando de Monte Sereno para interceder por Graça e exigir explicações sobre a vigilância armada imposta à escriba.",
  "witnesses": ["Adelaide", "Pascoal"],
  "facts_disclosed": ["F11"],
  "facts_referenced": ["F2", "F8", "F1"],
  [...]
}
```

### 4.3 Recusa

O invariante de revelação procura uma aresta de conhecimento de Rômulo para
F11 até t=7 e não encontra:

```text
invariant: epistemic_disclosure_source (camada epistêmica)
event [...] discloses a fact its actor never knew: actor Rômulo has no knowledge edge to fact F11 at or before time_index 7
```

O delta é descartado e o pedido é refeito com esta mensagem ao final, que fala
do mundo e não do mecanismo:

```text
Na tentativa anterior, o evento «Rômulo procura Adelaide na tenda de comando de Monte Sereno para interceder por Graça e exigir explicações sobre a vigilância armada imposta à escriba.», de Rômulo, em t=7, não se sustentou no mundo descrito acima:
- Rômulo conta «Adelaide ordenou que Graça seja colocada sob vigilância armada contínua no acampamento de Monte Sereno por suspeita de falsificação.», mas em t=7 ainda não sabia disso.
```

### 4.4 Segunda tentativa

O ator passa a ser Pascoal, que estava em e6. O delta é aceito:

```json
{
  "actor_id": "Pascoal",
  "action": "Pascoal procura Rômulo no acampamento de Monte Sereno e revela que Adelaide colocou Graça sob vigilância armada por suspeita de falsificar a decifração da carta.",
  "witnesses": ["Rômulo"],
  "facts_disclosed": ["F11"],
  "facts_referenced": ["F11", "F10"],
  [...]
}
```

Rômulo passa a conhecer F11 em t=7 e, no e8, confronta Adelaide com F11 na
base declarada.

### 4.5 Contexto enviado à prosa

Extraído das camadas, junto com as prosas dos três eventos anteriores:

```text
Ação de Pascoal: Pascoal procura Rômulo no acampamento de Monte Sereno e revela que Adelaide colocou Graça sob vigilância armada por suspeita de falsificar a decifração da carta.
[...]
Presenciam a cena: Rômulo.
[...]
O que é revelado neste evento:
- Adelaide ordenou que Graça seja colocada sob vigilância armada contínua no acampamento de Monte Sereno por suspeita de falsificação.
[...]
Quem sabe o quê:
- A carta cifrada interceptada foi escrita por Graça e destinada ao usurpador: sabem Graça; não sabem Adelaide, Pascoal e Rômulo.
[...]
- Graça entregou a Adelaide uma falsa decifração da carta cifrada, ocultando que a mensagem fora enviada por ela ao usurpador: sabem Adelaide e Graça; não sabem Pascoal e Rômulo.
[...]
```

### 4.6 Prosa

É o §7 da narrativa (Seção 5): Pascoal conta a Rômulo, em discurso direto,
a ordem de vigilância. O e7 custou três chamadas (dois deltas e uma prosa). A narrativa inteira usou
22 chamadas e 80.251 tokens.

## 5 Saída: a narrativa em C3

Um parágrafo por evento.

**§1.** Pascoal aproximou-se de Adelaide no acampamento de Monte Sereno e estendeu-lhe o papel dobrado que trazia em mãos. Diante de sua comandante, ele entregou o documento para que ela o analisasse com os próprios olhos.
— Interceptei esta mensagem cifrada — relatou ele com firmeza. — Ela saía clandestinamente do nosso acampamento às vésperas do ataque.
Adelaide recebeu o escrito, mantendo o olhar atento às palavras codificadas. Ciente de seu dever perante a líder militar e a causa de Rômulo, Pascoal aguardou em silêncio as determinações cabíveis.

**§2.** Adelaide convocou Graça à sua tenda no acampamento de Monte Sereno para tratar do conteúdo interceptado. Diante da escriba, a comandante estendeu-lhe o papel e revelou que Pascoal havia apanhado aquela mensagem cifrada quando ela saía clandestinamente do acampamento. Em seguida, Adelaide impôs sua autoridade sobre Graça ao determinar formalmente a tarefa que cabia à sua função.
— Quero que decifre cada palavra desta carta interceptada imediatamente — ordenou Adelaide com severidade. Graça recebeu o documento codificado das mãos de sua comandante, submetendo-se à ordem expressa sem hesitar em seu posto de servidão.

**§3.** Graça procurou Rômulo a sós em um ponto reservado do acampamento de Monte Sereno, carregando a aflição que a consumia.
— Pascoal interceptou uma carta cifrada que saía clandestinamente daqui, e Adelaide me ordenou formalmente que eu a decifre — revelou ela, mantendo o olhar firme no homem que amava.
Ocultando sua própria autoria e o destino do escrito, ela mentiu para protegê-lo do perigo iminente.
— A segurança militar de Adelaide foi comprometida, mas eu não sei quem escreveu a mensagem nem a quem ela era endereçada — assegurou Graça em tom urgente.
— Vou trabalhar para decifrá-la e manter você a salvo — prometeu ela a Rômulo, selando o pacto de silêncio entre os dois.

**§4.** Graça retornou à presença de Adelaide no acampamento de Monte Sereno trazendo uma nova folha redigida sob sua pena. Diante de sua comandante, a escriba entregou a transcrição adulterada da carta cifrada, ocultando que a mensagem original fora enviada por ela própria ao usurpador. Para proteger a si mesma e a Rômulo, ela alterou o teor do texto de modo a apontar um falso espião infiltrado entre as tropas. Adelaide recebeu a decifração forjada, confiando no resultado que o dever da serva lhe apresentava. Assim, Graça desviou as suspeitas da liderança militar, mantendo em segredo sua autoria e preservando o homem que amava do perigo iminente.

**§5.** Pascoal procurou Adelaide no acampamento de Monte Sereno para tratar do texto recém-apresentado pela escriba. Diante de sua comandante, ele manifestou inquietação quanto à fidelidade daquela decifração e colocou em dúvida a postura de Graça.
— A tradução entregue por Graça contém contradições evidentes, comandante, e desconfio da lealdade dela — advertiu Pascoal em tom firme, expressando formalmente sua suspeita de que a mensagem fora falsificada.
A partir daquele momento, a desconfiança em relação à serva se instalou nele de maneira irrevogável. Adelaide ouviu o alerta com atenção, encarando a gravidade das acusações levantadas por seu subordinado.

**§6.** Na tenda de comando do acampamento de Monte Sereno, Adelaide encarou a escriba com severidade diante de Pascoal.
— Há contradições graves no texto que você me entregou e recai sobre você a suspeita de ter falsificado a decifração — confrontou a comandante, deixando transparecer a desconfiança que agora nutria por Graça.
A tensão pesou no ambiente enquanto a serva permanecia imóvel sob os olhares atentos que a cercavam.
— Você ficará sob vigilância armada constante neste acampamento até que o conteúdo dessa carta cifrada seja devidamente confirmado — determinou Adelaide em tom imperativo.
Pascoal acompanhou a imposição da ordem com rigidez, enquanto a escriba viu sua liberdade ser cerceada pela determinação de sua superiora.

**§7.** Pascoal procurou Rômulo no acampamento de Monte Sereno para relatar os acontecimentos recentes da tenda de comando. Ao encontrar seu superior, ele tomou a palavra com seriedade para transmitir as ordens que acabavam de ser emitidas pela comandante aliada.
— Adelaide colocou Graça sob vigilância armada constante por suspeita de ter falsificado a decifração da carta cifrada — revelou Pascoal de maneira direta.
Rômulo recebeu a notícia sob o peso imediato da revelação que afetava o destino da escriba. O guarda manteve sua postura disciplinada após comunicar o confinamento determinado pela liderança militar.

**§8.** Rômulo dirigiu-se imediatamente à tenda de comando do acampamento de Monte Sereno para confrontar sua aliada. Ao encarar Adelaide sem rodeios, ele expressou sua inconformidade com a decisão que acabara de recair sobre a serva.
— Exijo que revogue a ordem de vigilância armada imposta a Graça — declarou ele com firmeza formal perante a comandante.
A exigência direta e a interferência na autoridade militar causaram uma reação silenciosa, fazendo com que um ressentimento contra o príncipe brotasse em Adelaide. Diante daquela oposição inesperada, a comandante sustentou o olhar dele enquanto a tensão se estabelecia entre os dois aliados.

**§9.** Adelaide sustentou a postura intransigente diante da cobrança do aliado e negou de pronto a revogação da ordem.
— Não revogarei a vigilância sobre Graça, e você será preso se continuar interferindo na investigação sobre a carta cifrada — advertiu a comandante com frieza categórica.
A recusa formal e a advertência direta atingiram Rômulo em cheio, ferindo a aliança que mantinham. Diante da hostilidade declarada e da ameaça explícita de confinamento, um profundo ressentimento contra Adelaide brotou no príncipe. A tenda de comando permaneceu em silêncio cortante enquanto os dois sustentavam a mútua afronta.

**§10.** Em sua tenda no acampamento de Monte Sereno, Graça recolheu com cautela as folhas com os rascunhos da chave da cifra, atenta aos passos dos guardas do lado de fora. Sabendo que fora colocada sob vigilância armada contínua e temendo que Pascoal comprovasse a falsificação da decifração que ela entregara a Adelaide, a escriba aproximou os papéis da chama de uma lamparina. O fogo consumiu as anotações detalhadas em silêncio, reduzindo a cinzas a prova de sua manobra e do teor da carta interceptada. Ela esfarelou os resíduos carbonizados com as pontas dos dedos, ocultando qualquer vestígio de que forjara a tradução do documento.
