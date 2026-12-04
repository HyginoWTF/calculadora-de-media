# 📝 Calculadora de Média em Python

Um projeto bem simples que fiz só porque estava com vontade! 😄

Eu digito duas notas e o programa calcula a média e diz se fui aprovado, de recuperação ou reprovado.

## Como funciona

O programa soma as duas notas, divide por 2 e compara o resultado:

| Média | Resultado |
|---|---|
| 7 ou mais | Aprovado |
| De 5 até menos de 7 | Recuperação |
| Menos de 5 | Reprovado |

## O que eu treinei

- `if`, `elif` e `else` com faixas de valores
- Operadores de comparação (`>=`)
- Cálculo de média com soma e divisão
- `input()` com `float()` para aceitar notas decimais
- f-strings para mostrar o resultado

## Como rodar

1. Instale o [Python 3](https://www.python.org/downloads/)
2. Baixe o arquivo `calculadora_media.py`
3. Abra o terminal na pasta do arquivo e digite:

```bash
python calculadora_media.py
```

## Exemplo

```
Digite a nota 1: 8
Digite a nota 2: 6
Aprovado com 7.0
```

## O que aprendi 🧠

- Com `if`, `elif` e `else` nessa ordem, o Python para na primeira condição verdadeira, então não preciso escrever "menor que 7" no `elif`: ele só chega ali se a média já não for 7 ou mais.
- Nesse projeto usei o `else` no final porque só sobra uma possibilidade (reprovado), e ele já cobre tudo o que não entrou nas condições de cima.

## O que vem depois

- [ ] Não quebrar se eu digitar uma letra (`try/except`)
- [ ] Aceitar mais de duas notas
- [ ] Impedir notas fora do intervalo de 0 a 10
- [ ] Repetir o programa com `while` para calcular a média de vários alunos

---

Feito por **Hygino**, aprendendo um projeto de cada vez 🚀
