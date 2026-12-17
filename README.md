# Simulando Ransomware e Keylogger em Python
Estudo educacional sobre ransomware e keylogger em Python(trilha de SOC).

# Simulação de Malware em Ambiente Controlado — Estudo Educacional

## ⚠️ Aviso Importante
Este repositório tem fins **exclusivamente educacionais**, desenvolvido como parte
de um desafio de aprendizagem. Todo o estudo foi realizado em ambiente isolado, sem acesso
a dados reais, redes de terceiros ou sistemas de produção. Não há aqui nenhuma
ferramenta funcional de ataque, captura furtiva de dados ou exfiltração automática.

## 🎯 Objetivo
Compreender, na prática e na teoria, como funcionam dois tipos comuns de
malware — ransomware e keylogger — para entender como um analista de SOC
detecta, investiga e responde a esse tipo de ameaça.

## 📌 Escopo do projeto

**Propósito:** entender, na prática, como um ransomware cifra arquivos e como esse
comportamento aparece nos logs e nas ferramentas de um SOC. O objetivo é do lado
defensivo: saber o que monitorar e como responder.

**Por que o código completo não foi publicado:** o programa desenvolvido funciona
como um ransomware real, ainda que restrito a arquivos de teste. Publicá-lo em um
repositório público criaria um artefato reutilizável para fins maliciosos, mesmo
sem intenção, e isso não traz ganho para a parte defensiva do estudo. Por isso,
o repositório documenta o funcionamento, as etapas do ataque e os indicadores de
detecção, sem disponibilizar o programa completo.

**O que está no repositório:**
- Descrição do funcionamento do ransomware e do keylogger (`ransomware.md`, `keylogger.md`)
- Reflexão sobre detecção, prevenção e mapeamento MITRE ATT&CK (`defesa.md`)
- Capturas de tela do teste em ambiente isolado, antes e depois da cifragem (pasta `/images`)

**O que foi mantido fora:** o código funcional do ransomware e do keylogger, a
chave gerada nos testes e qualquer pasta com dados de teste. Isso segue o princípio
de não publicar ferramentas que possam ser reutilizadas para atacar terceiros.

## 📂 Estrutura do repositório

| Arquivo | Conteúdo |
|---|---|
| [`ransomware.md`](./ransomware.md) | Como o ransomware funciona, o que foi testado e o script estudado |
| [`keylogger.md`](./keylogger.md) | Como o keylogger funciona, o que foi testado e as bibliotecas estudadas |
| [defesa.md](./defesa.md) | 🚧 Em construção — reflexão sobre detecção, prevenção e MITRE ATT&CK |
