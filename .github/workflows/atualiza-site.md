---
on:
  workflow_dispatch:
permissions:
  contents: read
engine: copilot
network:
  allowed:
    - defaults
    - github.blog
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[site] "
    allowed-files:
      - "site/**"
---

# Atualizar o site GitHub Info da Mona

## Objetivo


Atualizar o site GitHub Info da Mona com informações recentes e relevantes.

## Instruções

1. Leia todas as anotações disponíveis em `notes/`.
2. Consulte o Blog do GitHub: https://github.blog.
3. Consulte o Changelog: https://github.blog/changelog.
4. Identifique novidades relevantes considerando as informações já existentes no site.
5. Atualize somente os arquivos necessários dentro de `site/`.
6. Não invente informações nem altere fatos sem fontes verificáveis.

## Entrega

Crie um pull request contendo:

- Resumo das alterações.
- Justificativa para cada atualização.
- Links das fontes consultadas.
- Explicação de como as alterações melhoram o site.

Não faça merge do pull request.
Todas as alterações devem passar por revisão humana.
