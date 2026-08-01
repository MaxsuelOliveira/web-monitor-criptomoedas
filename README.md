# Crypto Pulse

![Status](https://img.shields.io/badge/status-publicavel-brightgreen)
![Stack](https://img.shields.io/badge/stack-Web%20PWA-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## Descricao

Painel estatico para acompanhar criptomoedas, filtrar ativos, marcar favoritos e criar alertas locais de preco.

## Demonstracao Visual

| Desktop | Mobile |
| --- | --- |
| ![Captura desktop](docs/screenshots/desktop.png) | ![Captura mobile](docs/screenshots/mobile.png) |

## Funcionalidades

- Cotacoes em USD e conversao USD/BRL
- Filtros por busca, alta, queda, favoritos e alertas
- Favoritos e alertas persistidos em localStorage
- Notificacoes locais no navegador
- Mini graficos SVG para historico recente
- Manifest e Service Worker

## Tecnologias

- HTML5
- CSS3
- JavaScript Modules
- Service Worker
- CoinGecko API
- AwesomeAPI

## Estrutura

- `.gitignore`
- `LICENSE`
- `README.md`
- `assets/`
- `docs/`
- `index.html`
- `manifest.webmanifest`
- `src/`
- `sw.js`

## Requisitos

- Navegador moderno
- Servidor HTTP local para Service Worker
- Conexao com a internet

## Instalacao

- Nao ha dependencias para instalar.

## Variaveis de Ambiente

- Nao utiliza variaveis de ambiente.

## Comandos Disponiveis

| Acao | Comando |
| --- | --- |
| Executar | `python -m http.server 4173` |

## Execucao

Acesse http://127.0.0.1:4173/ apos iniciar um servidor estatico na pasta do projeto.

## Build

Nao possui etapa de build.

## Observacoes

- Alertas sao locais e funcionam enquanto a pagina estiver aberta ou conforme suporte do navegador.

## Autor

Maxsuel Oliveira

## Licenca

Este projeto esta licenciado sob a licenca MIT.
