# ⚖️ ARA 5598 · Guia · Direito à Água

[![CI](https://github.com/allyxzs/ara5598/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5598/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5598/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5598/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5598/)

## Sobre
Agent local-first e trilíngue para **Direito à Água** no papel de **Guia**. Registre momentos e monte a retrospectiva.

- ⚖️ Mapa de direito à água
- ⚖️ Diário de direito à água
- ⚖️ Perguntas sobre direito à água
- ⚖️ Próximos passos em direito à água

## Print
![ARA 5598 screenshot](docs/screenshot.png)

## Demonstração
![ARA 5598 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador.

## Privacidade e limites
Tudo roda localmente: os dados ficam no seu navegador (localStorage), sem contas e sem rastreamento. Ferramenta educativa: orientações gerais, sem substituir órgãos oficiais e profissionais.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara5598.cr` with specs in `spec/ara5598_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
