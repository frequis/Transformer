# Respostas do caderno: Transformer no abM

Matrícula A20251A0131, variante **gap 3, 3 símbolos (a, b, c)**, semente 509525.
Os números de "No seu notebook" vêm do `resultados.json`. O notebook do starter roda **uma seed só**, e alguns campos do caderno pedem coisas que ele não gera; esses estão marcados como **não gerado pelo notebook**.

---

## Página 1: O que 61% quer dizer?

### 1. Duas sequências com as mesmas letras

| sequência | posição do M | resposta | quantos a | quantos b |
|---|---|---|---|---|
| b a b a a M b b | 6 | a (posição 4) | 3 | 4 |
| a b a b b M a b | 6 | b (posição 4) | 3 | 4 |

Sem codificação de posição, para o token de leitura as duas são **iguais** (mesmos símbolos, mesmas contagens), e ele acerta no máximo **1** das duas.

### 2. A regra da maioria

| sequência | resposta certa | quantos a | quantos b | maioria | acertou? |
|---|---|---|---|---|---|
| b a b b M a b a | b (posição 3) | 3 | 4 | b | sim |
| a a M b a b a a | a (posição 1) | 5 | 2 | a | sim |
| a b a b a b M b | a (posição 5) | 3 | 4 | b | não |

### 3. Por que a maioria acerta mais da metade?

| outras duas | aa | ab | ba | bb |
|---|---|---|---|---|
| maioria | a | a | a | b |

A regra acerta em **3** de 4 casos.

### No seu notebook

- Variante: gap **3**, **3** símbolos.
- Sem posição: **0,454**. É uma seed só; a média de 3 seeds não é gerada pelo notebook.
- Regra da maioria no seu teste: **0,47**.
- Escala 0,1: **0,4685**. Também é uma seed só; as outras duas não são geradas.

**Um colega chegou a 61% sem posição: o que ele aprendeu? E com a escala 0,1?**

Ele não aprendeu a tarefa: aprendeu a contar os símbolos. No meu experimento, o modelo sem posição tirou 0,454, a regra da maioria tirou 0,47, e os dois dão a mesma resposta em 0,82 das sequências. O acaso é 0,33. Ou seja, o ganho sobre o acaso vem inteiro da contagem, que é a única informação que chega sem posição. O teste de troca confirma: trocar a letra pedida só leva o modelo a responder a nova letra em 0,45 dos casos, e trocar um vizinho muda a resposta em 0,23, porque qualquer letra mexe na contagem.

Com escala 0,1 o resultado foi 0,4685, praticamente o mesmo. A posição está lá, mas fraca demais para o modelo aprender a usá-la em 30 épocas. Com escala 0,3 o modelo já chega a 0,993, e com escala 1 a 1,0.

---

## Página 2: 100% no teste quer dizer que generalizou?

### 4. O teste que já estava no treino

Treino: aMab, bMba, aMbb, bMaa, abMa, baMb, bbMa, aaMb, abaM, bbaM, aabM, babM.

| teste | bMba | abMb | bbaM | aMaa | baMb | bbbM |
|---|---|---|---|---|---|---|
| estava no treino? | sim | não | sim | não | sim | não |
| resposta certa | b | b | a | a | a | b |

Um modelo que só decorasse o treino acertaria com certeza **3** das 6 e chutaria as outras.

### 5. E se o M nunca caísse na posição 4?

Nesse treino, a letra pedida esteve nas posições **1 e 2**. Com o M na posição 4, a letra pedida está na posição **3**, onde o modelo **nunca** precisou buscar uma resposta.

**Que teste mostraria que ele aprendeu a regra, e não só as posições do treino?**

Um teste com o M em posições que não apareceram no treino; aqui, a posição 4. Também precisa ser feito só com sequências que não estavam no treino. Se ele acertar aí, aprendeu a regra "gap posições antes do M" e não decorou posições nem sequências.

### No seu notebook

- Teste que estava no treino: **0,0** (nenhuma sequência de teste aparece no treino).
- Seed 0, acurácia no teste inteiro: **1,0**.
- Só no que não estava no treino: **1,0** (como a sobreposição é 0, é o teste inteiro).
- Treino com o M antes da posição 11. Posições vistas: **1,0**. Posições novas: **0,332**.

**O que os seus números dizem sobre o que o modelo aprendeu?**

O modelo não decorou o treino: nenhuma sequência de teste estava no treino, e ele acerta 100%. Mas a regra que ele aprendeu está presa às posições que viu. Com o M em posições novas (11 a 15), a acurácia cai para 0,332, que é o acaso com 3 símbolos. Então ele aprendeu "para o M em cada posição que vi, olhe para tal posição", e não "olhe gap posições para trás" de forma independente da posição.

---

## Página 3: Para onde o token de leitura olha?

### 6. As outras posições

| posição | 1 | 2 | 3 | 4 | 5 | 6 | leitura | soma |
|---|---|---|---|---|---|---|---|---|
| símbolo | b | b | b | b | M | a | – | |
| nota | 0 | 0 | 3 | 0 | 1 | 0 | 0 | |
| e^nota | 1 | 1 | 20,1 | 1 | 2,7 | 1 | 1 | 27,8 |
| valor | +1 | +1 | +1 | +1 | 0 | −1 | 0 | |
| e^nota × valor | +1 | +1 | +20,1 | +1 | 0 | −1 | 0 | 22,1 |

### 7. O peso, a saída e a resposta

Peso da posição 3: 20,1 ÷ 27,8 = **0,72**. Saída: 22,1 ÷ 27,8 = **0,79**. Resposta: **b**.

### 8. Trocar uma letra

| troca | soma de e^nota × valor | saída | resposta |
|---|---|---|---|
| posição 3 vira a | −18,1 | −0,65 | a |
| posição 1 vira a | +20,1 | +0,72 | b |

**Que regra essa atenção segue?**

Ela copia a letra da posição com a nota mais alta (a posição 3, gap 2 antes do M) e não segue a maioria. Quase todo o peso (0,72) está nessa posição, então o valor dela decide o sinal da saída, mesmo com mais b do que a no resto.

### No seu notebook

O meu modelo não tem token de leitura: a resposta sai do vetor na posição do M. Por isso os números abaixo são o peso da consulta do M na letra pedida, na segunda camada (`camada1` no json, que conta a partir de 0).

- Cabeça 1: **0,8658**.
- Cabeça 2: **0,9365**.
- Peso sem preferência: 1/16 = **0,0625**.

---

## Página 4: O mapa prova o mecanismo?

### 9. Confira o colega

| frase do colega | onde conferir | maior valor | confirma? |
|---|---|---|---|
| o M olha para a letra pedida | M → letra pedida, camada 1 | 0,27 (seed 1, cabeça 1); na seed 0, 0,15 | não (abaixo de 0,4) |
| o token de leitura olha para o M | leitura → M, camada 2 | 0,25 (seed 0, cabeça 1); na seed 1, 0,22 | não (abaixo de 0,4) |

Coluna que passa da régua nas duas seeds:
- Camada 1: **letras → M**. Cabeça 2: 0,77 na seed 0 e 0,46 na seed 1.
- Camada 2: **leitura → letra pedida**. As duas cabeças, nas duas seeds: 0,63/0,67 e 0,84/0,73.

### 10. O teste de troca

**O que a troca mostra que o mapa não mostra? E as duas seeds usam a mesma cabeça para a mesma função?**

O mapa só mostra para onde vai o peso, não o que de fato decide a resposta. A troca é causal: mexer na letra pedida muda 100% das respostas, e mexer em outra letra muda 0%. Isso prova que a resposta depende dessa letra e de nenhuma outra, seja qual for o caminho.

As seeds não dividem o trabalho do mesmo jeito. Na camada 2, as duas cabeças das duas seeds fazem leitura → letra pedida. Na camada 1, a cabeça 2 faz letras → M nas duas seeds, mas na seed 0 ela também faz leitura → M (0,995), o que não acontece na seed 1 (0,06).

### No seu notebook

- Respostas que mudam ao trocar a letra pedida: **1,0**. É o `segue_troca`: em 100% dos casos o modelo passa a responder a nova letra.
- Ao trocar outra letra: **0,0**. É o `muda_controle`, e no notebook a "outra letra" é o vizinho imediato do alvo.

**O mecanismo do seu modelo em duas frases:**

Na primeira camada, a consulta do M quase não olha para a letra pedida (0,083 e 0,074, perto do uniforme 0,0625). Na segunda camada, as duas cabeças do M concentram 0,87 e 0,94 do peso na letra 3 posições antes, e o modelo responde copiando essa letra: trocá-la muda 100% das respostas, e trocar o vizinho muda 0%.

---

## Página 5: A comparação com a RNN é justa?

### 11. Resuma cada linha

| modelo | média | menor | maior | seeds acima de 90% |
|---|---|---|---|---|
| RNN da aula | 64,1 | 46 | 99,8 | 1 de 6 |
| RNN do starter | 93,3 | 80 | 100 | 2 de 3 |

### 12. Conte os parâmetros da RNN da aula

Entrada 8 × 1: **8** + memória 8 × 8: **64** + viés: **8** + saída 8 + 1: **9** = **89**.

A RNN do starter tem 194 parâmetros, e o Transformer, 26.050: cerca de **134** vezes mais.

### 13. Julgue a frase

"A RNN não resolve o abM, e o Transformer resolve." **Não sustentam.**

**Por quê?** A RNN resolve em algumas seeds: a da aula chegou a 99,8 numa seed, e a do starter a 100 em duas de três. O que muda é a confiabilidade, não a capacidade. A comparação também mistura vários fatores ao mesmo tempo:
- a codificação da entrada: na RNN da aula é um número, no Transformer um vetor por símbolo;
- o tamanho: 89 ou 194 parâmetros contra 26.050;
- o número de seeds, que é diferente entre os modelos.

**O que precisaria mudar para sustentar "o Transformer é melhor que a RNN no abM"?** Comparar com a mesma entrada (um vetor por símbolo), número de parâmetros parecido, o mesmo treino e as mesmas seeds, em número suficiente para ver média e dispersão. O ideal é testar também comprimentos maiores, onde a distância até o fim pesa para a RNN.

### No seu notebook

- **Teste sem repetição.** Nenhuma sequência do teste está no treino, então vale o teste inteiro. É uma seed só; não há 3 seeds.
  - RNN: **1,0** (LSTM: **1,0**).
  - Transformer: **1,0**.
- **Parâmetros.**
  - RNN: **12.899** (LSTM: **16.019**).
  - Transformer: **17.379**.
- **Com 40 símbolos, no teste inteiro.**
  - RNN: **0,3145** (LSTM: **1,0**).
  - Transformer: **1,0**.
- **RNN, 40 símbolos, por distância até o fim.** O notebook dá faixas, não metades exatas: 0–9 **0,328**, 10–19 **0,303**, 20–29 **0,317**, 30+ **0,314**.
  - Letra pedida mais perto do fim (0–19): cerca de **0,32**.
  - Mais longe (20+): cerca de **0,32**.

**A frase de comparação que os seus números sustentam:**

Com número de parâmetros parecido (12,9 mil a 17,4 mil) e uma seed, os três modelos acertam 100% com 16 símbolos. Com 40 símbolos, a RNN simples fica no acaso (0,31) em todas as distâncias, enquanto a LSTM e o Transformer continuam em 100%. Isso mostra que, com uma seed, a RNN simples não treinou nas sequências longas. Não basta para dizer que o Transformer é melhor que a RNN em geral, porque a LSTM empata com ele.

---

## Extensão: E se a entrada for um número?

### 14. Os vetores de b e de M

- b: 2 × (1, 2) + (1, −1) = **(3, 3)**
- M: 3 × (1, 2) + (1, −1) = **(4, 5)**

### 15. As notas de três consultas

| consulta | nota de a | nota de b | nota de M |
|---|---|---|---|
| (1, 0) | 2 | 3 | 4 |
| (1, −1) | 1 | 0 | −1 |
| (−2, 1) | −3 | −3 | −3 |

A nota de b fica sempre **entre** as notas de a e de M; no último caso, as três são iguais.

### 16. Um vetor livre para cada símbolo

Com a consulta (−1, 1), as notas são a **−1**, b **1**, M **0**, e quem fica na frente é **b**.

**Que relação isso impõe, e por que ela não faz sentido no abM?**

Impõe uma ordem a < b < M, como se b estivesse "no meio" de a e de M. Como o vetor de b é a média dos outros dois, a nota de b é sempre a média das notas de a e de M, e nenhuma consulta consegue destacar b sozinho acima dos dois. No abM os símbolos são categorias sem ordem: b não está entre a e M em nenhum sentido, e o modelo precisa conseguir olhar para qualquer símbolo isoladamente.

### No seu notebook

- Entrada como número, 3 seeds: **não gerado pelo notebook** (o starter só tem entrada com um vetor por símbolo).
