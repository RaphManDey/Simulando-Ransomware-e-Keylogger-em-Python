# 🛡️ Defesa em cibersegurança
 
Nenhuma ferramenta protege sozinha. A ideia é a **defesa em profundidade**: várias camadas, para que, se uma falhar, outra segure.
 
---
 
## 🦠 Antivírus e EDR
- O antivírus detecta malware por **assinaturas** (ameaças já conhecidas) e por **heurística e comportamento** (atividades anormais).
- O **EDR**, registra o que acontece nas máquinas e ajuda a investigar e isolar um computador comprometido.
 
---
 
## 🔥 Firewall e tráfego de rede
- Controla o que entra e sai da rede, com base em regras.
- Precisa estar atualizado e bem configurado: bloquear por padrão e liberar só o necessário.
- **IDS** detecta e alerta sobre tráfego suspeito; **IPS** também bloqueia.
 
---
 
## 🤖 Inteligência artificial
- Ajuda a identificar padrões anormais e pode bloquear ações ou configurações perigosas automaticamente.
- Pode errar (falsos positivos e falsos negativos), por isso precisa de ajuste e revisão humana.
 
---
 
## 🎭 Usuário e engenharia social
- O usuário é um dos alvos mais explorados, pois pode ser enganado (phishing, ligações falsas, pretextos).
- Desconfiar de urgência, links, anexos e pedidos de senha ou código.
- Treinamentos frequentes e um canal fácil para reportar suspeitas.
 
---
 
## 🔑 Controle de acesso
- Senhas fortes e únicas, com gerenciador de senhas.
- **MFA** (autenticação multifator).
- **Menor privilégio:** cada um acessa só o que precisa.
 
---
 
## 🔄 Atualizações
- Manter sistema, programas, firmware e antivírus atualizados, priorizando falhas que já estão sendo exploradas.
 
---
 
## 👁️ Monitoramento de arquivos
 
Um ataque costuma deixar rastro antes de ser percebido "a olho nu": arquivos sendo criados, renomeados ou alterados em volume muito maior que o normal. É exatamente esse padrão que o monitoramento de arquivos em massa tenta pegar.
 
- **FIM (File Integrity Monitoring):** compara o estado atual de pastas e arquivos importantes com um estado de referência (um *hash* tirado antes) e alerta quando algo muda fora do esperado — criação, edição, exclusão ou troca de permissão.
- **Como ajuda contra ransomware:** um ransomware típico altera centenas ou milhares de arquivos em poucos minutos, muitas vezes trocando a extensão deles. Um FIM bem configurado detecta esse pico de alterações quase em tempo real e pode disparar um alerta ou até isolar a máquina automaticamente.
- **Ferramentas comuns:** Wazuh (Linux/multiplataforma); no Windows, o próprio Sysmon mais regras de SIEM cumpre papel parecido.
- **Logs e SIEM:** centralizam os eventos de várias máquinas em um só lugar, o que facilita enxergar um ataque que está acontecendo em vários pontos da rede ao mesmo tempo, e não só numa máquina isolada.
 
**Recomendações:** monitorar pelo menos as pastas de documentos, servidores de arquivos e backups, definir um limite de "alterações por minuto" que dispare alerta, e revisar os alertas com frequência — um FIM que ninguém olha não protege nada.
 
---
 
## 💾 Backup offline
 
Backup é a última linha de defesa: se todas as outras camadas falharem e os dados forem criptografados ou apagados, é o backup que permite recuperar tudo sem pagar resgate algum.
 
- **Regra 3-2-1:** 3 cópias dos dados, em 2 tipos de mídia diferentes (por exemplo, HD interno e nuvem), com 1 cópia fora do local principal.
- **Por que "offline" importa:** ransomwares modernos não atacam só os arquivos do usuário — eles procuram ativamente por backups conectados à rede (discos de rede, nuvens sincronizadas automaticamente) e tentam criptografar ou apagar esses também. Um backup **offline** (um HD externo desconectado após a cópia, uma fita, ou um backup **imutável**, que não pode ser alterado nem pelo administrador por um período) fica fora do alcance do malware.
- **Boas práticas:**
  - Automatizar a rotina de backup, mas desconectar a mídia depois (ou usar um serviço com *imutabilidade*/*versionamento*, que mantém versões antigas mesmo se a atual for corrompida).
  - Guardar pelo menos uma cópia fisicamente separada do ambiente principal.
  - **Testar a restauração** periodicamente — um backup que nunca foi restaurado é só uma suposição de que funciona.
 
---
 
## 🧪 Análise de malware (Blue Team)
- Analisar somente em **sandbox** ou **máquina virtual isolada**, nunca na máquina de trabalho.
- Desativar pastas compartilhadas e área de transferência, e cortar o acesso à internet e à rede local.
- Criar um *snapshot* antes e restaurar depois.
- **Análise estática:** examinar o arquivo sem executar.
- **Análise dinâmica:** executar e observar o comportamento.

**Atenção**: alguns malwares percebem que estão em uma VM e mudam de comportamento.
 
---
 
## 🚨 Resposta a incidentes
- Preparar, detectar, conter, eliminar, recuperar e registrar as lições aprendidas.
 
---
 
## 🗺️ Mapeamento MITRE ATT&CK
 
Técnicas relacionadas ao que foi estudado neste repositório:
 
| Tática | Técnica (ID) | Onde aparece no estudo |
|---|---|---|
| Acesso inicial | Phishing (T1566) | Forma mais comum de entrega de ransomware e keylogger |
| Execução | User Execution (T1204) | A vítima executa o arquivo malicioso |
| Impacto | Data Encrypted for Impact (T1486) | Criptografia dos arquivos pelo ransomware |
| Impacto | Inhibit System Recovery (T1490) | Ransomwares que tentam apagar backups e cópias de sombra |
| Coleta | Input Capture (T1056) | Captura de teclas pelo keylogger |
| Exfiltração | Exfiltration Over Web Service / Alternative Protocol (T1567 / T1048) | Envio dos dados capturados para fora do ambiente |
| Defense Evasion | Virtualization/Sandbox Evasion (T1497) | Malwares que mudam de comportamento ao detectar uma VM |
 
---

 ## 🎯 Conclusão
O conhecimento é o que faz as camadas funcionarem: saber analisar, se proteger, atualizar e não ser enganado.
