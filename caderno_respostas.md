# Respostas do caderno: Transformer no abM (versão ajustada)

Matrícula A20251A0131, variante **gap 3, 3 símbolos (a, b, c)**, semente 509525.
Os números de "No seu notebook" vêm do `resultados.json` (uma seed, como o notebook treina).

---

## Página 1: O que 61% quer dizer?

### 1. Duas sequências com as mesmas letras

| sequência | posição do M | resposta | quantos a | quantos b |
|---|---|---|---|---|
| b a b a a M b b | 6 | a | 3 | 4 |
| a b a b b M a b | 6 | b | 3 | 4 |

Sem codificação de posição, para o vetor do M as duas são **iguais**, e ele acerta no máximo **1** das duas.

### 2. A regra da maioria

| sequência | resposta certa | quantos a | quantos b | maioria | acertou? |
|---|---|---|---|---|---|
| b a b b M a b a | b | 3 | 4 | b | sim |
| a a M b a b a a | a | 5 | 2 | a | sim |
| a b a b a b M b | a | 3 | 4 | b | não |

### 3. Por que a maioria acerta mais da metade?

| outras duas | aa | ab | ba | bb |
|---|---|---|---|---|
| maioria | a | a | a | b |

A regra acerta em **3** de 4 casos.

### No seu notebook

| gap | símbolos (k) | acaso (1/k) | regra da maioria | sem posição (escala 0) | concordância com a maioria | escala 0,1 |
|---|---|---|---|---|---|---|
| 3 | 3 | 0.3333 | 0.47 | 0.454 | 0.8245 | 0.4685 |

**Um colega chegou a 61% sem posição: o que ele aprendeu? E com a escala 0,1?**

Sem posição, o modelo aprendeu a contar símbolos, e não a tarefa. Ele tira 0,454, perto da regra da maioria (0,47) e acima do acaso (0,333), e concorda com a maioria em 0,82 das respostas: o ganho sobre o acaso vem da contagem. Com escala 0,1 o resultado (0,4685) praticamente não muda, porque a posição é fraca demais para ser aproveitada. Com escala 0,3 a acurácia já sobe para 0,993.

---

## Página 2: 100% no teste quer dizer que generalizou?

### 4. O teste que já estava no treino

| teste | bMba | abMb | bbaM | aMaa | baMb | bbbM |
|---|---|---|---|---|---|---|
| estava no treino? | sim | não | sim | não | sim | não |
| resposta certa | b | b | a | a | a | b |

Um modelo que só decorasse o treino acertaria com certeza **3** das 6 e chutaria as outras.

### 5. E se o M nunca caísse na posição 4?

Nesse treino, a letra pedida esteve nas posições **1 e 2**. Com o M na posição 4, a letra pedida está na posição **3**, onde o modelo **nunca** precisou buscar uma resposta.

**Que teste mostraria que ele aprendeu a regra, e não só as posições do treino?**

Testar com o M em posições que nunca apareceram no treino (aqui, a posição 4), usando sequências que também não estavam no treino. Acertar aí mostra que o modelo aprendeu "gap posições antes do M", e não as posições ou as sequências que já viu.

### No seu notebook

| fração do teste que estava no treino | acurácia no teste inteiro | M em posições vistas | M nas posições 11 a 15 |
|---|---|---|---|
| 0.0 | 1.0 | 1.0 | 0.332 |

**O que os seus números dizem sobre o que o modelo aprendeu?**

O modelo não decorou o treino: nenhuma sequência do teste estava no treino, e ele acerta 100%. Mas a regra ficou presa às posições vistas. Com o M nas posições 11 a 15, a acurácia cai para 0,332, igual ao acaso com 3 símbolos. Ou seja, ele aprendeu para onde olhar em cada posição do M que viu, e não uma regra válida para qualquer posição.

---

## Página 3: Para onde a consulta olha?

### 6. As outras posições

| posição | 1 | 2 | 3 | 4 | 5 | 6 | leitura | soma |
|---|---|---|---|---|---|---|---|---|
| e^nota | 1 | 1 | 20,1 | 1 | 2,7 | 1 | 1 | 27,8 |
| valor | +1 | +1 | +1 | +1 | 0 | −1 | 0 | |
| e^nota × valor | +1 | +1 | +20,1 | +1 | 0 | −1 | 0 | 22,1 |

### 7. O peso, a saída e a resposta

Peso da posição 3: 20,1 ÷ 27,8 = **0,72**. Saída: **0,79**. Resposta: **b**.

### 8. Trocar uma letra

| troca | soma de e^nota × valor | saída | resposta |
|---|---|---|---|
| posição 3 vira a | −18,1 | −0,65 | a |
| posição 1 vira a | +20,1 | +0,72 | b |

**Que regra essa atenção segue?**

Ela copia a letra da posição com a nota mais alta, a que está gap posições antes do M, e não segue a maioria. Essa posição recebe 0,72 do peso, então o valor dela decide a resposta mesmo com mais b do que a no resto da sequência.

### No seu notebook

| camada 0 · cabeça 0 | camada 0 · cabeça 1 | camada 1 · cabeça 0 | camada 1 · cabeça 1 | sem preferência (1 ÷ 16) |
|---|---|---|---|---|
| 0.0833 | 0.0738 | 0.8658 | 0.9365 | 0.0625 |

---

## Página 4: O mapa prova o mecanismo?

### 9. Confira o colega

| frase do colega | onde conferir | maior valor | confirma? |
|---|---|---|---|
| o M olha para a letra pedida | M → letra pedida, camada 1 | 0,27 | não |
| o token de leitura olha para o M | leitura → M, camada 2 | 0,25 | não |

Coluna que passa da régua nas duas seeds:
- Camada 1: **letras → M**. É a cabeça 2: 0,77 na seed 0 e 0,46 na seed 1.
- Camada 2: **leitura → letra pedida**. Todas as cabeças passam: 0,63 e 0,67 na seed 0, 0,84 e 0,73 na seed 1.

### 10. O teste de troca

**O que a troca mostra que o mapa não mostra? E as duas seeds usam a mesma cabeça para a mesma função?**

O mapa mostra para onde vai o peso, mas não o que decide a resposta. A troca é causal: mexer na letra pedida muda 100% das respostas, e mexer em outra letra muda 0%, então a resposta depende só dessa letra.

As seeds não usam as cabeças da mesma forma. Na camada 2, as duas cabeças fazem leitura → letra pedida nas duas seeds. Na camada 1, a cabeça 2 faz letras → M nas duas, mas só na seed 0 ela também faz leitura → M (0,995 contra 0,06 na seed 1).

### No seu notebook

| teste de troca | trocar a letra pedida: a resposta vira a nova letra | trocar só a vizinha: a resposta muda |
|---|---|---|
| modelo completo | 1.0 | 0.0 |
| sem posição | 0.4495 | 0.227 |

**O mecanismo do seu modelo em duas frases:**

Na camada 0, a consulta do M quase não olha para a letra pedida (0,083 e 0,074, perto do uniforme 0,0625). Na camada 1, as duas cabeças do M põem 0,87 e 0,94 do peso na letra 3 posições antes, e o modelo copia essa letra: trocá-la faz a resposta seguir a nova letra em 100% dos casos, e trocar a vizinha não muda nada (0%). Já o modelo sem posição segue a troca só em 0,45 dos casos e muda com a vizinha em 0,23, como esperado de quem só conta símbolos.

---

## Página 5: A comparação com a RNN é justa?

### 11. Resuma cada linha

| modelo | média | menor | maior | seeds acima de 90% |
|---|---|---|---|---|
| RNN da aula | 64,1 | 46 | 99,8 | 1 de 6 |
| RNN com vetores | 93,3 | 80 | 100 | 2 de 3 |

### 12. Conte os parâmetros da RNN da aula

Entrada 8 × 1: **8** + memória 8 × 8: **64** + viés: **8** + saída 8 + 1: **9** = **89**.

O Transformer tem cerca de **134** vezes mais parâmetros que a RNN com vetores (26.050 ÷ 194).

### 13. Julgue a frase

"A RNN não resolve o abM, e o Transformer resolve." Os números sustentam? **Não.**

**Por quê?** A RNN resolve em algumas seeds: a da aula chega a 99,8 numa delas, e a com vetores a 100 em duas de três. O que falta à RNN é constância. Além disso, a comparação mistura três diferenças: a entrada (número ou vetor), o tamanho (89 ou 194 parâmetros contra 26.050) e o número de seeds.

**O que precisaria mudar no experimento para sustentar "o Transformer é melhor que a RNN no abM"?**

Usar a mesma entrada (um vetor por símbolo), um número de parâmetros parecido, o mesmo treino e as mesmas seeds, em quantidade suficiente para comparar média e variação. Também seria bom testar sequências mais longas.

### No seu notebook

| | Transformer | RNN simples | LSTM | regra da maioria |
|---|---|---|---|---|
| parâmetros | 17379 | 12899 | 16019 | – |
| 16 símbolos, acurácia | 1.0 | 1.0 | 1.0 | página 1 |
| 40 símbolos, acurácia | 1.0 | 0.3145 | 1.0 | 0.4135 |

| RNN simples, 40 símbolos | 0 a 9 | 10 a 19 | 20 a 29 | 30 ou mais |
|---|---|---|---|---|
| acurácia | 0.3278 | 0.3034 | 0.3166 | 0.3143 |

**A frase de comparação que os seus números sustentam:**

Com número de parâmetros parecido (12,9 mil a 17,4 mil) e uma seed, os três modelos acertam 100% com 16 símbolos. Com 40 símbolos, a RNN simples cai para 0,31: abaixo da regra da maioria (0,41) e no nível do acaso em todas as distâncias, o que indica que ela não aprendeu a tarefa, e não que perde a informação com a distância. A LSTM e o Transformer continuam em 100%, então a diferença está entre a RNN simples e os outros dois, e não entre "RNN" e Transformer.

---

## Extensão: E se a entrada for um número?

### 14. Os vetores de b e de M

- b: **(3, 3)**
- M: **(4, 5)**

### 15. As notas de três consultas

| consulta | nota de a | nota de b | nota de M |
|---|---|---|---|
| (1, 0) | 2 | 3 | 4 |
| (1, −1) | 1 | 0 | −1 |
| (−2, 1) | −3 | −3 | −3 |

A nota de b fica **entre** as de a e de M (no último caso, as três são iguais).

### 16. Um vetor livre para cada símbolo

As notas são a **−1**, b **1**, M **0**, e quem fica na frente é **b**.

**Que relação isso impõe, e por que ela não faz sentido no abM?**

Impõe a ordem a < b < M: b fica sempre "no meio", e a nota dele é sempre a média das notas de a e de M. Assim, nenhuma consulta consegue destacar b acima dos outros dois. No abM os símbolos são só categorias, sem ordem entre eles, e o modelo precisa conseguir olhar para qualquer um deles isoladamente.