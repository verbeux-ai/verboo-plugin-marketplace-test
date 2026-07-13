# Verboo Marketplace Test Plugin

Plugin seguro de demonstração para validar a publicação, a moderação e a instalação pela marketplace do Verboo Code.

## O que ele inclui

- Um manifesto em `.claude-plugin/plugin.json`, compatível com o runtime atual do Verboo Code.
- O comando `marketplace-smoke-test`, que apenas confirma que o plugin foi carregado.

## Publicação na marketplace

1. Crie uma GitHub App para a marketplace com acesso de leitura a **Contents** e **Metadata**.
2. Conecte a instalação da GitHub App no Portal do autor do Verboo Code.
3. Escolha este repositório e a release `v0.1.0`.
4. Envie a release para avaliação.

Cada publicação é fixada no commit da release aprovado pela moderação.
