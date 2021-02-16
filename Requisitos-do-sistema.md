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

| Identificador              | RF9                                                                                |
|----------------------------|------------------------------------------------------------------------------------|
| Versão                     | 1                                                                                  |
| Data da última atualização | 11/11                                                                              |
| Nome                       | Reservar veículos.                                                                 |
| Descrição                  | O sistema deve permitir a reserva de veículos de qualquer filial de forma on-line. |
| Regras de negócio          |                                                                                    |
| RN1                        | O sistema deve alterar o status do veículo para reservado.                         |