# Contribuindo com o AsyncEval

Benchmark que avalia se LLMs preveem a saída exata de programas pequenos e determinísticos de concorrência em Python 3.12 (asyncio, threads e contextvars).

## Regra central

Cada tarefa tem **uma única resposta verificável**, obtida executando o programa de verdade — nunca escreva a saída esperada “de cabeça”. Se o comportamento depender de timing ou da máquina, a tarefa não serve para o benchmark.

## Adicionando uma tarefa

1. Crie o arquivo da tarefa em `tests/` seguindo o formato JSON das tarefas existentes.
2. Rode `verify_references.py` para confirmar a saída de referência.
3. Documente a regra testada na tabela do `README.md`.
4. Se um modelo falhar de um jeito interessante, registre em `FAILURES.md`.

## Fluxo de trabalho

1. Branch a partir da `main`: `feat/nome-curto`, `fix/nome-curto` ou `docs/nome-curto`.
2. Commits pequenos, no padrão `tipo: descrição curta`.
3. Pull request explicando a regra de concorrência envolvida e como a referência foi verificada.

## Ambiente

```bash
pip install -r requirements.txt
python runner.py
python analyze.py
```
