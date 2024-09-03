## Tabela de Rastreabilidade de Requisitos x Casos de Uso
| Requisito(s)  | Caso(s) de Uso | Explicação do(s) Caso(s) de Uso |
| ------------- | ------------- | ------------- |
| RF01 | UC-01: Cadastro | Criar um cadastro do cliente na loja |
| RF02, RF03 e RF45 | UC-02: Login |
| RF04 | UC-03: Liberação de cadastro |
| RF05 | UC-04: Recuperação de senha |
| RF06 | UC-05: Alteração de senha |
| RF07 | UC-06: Modificação de cadastro |
| RF08, RF12, RF14 e RF16 | UC-07: Envio de ordem de compra (OC) |
| RF09 e RF10 | UC-08: Edição da ordem de compra (OC) |
| RF11, RF13 e RF15 | UC-09: Consulta do histórico de ordem de compra (OC) |
| RF17, RF21, RF23 e RF25 | UC-10: Envio de ordem de venda (OV) |
| RF18 e RF19 | UC-11: Edição de ordem de venda (OV) |
| RF20, RF22, RF24 | UC-12: Consulta do histórico de ordem de venda (OV) |
| RF26 | UC-13: Visualização da carteira de ações |
| RF27 | UC-14: Realização de ordem de compra (OC) ou de ordem de venda (OV) pela carteira |
| RF28 e RF29 | UC-15: Agrupamento e criação de grupos de ações |
| RF30 e RF32 | UC-16: Compra de ação fracionada/lote |
| RF31 e RF32 | UC-17: Venda de ação fracionada/lote |
| RF33 | UC-18: Histórico do extrato de ações |
| RF34 e RF35 | UC-19: Visualização e personalização da cotação de ações |
| RF36 | UC-20: Negociação de ações de maneira rápida |
| RF37 e RF38 | UC-21: Exibição de maiores baixas e altas do mercado |
| RF39 | UC-22: Sugestões de compra e venda personalizada |
| RF40 | UC-23: Configuração de alertas de cotação |
| RF41 e RF42 | UC-24: Guia para iniciantes |
| RF43 e RF44 | UC-25: Apresentação de gráficos |
| RF46 | UC-26: Exibição de data e hora |

## Explicação do porquê das junções de requisitos funcionais em cada caso de uso
| Caso(s) de Uso  | Explicação |
| ------------- | ------------- |
| UC-01: Cadastro | - |
| UC-02: Login | No login (RF02), errar a senha várias vezes pode bloquear a conta (RF03), gerando um fluxo de exceção. O RF45 também prevê que, ao bloquear a conta, um e-mail seja enviado ao usuário, configurando-se como outro fluxo de exceção. |
| UC-03: Liberação de cadastro | - |
| UC-04: Recuperação de senha | - |
| UC-05: Alteração de senha | - |
| UC-06: Modificação de Cadastro | - |
| UC-07: Envio de ordem de compra (OC) |  |
| UC-08: Edição da ordem de compra (OC) |  |
| UC-09: Consulta do histórico de ordem de compra (OC) |  |
| UC-10: Envio de ordem de venda (OV) |  |
| UC-11: Edição de ordem de venda (OV) |  |
| UC-12: Consulta do histórico de ordem de venda (OV) |  |
| UC-13: Visualização da carteira de ações | - |
| UC-14: Realização de ordem de compra (OC) ou de ordem de venda (OV) pela carteira | - |
| UC-15: Agrupamento e criação de grupos de ações |  |
| UC-16: Compra de ação fracionada/lote |  |
| UC-17: Venda de ação fracionada/lote |  |
| UC-18: Histórico do extrato de ações | - |
| UC-19: Visualização e personalização da cotação de ações |  |
| UC-20: Negociação de ações de maneira rápida | - |
| UC-21: Exibição de maiores baixas e altas do mercado |  |
| UC-22: Sugestões de compra e venda personalizada | - |
| UC-23: Configuração de alertas de cotação | - |
| UC-24: Guia para iniciantes |  |
| UC-25: Apresentação de gráficos |  |
| UC-26: Exibição de data e hora | - |
