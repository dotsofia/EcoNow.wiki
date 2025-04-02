| Nome      | UC – 01: Realizar Cadastro |
| --------- | ------------------------- |
| Descrição | Realizar Cadastro Usuário |
| Ator | Consumidor |
| Pré-condição | - |
| Pós-condição | Armazenar dados cadastrados do consumidor, possibilitando o acesso ao aplicativo |
| Fluxo principal | 1. O consumidor solicita o cadastro no aplicativo <br> 2. O Sistema requisita os dados do consumidor (Nome, e-mail, contato, CPF e senha) <br> 3. O consumidor insere as informações requisitadas <br> 4. O Sistema valida e armazena os dados do consumidor. |
| Fluxo alternativo | 1. O consumidor informa os dados a partir da conta Google <br> 2. Retorna ao passo 4 do Fluxo Principal |

| Nome | UC – 01: Realizar Cadastro |
| --------- | ------------------------- |
| Descrição | Realizar Cadastro Empresa |
| Ator | Empresa |
| Pré-condição | - |
| Pós-condição | Armazenar os dados cadastrados da empresa, enviando seus dados
para análise |
| Fluxo principal | 1. A Empresa solicita o cadastro no aplicativo <br> 2. O Sistema requisita os dados da empresa (Nome, e-mail, contato, CNPJ/CPF, senha e descrição sobre a empresa) <br> 3. A empresa insere as informações requisitadas <br> 4. O Sistema armazena e envia os dados da empresa para análise <br> 5. Após a validação do cadastro, o sistema envia uma notificação informando a aprovação. |
| Fluxo alternativo | - |

| Nome | UC- 02: Logar |
| --------- | ------------------------- |
| Descrição | Login Consumidor e Empresa |
| Ator | Empresa e Consumidor |
| Pré-condição | Estar cadastrado |
| Pós-condição | Utilizar as funções fornecidas pelo aplicativo |
| Fluxo principal | 1. O Consumidor /Empresa acessa a página de login do aplicativo <br> 2. O Sistema informa as opções de acesso <br> 3. O Consumidor /Empresa informa o e-mail e a senha <br> 4. O Sistema verifica as credenciais apresentadas e concede o acesso. |
| Fluxo alternativo | 1. O Consumidor /Empresa não possuem login na plataforma <br> 2. Consumidor /Empresa é redirecionado a página de cadastro (Extensão para o caso de uso UC-01 Realizar Cadastro) |

| Nome | |
| --------- | ------------------------- |
| Descrição | |
| Ator | |
| Pré-condição |  |
| Pós-condição |  |
| Fluxo principal |  |
| Fluxo alternativo |  |