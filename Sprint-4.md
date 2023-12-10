# Planeamento Inicial do Projeto

## Arquitetura Técnica
A arquitetura técnica do sistema proposto é composta pelos seguintes componentes:

Servidor: Ubuntu, configuração fácil.  
SGBD: PostgreSQL, uma base de dados relacional open source conhecido por sua eficiência e alta customização.  
API backend: Golang, uma linguagem de programação compilada rápida, eficiente e de alta performance.  
Servidor web/proxy: nGinx, um servidor web e proxy HTTP de alto desempenho e fácil configuração.  
Frontend website: Angular, um framework JavaScript de código aberto para desenvolvimento de aplicações web.  
Aplicação: Kotlin Multiplatform, um framework que permite a criação de aplicações para Android e iOS usando o mesmo código, com performance nativa. 
Monitorização de Uptime: Uptime Kuma, gratuito, sem restrições e com alta costumização.  

## Gráfico da Arquitetura

![Arquitetura](https://github.com/danielalexis/repo_26432/assets/23124576/da65378e-f0c7-4a82-ba0d-267989651afe)


## Casos de Uso

Em baixo estão representados os casos de uso deste projeto. Estes estão organizados por MoSCoW, o qual server para ordenar níveis de prioridade quando toca às funcionalidades do projeto. Estes casos de uso servem de forma a ajudar o desenvolvimento do projeto, pois informam os funcionarios sobre as funcionalidades esperadas e quão importantes cada uma delas é para o funcionamento do software. A partir disto, é possível atribuir mais tempo para as de maior prioridade, enquanto as de mais baixa prioridade podem nem sequer se tornar do projeto no caso da ocorrência de algum imprevisto.

### Casos de Uso do Cliente

| Caso de Uso  | Descrição               | Prioridade MoSCoW |
|--------------|-------------------------|-------------------|
| UC1.1        | Autenticação            | Must              |
| UC1.2        | Fazer requisição        | Must              |
| UC1.3        | Cancelar requisição     | Must              |
| UC1.5        | Realizar pagamento      | Must              |
| UC1.4        | Modificar requisição    | Should            |
| UC1.6        | Consultar requisição    | Should            |


### Casos de Uso do Proprietário

| Caso de Uso | Descrição                  | Prioridade MoSCoW |
|--------------|---------------------------|-------------------|
| UC2.1        | Autenticação              | Must              |
| UC2.2        | Analisar requisições      | Must              |
| UC2.3        | Verificar disponibilidade | Must              |
| UC2.4        | Gerenciar o check-in      | Must              |
| UC2.5        | Gerenciar o check-out     | Must              |
| UC2.6        | Receber pagamento         | Must              |


### Casos de Uso de Manutenção

| Caso de Uso  | Descrição                                       | Prioridade MoSCoW |
|--------------|-------------------------------------------------|-------------------|
| UC3.1        | Autenticação                                    | Must              |
| UC3.2        | Receber solicitações de manutenção              | Must              |
| UC3.3        | Atender solicitações de manutenção              | Must              |
| UC3.4        | Registrar atividades de manutenção              | Must              |
| UC3.5        | Receber solicitações de serviços de excelência  | Must              |
| UC3.6        | Programar e executar serviços de excelência     | Must              |
| UC3.7        | Receber pagamento                               | Must              |


## Roadmap
O roadmap está disponível no [repositorio](https://github.com/danielalexis) na aba "Projects" onde poderá selecionar o [projeto](https://github.com/users/danielalexis/projects/4) e em seguida a vista ["Roadmap"](https://github.com/users/danielalexis/projects/4/views/3).

## Diagrama de Classes
![Diagrama de Classe 1](https://github.com/danielalexis/repo_26432/assets/23124576/c1b300dd-4cb2-4764-a89f-93818b198441)
