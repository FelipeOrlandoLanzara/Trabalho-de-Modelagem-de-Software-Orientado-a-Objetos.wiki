### UC-01 Cadastrar-se
| Identificação | UC-01 Cadastrar-se |
|--|--|
| Função | Criar um cadastro do cliente na loja |
| Atores | Cliente, Sistema de cadastro alternativo (Google, Apple) |
| Pré-condição | Estar na página de login |
| Pós-condição | E-mail de confirmação enviado ao cliente |
| Fluxo Principal | 1- O cliente seleciona a opção "Crie sua conta" na página de login.<br>2- O sistema retorna um formulário ao cliente, solicitando o preenchimento de seus dados pessoais, e-mail e senha.<br>3- O cliente preenche o formulário com os dados solicitados e confirma o cadastro.<br>4- O sistema recebe os dados de cadastro, exibe mensagem de confirmação e redireciona o cliente para a página de login. |
| Fluxo Alternativo | 1- O cliente seleciona a opção "Crie sua conta" na página de login.<br>2- O sistema retorna um formulário ao cliente, solicitando o preenchimento de seus dados pessoais, e-mail e senha.<br>3- O cliente, ao invés de preencher o formulário, seleciona a opção de cadastrar-se com um serviço de terceiros (Google ou Apple).<br>4- O sistema recebe os dados de cadastro do sistema de terceiros, exibe mensagem de confirmação e redireciona o cliente para a página inicial (já logado). |
| Fluxo de Exceção | A partir do passo 3 do fluxo principal:<br>4- Caso o sistema identifique que os dados inseridos são inválidos (formato do CPF incorreto ou senhas discrepantes), exibe mensagem de erro.<br>5- Retorna ao passo 2 do fluxo principal. |

### UC-02 Login no Sistema
| Identificação | UC-02 Cadastrar-se |
|--|--|
| Função | Criar um cadastro do cliente na loja |
| Atores | Cliente, Sistema de cadastro alternativo (Google, Apple) |
| Pré-condição | Estar na página de login |
| Pós-condição | E-mail de confirmação enviado ao cliente |
| Fluxo Principal | 1- O cliente seleciona a opção "Crie sua conta" na página de login.<br>2- O sistema retorna um formulário ao cliente, solicitando o preenchimento de seus dados pessoais, e-mail e senha.<br>3- O cliente preenche o formulário com os dados solicitados e confirma o cadastro.<br>4- O sistema recebe os dados de cadastro, exibe mensagem de confirmação e redireciona o cliente para a página de login. |
| Fluxo Alternativo | 1- O cliente seleciona a opção "Crie sua conta" na página de login.<br>2- O sistema retorna um formulário ao cliente, solicitando o preenchimento de seus dados pessoais, e-mail e senha.<br>3- O cliente, ao invés de preencher o formulário, seleciona a opção de cadastrar-se com um serviço de terceiros (Google ou Apple).<br>4- O sistema recebe os dados de cadastro do sistema de terceiros, exibe mensagem de confirmação e redireciona o cliente para a página inicial (já logado). |
| Fluxo de Exceção | A partir do passo 3 do fluxo principal:<br>4- Caso o sistema identifique que os dados inseridos são inválidos (formato do CPF incorreto ou senhas discrepantes), exibe mensagem de erro.<br>5- Retorna ao passo 2 do fluxo principal. |