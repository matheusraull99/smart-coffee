# smart-coffee
"Simulador de cafeteira inteligente em Python".

---

# 📂 Estrutura do Projeto

```
smart-coffee/
│── README.md
│── requirements.txt
│── main.py
│── smartcoffee/
│   ├── __init__.py
│   ├── machine.py
│   └── scheduler.py
│── data/
│   └── logs.txt
```

---

# 📝 README.md

````markdown
# ☕ Smart Coffee – Cafeteira Inteligente

Este é um projeto em Python que simula uma **cafeteira inteligente**.  
Ele permite preparar diferentes tipos de café, verificar o estoque de insumos e até **agendar um horário para o preparo**.

## 🚀 Funcionalidades
- Escolha do tipo de café (expresso, coado, cappuccino).
- Intensidade (forte, médio, fraco).
- Controle de quantidade de água.
- Verificação automática de estoque.
- Agendamento de preparo.
- Registro de consumo em arquivo de log.

## 📂 Estrutura
- `main.py` → Executa o programa.
- `smartcoffee/machine.py` → Classe principal da cafeteira.
- `smartcoffee/scheduler.py` → Funções de agendamento.
- `data/logs.txt` → Registro de cafés preparados.

## ▶️ Como Executar
1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/smart-coffee.git
   cd smart-coffee
````

2. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

3. Rode o programa:

   ```bash
   python main.py
   ```

## 📌 Melhorias Futuras

* Interface gráfica (Tkinter ou PyQt).
* API com Flask/Django.
* Dashboard com histórico de consumo.
* Integração com notificações (e-mail/Telegram).

---

````

---

# ⚙️ requirements.txt

```txt
schedule
````

(Usei a lib `schedule` para facilitar o agendamento de cafés ⏰).

---

# 🖥️ Código

## `main.py`

```python
from smartcoffee.machine import SmartCoffee
from smartcoffee.scheduler import agendar_cafe

def menu():
    cafeteira = SmartCoffee()

    while True:
        print("\n=== ☕ Smart Coffee ===")
        print("1. Status da cafeteira")
        print("2. Preparar café")
        print("3. Agendar café")
        print("4. Sair")
        opcao = input("Escolha uma opção: ")

        if opcao == "1":
            cafeteira.status()
        elif opcao == "2":
            tipo = input("Tipo (expresso/coado/cappuccino): ")
            intensidade = input("Intensidade (fraco/médio/forte): ")
            quantidade = int(input("Quantidade de água (ml): "))
            cafeteira.preparar_cafe(tipo, intensidade, quantidade)
        elif opcao == "3":
            horario = input("Digite o horário (HH:MM): ")
            tipo = input("Tipo de café: ")
            agendar_cafe(horario, cafeteira, tipo)
        elif opcao == "4":
            print("👋 Saindo...")
            break
        else:
            print("⚠️ Opção inválida!")

if __name__ == "__main__":
    menu()
```

---

## `smartcoffee/machine.py`

```python
import time
from datetime import datetime

class SmartCoffee:
    def __init__(self):
        self.agua = 1000
        self.grao = 500
        self.leite = 500
        self.log_file = "data/logs.txt"

    def status(self):
        print(f"Água: {self.agua}ml | Grãos: {self.grao}g | Leite: {self.leite}ml")

    def preparar_cafe(self, tipo="expresso", intensidade="médio", quantidade=200):
        if self.agua < quantidade:
            print("⚠️ Água insuficiente!")
            return
        if self.grao < 10:
            print("⚠️ Café insuficiente!")
            return

        print(f"☕ Preparando um {tipo} ({intensidade}) com {quantidade}ml de água...")
        time.sleep(2)
        self.agua -= quantidade
        self.grao -= 10

        if tipo == "cappuccino":
            if self.leite < 50:
                print("⚠️ Leite insuficiente!")
                return
            self.leite -= 50

        log = f"{datetime.now()} - {tipo} ({intensidade}, {quantidade}ml)\n"
        with open(self.log_file, "a") as f:
            f.write(log)

        print("✅ Café pronto! Aproveite!")
```

---

## `smartcoffee/scheduler.py`

```python
import schedule
import time
from threading import Thread

def agendar_cafe(horario, cafeteira, tipo="expresso"):
    def job():
        cafeteira.preparar_cafe(tipo)

    schedule.every().day.at(horario).do(job)

    def run_scheduler():
        while True:
            schedule.run_pending()
            time.sleep(1)

    t = Thread(target=run_scheduler, daemon=True)
    t.start()
    print(f"⏰ Café agendado para {horario} ({tipo})")
```

---
