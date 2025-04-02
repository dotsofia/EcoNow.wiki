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
| Fluxo alternativo | 1. O Consumidor /Empresa não possuem login na plataforma <br> 2. Consumidor /Empresa é redirecionado a página de cadastro (Extensão para o caso de uso UC-01 Realizar Cadastro) <br> 3. Retornar ao passo 3 do Fluxo Principal |

| Nome | UC – 03: Cadastrar Campanha |
| --------- | ------------------------- |
| Descrição |Cadastro de campanha pela empresa |
| Ator | Empresa |
| Pré-condição | Estar logado |
| Pós-condição | Campanha ativa para adesão dos usuários |
| Fluxo principal | 1. A empresa acessa a aba de criação de campanha. <br> 2. O sistema requisita os dados da campanha (Título, Descrição, Foto Ilustrativa, Duração, Recompensa) <br> 3. A empresa insere as informações requisitadas <br> 4. O sistema publica a campanha cadastrada. |
| Fluxo alternativo | - |

| Nome | UC – 04: Aderir campanha |
| --------- | ------------------------- |
| Descrição | Adesão da campanha por parte do consumidor |
| Ator | Consumidor |
| Pré-condição | Estar logado |
| Pós-condição | Participar de uma campanha |
| Fluxo principal | 1.O consumidor acessa a aba de campanhas ativas. <br> 2. Seleciona e se inscreve na campanha desejada. <br> 3. O sistema registra a campanha no perfil do consumidor. |
| Fluxo alternativo | - |

| Nome | UC – 05: Visualizar Mapas |
| --------- | ------------------------- |
| Descrição | Visualizar mapas de pontos de coleta |
| Ator | Consumidor |
| Pré-condição | Estar inscrito em uma campanha |
| Pós-condição | Encontrar um ponto de coleta mais próximo |
| Fluxo principal | 1. O consumidor acessa a campanha <br> 2. O consumidor ativa sua localização <br> 3. O sistema disponibiliza o mapa com os pontos de coleta mais próximo. |
| Fluxo alternativo | 1. O consumidor não ativa sua localização. <br> 2. O sistema oferece a opção do consumidor inserir o endereço ao invés de ativar a localização. <br> 3. O consumidor insere o endereço desejado. <br> 4. O sistema disponibiliza o mapa com os pontos de coleta mais próximo. |

| Nome | UC – 06: Validar Campanha |
| --------- | ------------------------- |
| Descrição | Validação da Campanha para acúmulo de pontos |
| Ator | Consumidor |
| Pré-condição | Ter realizado a atividade e entregue no ponto de coleta |
| Pós-condição | Receber pontos para troca de recompensas |
| Fluxo principal | 1. O consumidor acessa a aba da campanha. <br> 2. O consumidor escanea o QR Code disponibilizado pelo ponto de coleta. <br> 3. O sistema libera e resgistra os pontos no perfil do consumidor. |
| Fluxo alternativo | - |

| Nome | UC – 07: Resgatar Recompensa |
| --------- | ------------------------- |
| Descrição | Troca de pontos por recompensas/benefícios |
| Ator | Consumidor |
| Pré-condição | Ter pontos acumulados |
| Pós-condição | Recompensa liberada |
| Fluxo principal | 1. O consumidor acessa a aba de recompensas. <br> 2. O sistema exibe as opções disponiveis de recompensas/benefícios. <br> 3. O consumidor escolhe a recompensas/benefícios. <br> 4. O sistema debita a quantidade de pontos trocados. |
| Fluxo alternativo | 1. O consumidor acessa a aba de recompensas. <br> 2. O sistema exibe as opções disponiveis de recompensas/benefícios. <br> 3. O consumidor escolhe a recompensas/benefícios. <br> 4. O consumidor não possui pontos suficientes. <br> 5. O sistema bloqueia a troca. <br> 6. Retorna ao passo 2 do Fluxo Principal. |

| Nome | UC – 08: Gerar Relatório |
| --------- | ------------------------- |
| Descrição | As empresas possuem a opção de gerar um relatório para analisar a
adesão dos consumidores as suas campanhas |
| Ator | Empresa |
| Pré-condição | Ter tido campanhas realizadas |
| Pós-condição | Acessar relatórios gerados para controle de participação |
| Fluxo principal | 1. A empresa acessa a aba de relatórios. <br> 2. O sistema exibe o histórico de campanhas da empresa <br> 3. A empresa seleciona a campanha que deseja visualizar o relatório. <br> 4. O sistema gera o relatório e disponibiliza o download. |
| Fluxo alternativo | 1. A empresa acessa a aba de relatórios <br> 2. O sistema exibe o histórico de campanhas da empresa <br> 3. A empresa seleciona uma campanha que ainda não foi finalizada. <br> 4. O sistema envia um alerta que não é possível gerar relatório. <br> 5. Retorna ao passo 2 do Fluxo Principal |