# DIT Ingest — instaladores

Instaladores do **DIT Ingest** (ingest verificado, logagem, proxies e trava de cartão para DIT/logger de set).
Este repositório contém só os instaladores das versões e o arquivo `update.json` que o app usa para avisar
quando há uma versão nova. O código-fonte não está aqui.

- Baixe a versão em **[Releases](../../releases)**.
- O `update.json` é assinado digitalmente, e o app confere a assinatura e o SHA-256 do instalador antes de abrir.

## Instalação no macOS (versões beta)

1. Abra o `.dmg` e arraste o **DIT Ingest** para **Aplicativos**.
2. Na primeira abertura, o macOS pode bloquear. Vá em **Ajustes do Sistema › Privacidade e Segurança** e clique
   em **Abrir Mesmo Assim**.
3. Em **Privacidade e Segurança › Acesso Total ao Disco**, adicione o DIT Ingest (necessário para ler cartões).
   A cada versão nova, remova e adicione de novo.
