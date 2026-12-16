# Simulando-Ransomware-e-Keylogger-em-Python-Estudo-de-Blue-Team
Estudo educacional sobre ransomware e keylogger em Python, com foco em detecção, defesa e MITRE ATT&amp;CK (projeto da trilha de SOC).

# Simulação de Malware em Ambiente Controlado — Estudo Educacional

## ⚠️ Aviso Importante
Este repositório tem fins **exclusivamente educacionais**, desenvolvido como parte
de um desafio de aprendizagem (DIO) voltado para formação em SOC (Security
Operations Center). Todo o estudo foi realizado em ambiente isolado, sem acesso
a dados reais, redes de terceiros ou sistemas de produção. Não há aqui nenhuma
ferramenta funcional de ataque, captura furtiva de dados ou exfiltração automática.

## 🎯 Objetivo
Compreender, na prática e na teoria, como funcionam dois tipos comuns de
malware — ransomware e keylogger — para entender como um analista de SOC
detecta, investiga e responde a esse tipo de ameaça.

## 📂 Estrutura do repositório

| Arquivo | Conteúdo |
|---|---|
| [`ransomware.md`](./ransomware.md) | Como o ransomware funciona, o que foi testado e o script estudado |
| [`keylogger.md`](./keylogger.md) | Como o keylogger funciona, o que foi testado e as bibliotecas estudadas |
| [`defesa.md`](./defesa.md) | Reflexão sobre detecção, prevenção e mapeamento MITRE ATT&CK |

## 🛠️ Tecnologias estudadas
- Python 3
- `cryptography` (Fernet)
- `pynput`
- `smtplib`
