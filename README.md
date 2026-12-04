# Ponderada: um Transformer para o abM

**Nome:** Felipe Viana
**Matrícula:** A20251A0131

## Como rodar os testes

```sh
python -m pip install -r requirements.txt
python -m pytest testes -q
```

## Arquivos

- `modelo.py`: codificação de posição senoidal, atenção com várias cabeças e bloco do encoder (pré-normalização).
- `analise.py`: regra da maioria e teste de troca.
- `ponderada.ipynb`: notebook executado, com as saídas.
- `resultados.json`: números da execução usados no caderno.
- `caderno.pdf`: caderno preenchido.
