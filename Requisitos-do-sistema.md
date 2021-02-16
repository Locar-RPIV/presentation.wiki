## Requisitos funcionais
| Identificador              | RF1                                                                                    |
|----------------------------|----------------------------------------------------------------------------------------|
| Versão                     | 2.0                                                                                    |
| Data da última atualização | 11/02                                                                                  |
| Nome                       | Devolver veículo locado em outra unidade da locadora.                                  |
| Descrição                  | O sistema deve permitir a devolução de um veículo locado em outra unidade da locadora. |
| Regras de negócio          |                                                                                        |
| RN1                        | Uma taxa extra de deslocamento deve ser cobrada.                                       |
| RN2                        | O sistema deve controlar a filial de entrega do veículo.                               |
| RN3                        | O sistema deve adicionar pontos de fidelidade ao cadastro do cliente.                  |
| RN4                        | O sistema deve alterar o status do veículo para disponível.                            |

| Identificador              | RF2                                                                                                                                         |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                                                                           |
| Data da última atualização | 11/11                                                                                                                                       |
| Nome                       | Checar condições para locação.                                                                                                              |
| Descrição                  | O sistema deve verificar se o locatário é maior de idade, possui CNH e não é procurado pela justiça antes de realizar a locação do veículo. |
| Regras de negócio          |                                                                                                                                             |
| RN1                        | A CNH do locatário deve estar dentro do prazo de validade.                                                                                |

| Identificador              | RF4                                                                                                                                                                |
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Versão                     | 2.0                                                                                                                                                                |
| Data da última atualização | 11/02                                                                                                                                                              |
| Nome                       | Verificar disponibilidade de veículos em cada filial                                                                                                               |
| Descrição                  | O sistema deve verificar a disponibilidade de cada veículo por filial, bem como suas condições, se está locado, disponível, em manutenção, reservado ou inativado. |
| Regras de negócio          |                                                                                                                                                                    |

| Identificador              | RF5                                                                                  |
|----------------------------|--------------------------------------------------------------------------------------|
| Versão                     | 2.0                                                                                  |
| Data da última atualização | 11/02                                                                                |
| Nome                       | Controlar o processo de manutenção dos veículos.                                     |
| Descrição                  | O sistema deve manter o controle do processo de manutenção de cada veículo da frota. |
| Regras de negócio          |                                                                                      |


| Identificador              | RF6                                                                                                                                                               |
|----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                                                                                                 |
| Data da última atualização | 11/11                                                                                                                                                             |
| Nome                       | Controlar o processo de revisão dos veículos.                                                                                                                     |
| Descrição                  | O sistema deve controlar o processo de revisão de cada veículo da frota.                                                                                          |
| Regras de negócio          |                                                                                                                                                                   |
| RN1                        | O processo de revisão deve acontecer sempre que um carro for devolvido, verificando se seu tanque está cheio, sua quilometragem atualizada e ele deve ser lavado. |


| Identificador              | RF7                                                                                |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 11/11                                                                              |
| Nome                       | Controlar sinistros.                                                               |
| Descrição                  | O sistema deve manter o controle dos sinistros de cada veículo da frota.           |
| Regras de negócio          |                                                                                    |
| RN1                        |                                                                                    |

| Identificador              | RF9                                                                                |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 11/11                                                                              |
| Nome                       | Reservar veículos.                                                                 |
| Descrição                  | O sistema deve permitir a reserva de veículos de qualquer filial de forma on-line. |
| Regras de negócio          |                                                                                    |
| RN1                        | O sistema deve alterar o status do veículo para reservado.                         |

| Identificador              | RF10                                                                               |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 11/11                                                                              |
| Nome                       | Programa de fidelidade.                                                            |
| Descrição                  | O sistema deve contar com um programa de fidelidade para os clientes.              |
| Regras de negócio          |                                                                                    |
| RN1                        | O programa deve permitir a transferência de pontos de e para outros programas de fidelidade |

| Identificador              | RF13                                                                               |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 11/11                                                                              |
| Nome                       | Gerenciar compra e venda da frota de veículos.                                     |
| Descrição                  | O sistema deve permitir que haja o gerenciamento do processo de compra e venda dos veículos das diversas filiais, bem como o transporte desses veículos a cada filial. |
| Regras de negócio          |                                                                                    |
| RN1                        |                                                                                    |

| Identificador              | RF14                                                                               |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 2                                                                                  |
| Data da última atualização | 08/02                                                                              |
| Nome                       | Locar um veículo.                                                                  |
| Descrição                  | O sistema deve gerar um contrato contendo todos os dados do locatário e do veículo locado e valores da locação. |
| Regras de negócio          |                                                                                    |
| RN1                        | O sistema deve alterar o status do veículo para locado.                            |

| Identificador              | RF15                                                                               |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 2                                                                                  |
| Data da última atualização | 08/02                                                                              |
| Nome                       | Registrar Cliente Parceiro.                                                        |
| Descrição                  | O sistema deve adicionar um Cliente que queira oferecer seu veículo para aluguel.  |
| Regras de negócio          |                                                                                    |
| RN1                        |                                                                                    |


| Identificador              | RF16                                                                               |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 2                                                                                  |
| Data da última atualização | 11/02                                                                              |
| Nome                       | Registrar veículo do Cliente Parceiro.                                             |
| Descrição                  | O sistema deve adicionar o veículo do Cliente Parceiro a frotas de veículos da locadora com uma descrição detalhada do Cliente Parceiro e das condições do veículo conforme apresentado nos requisitos RF2, RF4, RF5, RF6 e RF7.  |
| Regras de negócio          |                                                                                    |
| RN1                        |                                                                                    |

| Identificador              | RF17                                                                               |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 2                                                                                  |
| Data da última atualização | 11/02                                                                              |
| Nome                       | Notificar o Cliente Parceiro.                                                      |
| Descrição                  | O sistema deve enviar uma notificação ao Cliente Parceiro sobre o aluguel de seu veículo,informando a filial onde o mesmo deve ser entregue. |
| Regras de negócio          |                                                                                    |
| RN1                        |O sistema deve informar ao Cliente Parceiro sobre o local e prazo de entrega do veículo.|

| Identificador              | RF18                                                                               |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 2                                                                                  |
| Data da última atualização | 11/02                                                                              |
| Nome                       | Pagar cliente parceiro.                                                            |
| Descrição                  | O sistema deve calcular o valor do aluguel do veículo tirando a porcentagem da locadora e notificar o Cliente Parceiro sobre as condições para o recebimento.|
| Regras de negócio          |                                                                                    |
| RN1                        |                                                                                    |

| Identificador              | RF19                                                                               |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 2                                                                                  |
| Data da última atualização | 11/02                                                                              |
| Nome                       | Logar                                                                              |
| Descrição                  | O sistema deve solicitar usuário e senha do cliente para acessar a plataforma da locadora.|
| Regras de negócio          |                                                                                    |
| RN1                        |                                                                                    |

| Identificador              | RF20                                                                               |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 2                                                                                  |
| Data da última atualização | 11/02                                                                              |
| Nome                       | Cadastrar                                                                          |
| Descrição                  | O sistema deve solicitar todos os dados do cliente como (nome, CPF, RG, CNH, endereço, estado civil, e-mail, número do telefone e celular) além de criar um usuário e senha para realizar o cadastro.|
| Regras de negócio          |                                                                                    |
| RN1                        |O sistema deve verificar o CPF do Cliente atrás de possíveis irregularidades.       |

## Requisitos não funcionais

| Identificador              | RNF1                                                                               |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 25/11                                                                              |
| Nome                       | Autenticação do usuário                                                            |
| Descrição                  | Para que a integridade do software seja mantida em relação a ataques ou acidentes, apenas usuários cadastrados terão acesso ao sistema.|
| Regras de negócio          |                                                                                    |
| RN1                        |                                                                                    |

| Identificador              | RNF2                                                                               |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 25/11                                                                              |
| Nome                       | Confiabilidade                                                                     |
| Descrição                  | Apenas o administrador do sistema terá acesso às informações sobre todos os usuários.|
| Regras de negócio          |                                                                                    |
| RN1                        |                                                                                    |

| Identificador              | RNF3                                                                               |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 25/11                                                                              |
| Nome                       | Alerta de segurança                                                                |
| Descrição                  | Deve ser gerado um alerta para os desenvolvedores do software, quando o sistema identificar diversas tentativas de acesso sem sucesso, tendo em vista prevenir possíveis ataques e roubos de dados do sistema.|
| Regras de negócio          |                                                                                    |
| RN1                        |                                                                                    |


| Identificador              | RNF4                                                                               |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 25/11                                                                              |
| Nome                       | Captcha                                                                            |
| Descrição                  | Este será utilizado para dizer se o usuário é um ser humano ou não, gerando um Spam que contém textos distorcidos que nenhum programa de computador consegue ler, somente o ser humano, evitando assim a presença de bots.|
| Regras de negócio          |                                                                                    |
| RN1                        |                                                                                    |

| Identificador              | RNF5                                                                               |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 25/11                                                                              |
| Nome                       | Criptografia de senhas                                                             |
| Descrição                  | Para que o software se torne mais seguro, será implementado o mecanismo do tipo hash SHA256, para criptografar as senhas de usuários.|
| Regras de negócio          |                                                                                    |
| RN1                        |                                                                                    |

## Requisitos de confiabilidade

| Identificador              | RC1                                                                                |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 25/11                                                                              |
| Nome                       | Taxa de Ocorrências de Falhas                                                      |
| Descrição                  | Para uma boa usabilidade do sistema é essencial ter uma taxa de ocorrência de falhas, o sistema tem como uma estimativa 5 falhas a cada 1000 processamentos, e sendo as falhas detectadas e arrumadas.|
| Regras de negócio          |                                                                                    |
| RN1                        |                                                                                    |

| Identificador              | RC2                                                                                |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 25/11                                                                              |
| Nome                       | Políticas para Backup                                                              |
| Descrição                  | Os Backups do sistema deverão ocorrer diariamente, a cada dia um backup do sistema para guardar as informações adquiridas no sistema naquele dia, e para não perder nenhuma informação dos veículos e dos aluguéis realizados diariamente.|
| Regras de negócio          |                                                                                    |
| RN1                        |                                                                                    |

## Requisitos de usabilidade

| Identificador              | RU1                                                                                |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 25/11                                                                              |
| Nome                       | Interface simplificada                                                              |
| Descrição                  | A Locadora do LoCar deverá contar com uma interface simplificada, em que os diferentes tipos de usuários e seus respectivos níveis de conhecimento consigam utilizar sem a necessidade de um aprendizado de utilização longo e complexo.|
| Regras de negócio          |                                                                                    |
| RN1                        |                                                                                    |

| Identificador              | RU2                                                                                |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 25/11                                                                              |
| Nome                       | Dispor de ferramentas de usabilidade                                               |
| Descrição                  | A interface do sistema deverá dispor de mecanismos de acessibilidade. No topo da interface, deve haver uma barra que contém as seguintes ferramentas de acessibilidade: aumentar e diminuir tamanho da fonte principal, alterar esquema de cores para alto contraste. A navegação por tabulação também estará disponível.|
| Regras de negócio          |                                                                                    |
| RN1                        |                                                                                    |

| Identificador              | RU3                                                                                |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 25/11                                                                              |
| Nome                       | Seção ajuda para utilização do sistema                                             |
| Descrição                  | A Locadora do LoCar deverá conter uma seção separada com um miniguia de aprendizagem de utilização do sistema e as perguntas frequentes relativas aos processos em que ocorrer maior número de erros de utilização.|
| Regras de negócio          |                                                                                    |

## Requisitos de desempenho

| Identificador              | RD1                                                                                |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 25/11                                                                              |
| Nome                       | Atualização da frota em tempo real                                                 |
| Descrição                  | Qualquer mudança em relação à frota deve ser atualizada em tempo real para todos os usuários.|
| Regras de negócio          |                                                                                    |

| Identificador              | RD2                                                                                |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 25/11                                                                              |
| Nome                       | Tempo limite para processamento da frota quando for necessário o uso               |
| Descrição                  | No momento em que for necessário visualizar a frota para emitir relatórios, agendamento de empréstimos e outras funções da Locadora LoCar, o software não deve ultrapassar o tempo limite de 6 segundos para atualizar e processar a frota.|
| Regras de negócio          |                                                                                    |

| Identificador              | RD3                                                                                |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 25/11                                                                              |
| Nome                       | Tempo de resposta para entrada do usuário.                                         |
| Descrição                  | Qualquer entrada realizada pelo usuário não pode ultrapassar um tempo limite de 4 segundos para receber uma resposta. |
| Regras de negócio          |                                                                                    |

| Identificador              | RD4                                                                                |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 25/11                                                                              |
| Nome                       | Throughput de rede                                                                 |
| Descrição                  | Para que possa haver possibilidade dos usuários desfrutarem das funções do software simultaneamente, o sistema deve processar no mínimo 10 transações por segundo. |
| Regras de negócio          |                                                                                    |