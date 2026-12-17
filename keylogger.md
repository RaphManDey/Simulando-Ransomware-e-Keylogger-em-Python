# ⌨️ Keylogger Simulado
 
---
 
## 📝 O que é o projeto
 
Este projeto é uma **simulação educacional de keylogger**, desenvolvida em Python para demonstrar conceitos relacionados ao monitoramento de entradas de teclado e à segurança da informação. O objetivo é compreender como esse tipo de ameaça funciona e estudar formas de identificação e prevenção.
 
A simulação utiliza **entradas fictícias**, sem registrar teclas digitadas pelo usuário ou capturar informações pessoais.
 
---
 
## ⌨️ Como funciona o keylogger
 
Um keylogger é um tipo de software que registra as teclas pressionadas em um dispositivo. Em situações maliciosas, pode ser utilizado para capturar informações confidenciais, como senhas e dados pessoais.
 
Neste projeto, o comportamento é representado de maneira controlada, utilizando dados de exemplo para demonstrar o conceito **sem realizar monitoramento real do teclado**.
 
---
 
## ⚙️ Estrutura do projeto
 
O projeto utiliza a biblioteca pynput para trabalhar com eventos do teclado e identificar as teclas pressionadas.
 
- **`from pynput import keyboard`:** importa os recursos necessários para trabalhar com eventos do teclado.
- **`IGNORAR`:** define uma lista de teclas modificadoras, como Shift, Ctrl, Alt e Caps Lock, que não devem ser consideradas no registro.
- **`on_press(key)`:** função responsável por tratar os eventos de pressionamento das teclas.
- **`key.char`:** permite identificar caracteres de teclas comuns.
- **`except AttributeError`:** trata teclas especiais que não possuem o atributo char.
- **`keyboard.Key.space`, `keyboard.Key.enter` e `keyboard.Key.tab`:** permitem identificar teclas especiais, como espaço, Enter e Tab.
- **`log.txt`:** arquivo utilizado para armazenar os registros produzidos pelo programa.
 
---
 
## ▶️ Fluxo de execução
 
O projeto utiliza a função on_press(key) para tratar os eventos de teclado. Quando uma tecla é pressionada, verifica se ela corresponde a um caractere comum ou a uma tecla especial. Os registros são direcionados ao arquivo log.txt.
 
---
 
## 🔎 Observações de segurança
 
- Keyloggers maliciosos podem comprometer a privacidade e a segurança dos usuários.
- O registro não autorizado de teclas pode expor senhas e outras informações confidenciais.
- Monitoramento de processos, análise de comportamentos suspeitos e soluções de segurança podem ajudar na identificação desse tipo de ameaça.
- A simulação utiliza somente dados fictícios e **não coleta informações pessoais**.
 
---
 
## 📌 Resumo
 
O projeto demonstra, de forma controlada e educacional, o conceito de keylogger e seus possíveis riscos à segurança da informação, contribuindo para os estudos de análise de ameaças e defesa cibernética voltados à atuação em um SOC N1.
