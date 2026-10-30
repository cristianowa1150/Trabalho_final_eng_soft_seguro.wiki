name: Sincronizar Wiki com a pasta docs

on:
  push:
    branches:
      - main
    paths:
      - 'docs/**'
      - 'README.md'
  workflow_dispatch: # permite disparar manualmente se quiser

permissions:
  contents: write

jobs:
  sync-wiki:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout do Repositório
        uses: actions/checkout@v4

      - name: Sincronizar docs/ com a Wiki
        uses: Decathlon/wiki-page-sync-action@v1.3.0
        with:
          source: docs
          wiki_repo: https://github.com/cristianowa1150/Trabalho_final_eng_soft_seguro.wiki.git
          commit_message: "docs(wiki): sincronização automática a partir de docs/"
          token: ${{ secrets.GITHUB_TOKEN }}
