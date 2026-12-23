<p align="center">
  <img src="icons/dev-apps-hub.svg" width="96" alt="Dev Apps Hub">
</p>

<h1 align="center">Dev Apps Hub</h1>

<p align="center">Instale, atualize e abra apps portáteis para desenvolvedores, sem instalar nada no Windows.</p>

![Tela principal do Dev Apps Hub](docs/hub-tela-principal.png)

## Apps

| | App | O que faz |
|---|---|---|
| <img src="icons/s3-hub.svg" width="40"> | **Hub S3** | Buscar e baixar arquivos do S3 em lote, com login SSO. Somente leitura. |
| <img src="icons/localstack-ui.svg" width="40"> | **LocalStack Explorer** | Navegar, enviar, baixar e excluir arquivos nos buckets do LocalStack. |
| <img src="icons/kubeview.svg" width="40"> | **KubeView** | Dashboard desktop para Kubernetes a partir do kubeconfig. Somente leitura. |
| <img src="icons/snyk-report-dash.svg" width="40"> | **Snyk Insights** | Relatórios e painéis dos resultados do Snyk, rodando localmente. |

## Como usar

1. Baixe o Dev Apps Hub na [release mais recente](https://github.com/eduardobhernandorena/dev-apps-hub/releases?q=dev-apps-hub-v) (`dev-apps-hub-v<versão>`).
2. Descompacte numa pasta fixa (ex.: `C:\Apps`) e rode `DevAppsHub\DevAppsHub.cmd`.
3. Clique em **Instalar** e depois em **Abrir** em cada app.

Requisitos: Windows 10 ou superior. Nenhum app precisa de Node, WSL ou AWS CLI instalados, e o Hub não pede login no GitHub.

## O que o Hub faz

![Menu de ações de um app](docs/hub-menu-do-app.png)

- **Atualizações:** mostra a versão instalada e a mais recente de cada app; **Atualizar para vX** baixa a nova versão e mantém os dados do app (índices, configurações, banco local).
- **Integridade:** confere o SHA-256 de cada download antes de instalar.
- **Versão anterior:** guarda a versão anterior para voltar com um clique.
- **Atalhos:** cria atalho na área de trabalho com o ícone do app, que acompanha as atualizações.
- **Offline:** sem internet, mostra a última lista salva e continua abrindo os apps instalados.
- **Sem janela de console:** os apps abrem sem o prompt do `cmd`. Os apps web (LocalStack Explorer e Snyk Insights) sobem o servidor em segundo plano e abrem numa janela própria, com tela de carregamento até o servidor responder; fechar a janela encerra o servidor.

![Tela de carregamento de um app web](docs/app-web-carregando.png)

Tudo fica dentro da pasta do Hub: `DevAppsHub\apps\` (apps) e `DevAppsHub\data\` (estado). Para atualizar o próprio Hub, descompacte o zip novo por cima da mesma pasta.

## Como as releases chegam aqui

O pipeline de cada app usa a action [`.github/actions/publish`](.github/actions/publish/action.yml), que publica a release `<id>-v<versão>` (zip + `.sha256`) e grava `latest/<id>.json`, o manifesto com a versão atual, o link do zip e o SHA-256.

O Hub lê o [`catalog.json`](catalog.json) e os manifestos por `raw.githubusercontent.com`, sem usar a API do GitHub, cujo limite de 60 consultas por hora por IP se esgota em redes corporativas. O catálogo lista os apps, o lançador de cada um (`launch`) e os dados que passam de uma versão para a outra (`preserve`). Mudanças no catálogo entram por pull request.
