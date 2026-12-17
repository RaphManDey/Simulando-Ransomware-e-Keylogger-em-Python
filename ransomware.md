# Ransomware Simulado

## 📝 O que é o programa
Este projeto é uma simulação educacional de ransomware, desenvolvida em Python para demonstrar conceitos de criptografia e descriptografia de arquivos utilizando a biblioteca cryptography e o algoritmo Fernet. O programa não exige pagamento, não possui mensagem de resgate e foi desenvolvido para fins de aprendizado em cibersegurança.

## 🔐 Como a criptografia funciona
O Fernet utiliza AES-128 no modo CBC para criptografar os dados e HMAC-SHA256 para verificar sua integridade e autenticidade. A recuperação dos arquivos depende da utilização da chave secreta correta.

## ⚙️ Estrutura do código
O programa importa Fernet, responsável pelas operações criptográficas, e os, utilizado para verificar se o arquivo da chave já existe.

- `gerar_chave()`: cria uma chave secreta aleatória e a salva no arquivo `chave.key`.
- `carregar_chave()`: lê esse arquivo e devolve a chave para uso nas operações.
- `criptografar_arquivo()`: carrega a chave, lê o conteúdo do `teste.txt` em modo binário, transforma os dados com `f.encrypt()` e grava o resultado no mesmo arquivo, substituindo o original.
- `descriptografar_arquivo()`: faz o caminho inverso, carregando a mesma chave e usando `f.decrypt()` para restaurar o conteúdo original.

## ▶️ Fluxo de execução
No bloco principal, o programa verifica se chave.key existe e, se não existir, gera uma nova chave. Em seguida, exibe um menu com duas opções: a opção 1 executa a criptografia, a opção 2 executa a descriptografia, e qualquer outra entrada é rejeitada como inválida.

## 🔎 Observações de segurança
- A chave fica armazenada em texto puro junto aos dados. Em um ataque real, ela ficaria sob controle do atacante.
- Gerar uma nova chave após a criptografia torna os arquivos anteriores irrecuperáveis.
- O arquivo original é sobrescrito sem backup.

Esses pontos reforçam a importância de backups offline e de monitoramento de arquivos em massa, detalhados em `defesa.md`.

## 📌 Resumo
O programa demonstra a criptografia simétrica: a mesma chave secreta criptografa e descriptografa os dados.
