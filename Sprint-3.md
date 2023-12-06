# Modelo de Casos de Uso

## Diagrama de caso de uso de requisição de alojamento e serviços (UC1)
![Diagrama UC1](https://github.com/danielalexis/repo_26432/assets/23124576/462cfe79-f271-4824-b876-152096b393bb)


Descrição de cada caso de uso:
* UC1.1: Autenticação - Para aceder a qualquer recurso no website/app, é necessário ter uma conta e fazer o login.
* UC1.2: Fazer a requisição - Permite ao aluno fazer uma requisição de alojamento.
* UC1.3: Cancelar a requisição - Permite ao aluno cancelar uma requisição existente existente.
* UC1.4: Modificar a requisição - Permite ao aluno modificar uma requsição existente.
* UC1.5: Realizar Pagamento - Permite ao aluno paguar pelas requisições e pedidos de manutenção realizados.
* UC1.6: Consultar a requisição - Permite ao aluno consultar os detalhes da sua requisição existente.

## Diagrama de caso de uso de gestão de requisições (UC2)
![Diagrama UC2](https://github.com/danielalexis/repo_26432/assets/23124576/1b578baa-9b48-41ab-9590-98fe4f087342)



Descrição de cada caso de uso:
* UC2.1: Autenticação - Para aceder a qualquer recurso no website/app, é necessário ter uma conta e fazer o login.
* UC2.2: Analisar requisições - Permite ao proprietário analisar asrequisições antes de tomar ações.
* UC2.3: Verificar Disponibilidade - Permite ao proprietário verificar a disponibilidade de quartos.
* UC2.4: Gerenciar Check-in - Permite ao proprietário registar o check-in de alunos na residência.
* UC2.5: Gerenciar Check-out - Permite ao proprietário registar o check-out de alunos na residência.
* UC2.6: Receber Pagamento - O proprietário recebe o pagamento efetuado pelo aluno.

## Diagrama de caso de uso de manutenção e gestão dos serviços de excelência (UC3)
![Diagrama UC3](https://github.com/danielalexis/repo_26432/assets/23124576/373aa4d9-5221-44ef-90f8-5d4faa6840df)


Descrição de cada caso de uso:
* UC3.1: Autenticação - Para aceder a qualquer recurso no website/app, é necessário ter uma conta e fazer o login.
* UC3.2: Receber Solicitações de Manutenção - Permite ao técnico receber e gerenciar as solicitações de manutenção dos alunos ou do proprietário.
* UC3.3: Atender Solicitações de Manutenção - Permite ao técnico ver detalhes das solicitações de manutenção.
* UC3.4: Registar Atividades de Manutenção - Permite ao técnico registar todas as atividades de manutenção realizadas, incluindo o que foi feito e que materiais foram utilizados.
* UC3.5: Receber Solicitações de Serviços de Excelência - Permite ao técnico receber e gerenciar as solicitações de serviços de excelência dos alunos.
* UC3.6: Programar e Executar Serviços de Excelência - Permite ao técnico programar e executar os serviços de excelência solicitados.
* UC3.7: Receber Pagamento - O técnico recebe o pagamento efetuado pelo aluno.

## Regras de Negócio
* RN.01 - Regras do comportamento dos alunos durante a sua estadia na residência.

* RN.02 - Pagamento da mensalidade deve ser efetuado até ao último dia de cada mês, caso haja atraso no pagamento poderão ser aplicadas taxas de attraso ou multas.

* RN.03 - O acesso ao website, à aplicação e às informações da residência é restrito aos alunos e pessoal autorizado.

* RN.04 - O pagamento da manutenção ao técnico só é efetuado após a realização do trabalho.

* RN.05 - Os alunos podem cancelar as suas requisições sem custos até um determinado prazo antes do check-in, caso estas sejam canceladas após esse prazo custos de cancelamento serão aplicados em função do tempo entre o cancelamento e o check-in. 

## Requisitos Não Funcionais

* RNF.01: O sistema deve ser capaz de responder dentro de 2 segundos, garantindo uma resposta rápida aos usuários. 

* RNF.02: Os dados pessoais e financeiros dos usuários devem ser protegidos e cumprir as regulamentações de privacidade (como o RGPD e PSD2). 

* RNF.03: O serviço deve estar disponível 24 horas por dia, 7 dias por semana. 

* RNF.04: O sistema deve ser intuitivo e de fácil utilização.

* RNF.05: O sistema deve ser capaz de lidar com picos de demanda durante períodos de alta utilização.

## Pressupostos e Restrições 

PR.01 - Haverá um número suficiente de residências disponíveis para aluguar por parte dos proprietários ou parceiros imobiliários.

PR.02 - Não existirão problemas financeiros do lado do aluno, assegurando que este consiga pagar pelo alojamento.
 
PR.03 - Há uma restrição orçamentária que afeta o investimento disponível para o desenvolvimento da plataforma e suporte ao cliente.
 
PR.04 - Haverá uma comunicação eficaz com os proprietários das residências para garantir a precisão das informações nos seus anúncios.