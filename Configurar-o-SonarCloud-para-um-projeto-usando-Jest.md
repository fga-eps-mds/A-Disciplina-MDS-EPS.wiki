# Como configurar o SonarCloud para um projeto usando Jest

## Histórico de Revisão

| Data | Versão | Descrição | Revisor |
|:----:|:------:|:---------:|:-------:|
| 17/11/2021 | 1.0 | Versão Inicial | Henrique Martins de Messias |

## O que será usado

- Github Actions
- Node
- SonarCloud
- Jest

## Passo 1 - Criar arquivo de propriedades do SonarCloud

Na raíz do projeto, crie um arquivo chamado `sonar-project.properties` com o seguinte conteúdo:

```
sonar.organization=fga-eps-mds-1
sonar.projectKey=fga-eps-mds_<nome_do_repositorio>

sonar.sources=./src
sonar.tests=./tests
sonar.language=js
sonar.javascript.lcov.reportPaths=./coverage/lcov.info
```

Os valores de <i>sonar.organization</i> e <i>sonar.projectKey</i> podem ser encontrados ao acessar o SonarCloud e acessar a área de informação do projeto.

Os valores de <i>sonar.sources</i> e <i>sonar.tests</i> podem variar dependendo do seu projeto.

## Passo 2 - Adicionar Secret no repositório

Independentemente da linguagem usada no projeto, é necessário adicionar uma secret chamada **SONAR_TOKEN**.

Para adicionar a secret no repositório:

1. Vá para a página do seu projeto no SonarCloud;
1. Na aba **Administration**, clique em **Analysis Method**;
![Default user](https://i.imgur.com/NFP2gvv.png)
1. Na seção **Supported analysis methods**, logo abaixo de **GitHub Actions**, clique em **Follow the tutorial**;
![Default user](https://i.imgur.com/uVJFj33.png)
1. Copie o código que é mostrado no **campo 2** (o que vem após <i>Value field</i>);
![Default user](https://i.imgur.com/8jFpUcV.png)
1. Vá para a página do seu projeto no GitHub e clique em **Settings**;
1. Clique em **Secrets**;
![Default user](https://i.imgur.com/i4vBpnN.png)
1. Clique em **New repository secret**;
![Default user](https://i.imgur.com/Qpk4nYe.png)
1. Na parte **Name** coloque: SONAR_TOKEN;
![Default user](https://i.imgur.com/7aYQLKa.png)
1. Na parte **Value** cole o código copiado no passo 4;
![Default user](https://i.imgur.com/MfxTw0v.png)
1. Clique em Add secret.
![Default user](https://i.imgur.com/FenbDd1.png)

## Passo 3 - Configurar workflow no GitHub Actions

Crie um arquivo chamado `.github/workflows/<nome_do_arquivo>.yml` com o seguinte conteúdo:

```yml
on:
  push:
    branches:
      - main

name: SonarCloud
jobs:
  sonarcloud:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
      with:
        fetch-depth: 0
    - name: Get main
      run:  git fetch origin main
    - name: Instalar dependencias
      run:  npm install
    - name: Instalar Jest
      run:  npm install -g jest
    - name: Executar testes
      run:  jest --coverage
    - name: SonarCloud Scan
      uses: sonarsource/sonarcloud-github-action@master
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

Obs: o <i>secrets.GITHUB_TOKEN</i> é disponibilizado automaticamente pelo GitHub.

Os passos importantes desse pipeline são **Executar testes** e **SonarCloud Scan**. O seu projeto pode configurar o pipeline de maneiras diferentes, mas certifique-se que esses dois passos estejam presentes.

## Passo 4 - Extrair métricas

É possível extrair as métricas do repositório usando a API REST do SonarCloud. Os parâmetros a seguir podem ser úteis na disciplina:
- **branch** (se você quiser coletar as métricas de uma branch específica)
- **component** (nome do repositório, o mesmo que você colocou na chave <i>sonar.projectKey</i> no arquivo <i>sonar-project.properties</i>)
- **metricKeys** (lista com as métricas que deseja coletar)
- **ps** (tamanho da página, máximo de 500)

É possível extrair as métricas de teste do repositório usando as flags `--outputFile` e `--json` do Jest.

Crie um arquivo chamado `.github/workflows/<nome_do_arquivo>.yml` com o seguinte conteúdo:

```yml
on:
  push:
    tags:
      - "v*"

jobs:
  release:
    runs-on: "ubuntu-latest"
    steps:
      - uses: actions/checkout@v2
        with:
          # Disabling shallow clone is recommended for improving relevancy of reporting
          fetch-depth: 0

      - name: Executar testes
        run:  jest --coverage --outputFile=test.json --json

      - name: Gerar JSON
        run: curl -X GET 'https://sonarcloud.io/api/measures/component_tree?component=fga-eps-mds_<nome_do_repositorio>&metricKeys=files,functions,complexity,comment_lines_density,duplicated_lines_density,coverage,ncloc,security_rating,tests,test_success_density,test_execution_time,reliability_rating&ps=500' > sonar.json
      
      # Aqui fica a critério do grupo como disponibilizar os arquivos
      # em uma release

      # Aqui fica a critério do grupo como enviar os arquivos para o
      # repositório de documentação
```

Com a etapa **Executar testes**, é possível coletar as métricas de *tests* (*numTotalTestSuites* no arquivo gerado pelo Jest) e de *test_execution_time* (é preciso calcular a diferença entre *testResults.endTime* e *testResults.startTime*).

Com a etapa **Gerar JSON**, é possível coletar as outras métricas exigidas pela disciplina.

## Extra - Resolvendo Erro de Automatic Analysis

Caso você receba o seguinte erro:

```
You are running CI analysis while Automatic Analysis is enabled. Please consider disabling one or the other
```

É necessário desabilitar o scan automático do repositório no SonarCloud. Para isso:

1. Vá para a página do seu projeto no SonarCloud;
1. Na aba **Administration**, clique em **Analysis Method**;
1. Na seção **SonarCloud Automatic Analysis**, clique no botão para desabilitar.
