# Notebooks versionados no Azure Databricks

Análise de avaliação de fornecedores em um notebook do Azure Databricks, criada com apoio de IA e versionada com Git: commit, branch e pull request.

Todos os dados são fictícios.

## Objetivo

Praticar o ciclo completo de um notebook: criar o ambiente, importar os dados, gerar o código com IA, revisar o resultado e guardar cada versão em um repositório.

## Arquitetura

```mermaid
flowchart LR
    A["CSV<br/>avaliacao_fornecedores"] --> B["Volume<br/>Unity Catalog"]
    B --> C[("Tabela<br/>avaliacao_fornecedores")]
    C <--> D["Cluster<br/>nó único"]
    E["Notebook<br/>analise_fornecedores"] --> D
    F["Assistente de IA"] -.sugere código.-> E
    E -->|commit e push| G["GitHub"]
    G -->|pull| E
```

## Estrutura do repositório

| Arquivo | Conteúdo |
| --- | --- |
| `analise_fornecedores.ipynb` | Notebook com a importação e as três análises |
| `dados/avaliacao_fornecedores.csv` | Base fictícia com 12 fornecedores |
| `prints/` | Evidências de cada etapa |

## Passo a passo

### 1. Workspace e cluster

Criei o workspace no plano Premium e um cluster pequeno, para controlar o custo: nó único, sem Photon e com desligamento após 15 minutos sem uso.

![Workspace criado](prints/02-workspace.png)

![Cluster em execução](prints/03-cluster.png)

### 2. Importação dos dados

Enviei o CSV para um volume e criei a tabela por código, no próprio notebook.

![Arquivo no volume](prints/04-volume.png)

![Tabela criada](prints/06-tabela.png)

### 3. Análises com apoio de IA

Descrevi cada análise em português para o assistente do Databricks, revisei o código sugerido e conferi os resultados com um cálculo feito à parte.

**Filtro: fornecedores com nota menor que 7**

![Pedido à IA para o filtro](prints/07-ia-filtro.png)

![Resultado do filtro](prints/08-resultado-filtro.png)

**Resumo por categoria**

![Pedido à IA para o resumo](prints/09-ia-resumo.png)

![Resultado do resumo](prints/10-resultado-resumo.png)

**Gráfico de notas**

![Gráfico de notas por fornecedor](prints/11-grafico.png)

### 4. Versionamento com Git

Conectei o Databricks ao GitHub por uma pasta Git e enviei a primeira versão do notebook.

![Commit pelo Databricks](prints/13-commit-databricks.png)

![Notebook no GitHub](prints/14-commit-github.png)

Depois, criei a branch `ajusta-legenda-grafico`, corrigi uma legenda criada pela IA e abri um pull request para incorporar a mudança à `main`.

![Linha alterada](prints/15-diferenca.png)

![Pull request](prints/16-pull-request.png)

## O que os dados mostraram

| Categoria | Nota média | Atraso médio (dias) | Valor dos contratos |
| --- | --- | --- | --- |
| Limpeza | 6,30 | 6,0 | 78.000 |
| Equipamentos | 6,95 | 6,0 | 550.000 |
| Transporte | 7,70 | 2,0 | 230.000 |
| Segurança | 7,70 | 3,5 | 162.000 |
| Manutenção | 7,75 | 2,5 | 163.000 |
| Tecnologia | 7,95 | 1,5 | 325.000 |

- Cinco dos 12 fornecedores têm nota abaixo de 7 e concentram cerca de 41% do valor contratado.
- O fornecedor com a pior nota (4,8) é também o de maior contrato (310.000) e o de maior atraso (12 dias).
- A média pode esconder problemas: Equipamentos tem nota 6,95, mas reúne um dos melhores fornecedores (9,1) e o pior (4,8).

## Problemas e soluções

| Problema | Causa | Solução |
| --- | --- | --- |
| O workspace não foi criado | A avaliação de 14 dias não é aceita em assinaturas Azure for Students | Recriei no plano Premium, com um cluster pequeno |
| A importação pela interface travou | O SQL Warehouse padrão não iniciou | Usei um volume e criei a tabela pelo notebook |
| O Azure DevOps não permitiu criar a organização | A assinatura de estudante não foi aceita para a cobrança | Usei o GitHub, que também se integra às pastas Git do Databricks |
| O envio ao GitHub falhou | O aplicativo do Databricks estava autorizado, mas não instalado no repositório | Instalei o aplicativo somente neste repositório |

![Erro na avaliação gratuita](prints/01-erro-avaliacao.png)

![SQL Warehouse com falha](prints/05-sql-warehouse.png)

![Bloqueio no Azure DevOps](prints/12-azure-devops.png)

## Insights

- **Conferir a IA vai além dos números.** Os cálculos estavam certos, mas ela escreveu "Nota mínima (7)" no gráfico, uma regra que ninguém definiu. Corrigi para "Linha de referência".
- **O código da IA pode funcionar e ainda ter riscos.** Ela importou `round` e `sum` diretamente, o que substitui as funções de mesmo nome do Python. Usar `from pyspark.sql import functions as F` evita o conflito.
- **Um bom pedido faz diferença.** Informar a tabela, as colunas, a ordenação e o idioma dos comentários gerou um código correto já na primeira tentativa.
- **O Git guarda o porquê, não só o quê.** O pull request registra a linha alterada e o motivo da mudança.

## CI/CD: como seria a próxima etapa

Não executei uma esteira de CI/CD neste projeto. Com este repositório, ela poderia funcionar assim:

1. Um pull request aciona testes automáticos, como verificar se a tabela tem notas entre 0 e 10.
2. Outra pessoa revisa e aprova a mudança.
3. O merge na `main` publica o notebook no ambiente de produção.
4. Um job executa o notebook no horário definido.

## Possibilidades

- Agendar o notebook para atualizar os indicadores automaticamente
- Criar um painel com nota, atraso e valor por categoria
- Combinar nota, atraso e valor em um índice de prioridade
- Usar o mesmo modelo de notebook para outras bases de fornecedores
