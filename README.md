# Dev Apps Hub

Distribuição dos apps portáteis de Eduardo Hernandorena. Este repositório não tem código: guarda o catálogo, os ícones e as releases que o **Dev Apps Hub** (app desktop) lê para instalar e atualizar os apps.

## Como usar

1. Baixe o Dev Apps Hub na [release mais recente](https://github.com/eduardobhernandorena/dev-apps-hub/releases?q=dev-apps-hub-v) (`dev-apps-hub-v<versão>`).
2. Descompacte e rode `DevAppsHub.cmd`.
3. Instale e abra os apps pela tela do Hub.

Requisitos: Windows 10 ou superior. Nenhum app precisa de Node, WSL ou AWS CLI instalados.

## Apps

| App | O que faz |
|---|---|
| Hub S3 | Buscar e baixar arquivos do S3 em lote, com login SSO. Somente leitura. |
| LocalStack Explorer | Navegar, enviar, baixar e excluir arquivos nos buckets do LocalStack. |
| KubeView | Dashboard desktop para Kubernetes a partir do kubeconfig. Somente leitura. |
| Snyk Insights | Relatórios e painéis dos resultados do Snyk, rodando localmente. |

## Como as releases chegam aqui

O pipeline de cada app publica `<id>-v<versão>` com o zip e o `<zip>.sha256`. O Hub escolhe a maior versão de cada app e confere o SHA-256 antes de instalar.

A action `.github/actions/publish` (usada pelos pipelines) também grava `latest/<id>.json`, o manifesto com a versão atual, o link do zip e o SHA-256. O Hub lê o catálogo e os manifestos por `raw.githubusercontent.com`, sem usar a API do GitHub, cujo limite de 60 consultas por hora por IP se esgota em redes corporativas.

O `catalog.json` lista os apps, o lançador de cada um (`launch`) e os dados que passam de uma versão para a outra numa atualização (`preserve`). Mudanças no catálogo entram por pull request.
