# Lista de Tarefas com Python

Projeto simples desenvolvido em Python utilizando a biblioteca `schedule` para executar tarefas automaticamente em intervalos de tempo.

## 🚀 Tecnologias
- Python 3
- schedule

## ▶️ Como executar

1. Instale a biblioteca:

```bash
pip install schedule
```

2. Execute o programa:

```bash
python pythonzinho.py
```

## 📚 Objetivo

Este projeto foi desenvolvido para praticar:
- Funções em Python;
- Bibliotecas externas;
- Automação de tarefas;
- Estruturas de repetição e agendamento de execução.

## 👩‍💻 Autora

Anna Costa

import schedule
import time

# Lista de tarefas
tarefas = [
    "Estudar Python",
    "Fazer exercícios",
    "Ler um capítulo",
    "Revisar conteúdos"
]

# Índice da tarefa atual
indice = 0

def mostrar_tarefa():
    global indice

    if indice < len(tarefas):
        print(f"Tarefa: {tarefas[indice]}")
        indice += 1
    else:
        print("Todas as tarefas foram exibidas.")
        return schedule.CancelJob  # Para o agendamento

# Executa uma tarefa a cada 5 segundos
schedule.every(5).seconds.do(mostrar_tarefa)

while True:
    schedule.run_pending()
    time.sleep(1)
