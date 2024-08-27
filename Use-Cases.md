# Casos de Uso

1. Cadastro do Usuário
2. Login no Sistema
3. Bloquear Acesso do Usuário
4. Liberação de Cadastro
5. Recuperar Senha por E-mail
6. Alterar Senha do Usuário
7. Modificação de Cadastro
8. Enviar Ordem de Compra (OC)
9. Cancelar Ordem de Compra (OC)
10. Modificar Ordem de Compra (OC)
11. Consultar Status da Ordem de Compra (OC)
12. Enviar Ordem de Compra (OC) por Quantidade de Ações ou Valor Financeiro
13. Consultar Histórico de Ordem de Compra (OC)
14. Enviar Ordem de Compra (OC) a Mercado
15. Visualizar Ordens de Compra (OC) Relacionadas a Ação Selecionada
16. Enviar Ordem de Compra (OC) com Gatilho
17. Enviar Ordem de Venda (OV)
18. Cancelar Ordem de Venda (OV)
19. Modificar Ordem de Venda (OV)
20. Consultar Status da Ordem de Venda (OV)
21. Enviar Ordem de Venda (OV) por Quantidade de Ações ou Valor Financeiro
22. Consultar Histórico de Ordem de Venda (OV)
23. Enviar Ordem de Venda (OV) a Mercado
24. Visualizar Ordens de Venda (OV) Relacionadas a Ação Selecionada
25. Enviar Ordem de Venda (OV) com Gatilho
26. Visualizar Carteira de Ações
27. Enviar Ordem de Compra/Venda (OC/OV) pela Tela de Carteira do Cliente
28. Agrupar Ações na Carteira
29. Criar Grupos de Ação
30. Comprar Ação Fracionada/Lote Automaticamente
31. Vender Ação Fracionada/Lote Automaticamente
32. Emitir Aviso para Negociação no Mercado Fracionário
33. Visualizar Extrato das Ações
34. Consultar Cotação das Ações em Carteira
35. Personalizar Visualização de Cotações
36. Realizar Negócio Rápido para Ações em Carteira
37. Exibir Maiores Altas e Maiores Baixas
38. Realizar Negócio Rápido para Ações com Maior Alta ou Maior Baixa
39. Receber Sugestões de Compra e Venda Personalizada
40. Configurar Alertas de Cotação por E-mail ou SMS
41. Acessar Guia do Iniciante para Novos Usuários
42. Simular Opção de Negócios (Compra/Venda)
43. Visualizar Gráfico Intraday e Histórico da Ação
44. Visualizar Valor Atual, Abertura, Fechamento Anterior, Máximo e Mínimo
45. Receber Alerta por SMS ou E-mail de Acesso Bloqueado
46. Visualizar Data/Hora do Último Login


# Detalhamento Casos de Uso



| Identificação       | UC01 - Cadastro do Usuário                             |
|---------------------|--------------------------------------------------------|
| Função              | Permitir que um novo usuário se cadastre no sistema.   |
| Atores              | Usuário                                                |
| Pré-condição        | O usuário não deve ter cadastro no sistema.            |
| Pós-condição        | O usuário é cadastrado e pode realizar login.          |
| Fluxo Principal     | 1. O usuário acessa a página de cadastro.              |
|                     | 2. O usuário preenche os dados necessários.            |
|                     | 3. O sistema valida as informações.                   |
|                     | 4. O sistema cadastra o usuário.                       |
|                     | 5. O sistema exibe mensagem de sucesso.                |
| Fluxo Alternativo   | 3a. Se as informações estiverem incompletas ou inválidas, o sistema exibe uma mensagem de erro e solicita correção. |
| Fluxo de Exceção    | 3b. Se o cadastro já existir, o sistema exibe uma mensagem de usuário já cadastrado. |


| Identificação       | UC02 - Login no Sistema                                |
|---------------------|--------------------------------------------------------|
| Função              | Permitir que um usuário autenticado acesse o sistema.  |
| Atores              | Usuário                                                |
| Pré-condição        | O usuário deve estar cadastrado no sistema.            |
| Pós-condição        | O usuário está autenticado no sistema.                 |
| Fluxo Principal     | 1. O usuário acessa a página de login.                 |
|                     | 2. O usuário insere seu nome de usuário e senha.       |
|                     | 3. O sistema valida as credenciais.                    |
|                     | 4. O sistema autentica o usuário.                      |
|                     | 5. O sistema redireciona o usuário para a página inicial.|
| Fluxo Alternativo   | 3a. Se as credenciais estiverem incorretas, o sistema exibe uma mensagem de erro. |
| Fluxo de Exceção    | 3b. Se o usuário exceder o número de tentativas, o sistema bloqueia o acesso. |

| Identificação       | UC03 - Bloquear Acesso do Usuário                       |
|---------------------|---------------------------------------------------------|
| Função              | Bloquear o acesso do usuário após várias tentativas de login sem sucesso. |
| Atores              | Usuário                                                 |
| Pré-condição        | O usuário deve ter inserido credenciais incorretas várias vezes. |
| Pós-condição        | O usuário não pode acessar o sistema até que o bloqueio seja removido. |
| Fluxo Principal     | 1. O usuário insere credenciais incorretas várias vezes.|
|                     | 2. O sistema conta as tentativas de login.              |
|                     | 3. Após exceder o limite, o sistema bloqueia o acesso do usuário. |
| Fluxo Alternativo   | N/A                                                     |
| Fluxo de Exceção    | 3a. O sistema envia uma notificação ao usuário sobre o bloqueio. |

| Identificação       | UC04 - Liberação de Cadastro                             |
|---------------------|----------------------------------------------------------|
| Função              | Validar e liberar o cadastro do usuário após conferência de documentação. |
| Atores              | Usuário, Administrador                                    |
| Pré-condição        | O usuário deve ter enviado os documentos necessários para validação. |
| Pós-condição        | O cadastro do usuário é liberado e ele pode acessar o sistema. |
| Fluxo Principal     | 1. O usuário envia a documentação.                       |
|                     | 2. O administrador revisa os documentos.                 |
|                     | 3. O administrador libera o cadastro.                    |
|                     | 4. O sistema notifica o usuário sobre a liberação.       |
| Fluxo Alternativo   | 2a. Se os documentos estiverem incompletos, o sistema notifica o usuário para reenvio. |
| Fluxo de Exceção    | 3a. Se os documentos forem inválidos, o sistema rejeita o cadastro. |

| Identificação       | UC05 - Recuperar Senha por E-mail                        |
|---------------------|----------------------------------------------------------|
| Função              | Permitir que o usuário recupere sua senha através de um link enviado por e-mail. |
| Atores              | Usuário                                                   |
| Pré-condição        | O usuário deve ter um e-mail registrado no sistema.       |
| Pós-condição        | O usuário redefine sua senha com sucesso.                 |
| Fluxo Principal     | 1. O usuário solicita a recuperação de senha.             |
|                     | 2. O sistema envia um link para o e-mail do usuário.      |
|                     | 3. O usuário clica no link e acessa a página de redefinição de senha. |
|                     | 4. O usuário insere uma nova senha.                       |
|                     | 5. O sistema salva a nova senha.                          |
| Fluxo Alternativo   | 2a. Se o e-mail não for encontrado, o sistema exibe uma mensagem de erro. |
| Fluxo de Exceção    | 4a. Se o link expirar, o sistema notifica o usuário e solicita um novo pedido de recuperação. |

| Identificação       | UC06 - Alterar Senha do Usuário                           |
|---------------------|----------------------------------------------------------|
| Função              | Permitir que o usuário ou suporte altere a senha do usuário. |
| Atores              | Usuário, Suporte                                          |
| Pré-condição        | O usuário deve estar autenticado ou o suporte deve ter permissão para alterar a senha. |
| Pós-condição        | A senha do usuário é alterada com sucesso.                |
| Fluxo Principal     | 1. O usuário ou suporte acessa a opção de alteração de senha. |
|                     | 2. O usuário insere a nova senha e confirma.             |
|                     | 3. O sistema salva a nova senha.                          |
|                     | 4. O sistema notifica o usuário sobre a alteração.        |
| Fluxo Alternativo   | 2a. Se as senhas não coincidirem, o sistema exibe uma mensagem de erro. |
| Fluxo de Exceção    | 2b. Se o suporte alterar a senha, o sistema envia uma notificação ao usuário. |


