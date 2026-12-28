# TaySon PS4 Payload Generator

Aplicativo Android que gera um payload ELF a partir de um link de PKG e o
envia para o PS4, para instalação remota via GoldHEN.

## Como funciona

1. Você cola o link do PKG no aplicativo
2. O app valida o link e identifica o pacote (Content ID, título, tamanho)
3. O app gera o ELF a partir do template embutido
4. O ELF é enviado ao PS4 pelo BinLoader do GoldHEN (porta 9090)
5. O PS4 baixa e instala o pacote

O GoldHEN não vem embutido: é preciso ter o GoldHEN carregado no console,
com o BinLoader ativo, e o celular e o PS4 na mesma rede local.

## Estado do projeto

- **3.4.3** é a linha estável de referência
- Correções da **3.4.4** (histórico e identificação de pacotes) já estão na
  branch principal, aguardando teste em aparelho antes de virar release
- Linhas experimentais (transporte, diagnósticos, compatibilidade GoldHEN)
  vivem em pull requests separados e não são releases

## Aviso

Projeto pessoal de homebrew. Use por sua conta e risco, apenas com arquivos
que você tem o direito de instalar no seu console. Confira sempre a
compatibilidade com o seu firmware.

## Licença

MIT
