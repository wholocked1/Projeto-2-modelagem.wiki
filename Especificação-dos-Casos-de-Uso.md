| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-01: Selecionar Andares |
| **Função** | Selecionar andares e mover elevador |
| **Atores** | Usuário do elevador |
| **Pré-condição** |  |
| **Pós-condição** | Estar no andar de destino |
| **Fluxo principal** | 1. Usuário digita o andar e clica no símbolo de confirmar.<br>2. Sistema recebe requisito de andares, varificando se o andar é VIP, verificando origem e destino.<br>3. Sistema verifica disponibilidade de elevadores.<br> 4. Sistema requisita o elevador que melhor atende o usuário.<br>5. Sistema vai para a OC-02.<br> 6. Elevador move até o andar de origem do usuário. <br>7. Elevador chega no andar de origem e abre a porta.<br> 8. Elevador espera o tempo definido pela central de comando para fechar as portas.<br> 9. Elevador verifica se o sensor não está obstruído.<br> 10. Elevador fecha a porta. <br>11. Elevador se movimenta até o andar de destino.<br> 12. Elevador para no andar destino.<br> 13. Elevador abre a porta. <br> 14. Elevador espera o tempo definido pela central de comando para fechar as portas.<br> 15. Elevador verifica que os sensores não estão obstruídos. <br>16. Elevador fecha a porta.|
| **Fluxo alternativo** | 2a1.1. Sistema vai para o caso de uso UC-08.<br>9a1.1. Elevador verifica que o sensor está obstruído.<br> 9a1.2. Elevador espera o tempo definido novamente.<br> 9a1.3. Elevador verifica novamente o sensor para saber se está obstruído.<br> 9a1.3.1.1. Elevador verifica que o sensor não está obstruído. <br> 9a1.3.1.2. Volta ao fluxo principal 10.<br> 9a1.3.2.1. Elevador verifica que ainda está obstruído. <br> 9a1.3.2.2. Elevador faz um aviso sonoro. <br> 9a1.3.2.3. Volta ao fluxo alternativo 9a1.3.<br>15a1.1. Elevador verifica que o sensor está obstruído.<br> 15a1.2. Elevador espera o tempo definido novamente.<br> 15a1.3. Elevador verifica novamente o sensor para saber se está obstruído.<br> 15a1.3.1.1. Elevador verifica que o sensor não está obstruído. <br> 15a1.3.1.2. Volta ao fluxo principal 16.<br> 15a1.3.2.1. Elevador verifica que ainda está obstruído. <br> 15a1.3.2.2. Elevador faz um aviso sonoro. <br> 15a1.3.2.3. Volta ao fluxo alternativo 15a1.3.|
| **Fluxo de exceção** | 1e1. Usuário não clicou no botão confirmar. <br>1e2. Sistema espera o tempo que o controle definiu para aguardar a confirmação do usuário. <br> 1e3. Sistema limpa o display da botoeira. <br> 1e4. Volta ao fuxo principal 1. <br>2e1. Sistema verifica que usuário digitou um andar incorreto.<br>2e2. Sistema mostra que andar não existe no display da botoeira. <br>2e3. Sistema limpa o display da botoeira.<br>2e4. Volta para o fluxo principal 1.<br>5e1.1. Elevador para nos andares de destinos ou origens nas filas caso haja algum antes do andar de origem. <br>5e1.2. Vai para o caso de uso UC-02. <br>5e1.3. Elevador volta ao fluxo principal 5.<br> 11e1.1. Elevador para nos andares de destinos ou origens nas filas caso haja algum antes do andar de destino. <br>11e1.2. Elevador volta ao fluxo principal 11. |

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-02: Atualizar Display |
| **Função** | Atualizar display interno e externo do elevador. |
| **Atores** |  |
| **Pré-condição** | Elevador estar funcionando e elevador  |
| **Pós-condição** | Display estar atualizado |
| **Fluxo principal** | 1.1. Sistema verifica o andar que está, parando ou passando. <br>1.2. Sistema atualiza o display do elevador, tanto externo quanto interno, para o andar atual. <br>2.1. Sistema verifica qual sentido que está indo. <br>2.2. Sistema atuliza o display de sentido, tanto internamente quanto externamente. <br>3.1. Sistema recebe novo andar a ser adicionado. <br>3.2. Sistema atualiza a lista de paradas do elevador.<br>3.3. Sistema atualiza o display interno do elevador. |
| **Fluxo alternativo** | |
| **Fluxo de exceção** | |

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-03: Realizar Protocolos de Emergência |
| **Função** | realizar protocolos de emergência |
| **Atores** |  |
| **Pré-condição** | Estar ocorrendo uma emergência |
| **Pós-condição** |  |
| **Fluxo principal** | 1. Sistema manda protocolo de emergência para o elevador. <br> 2. Elevadores recebem protocolo de emergência. <br> 3. Elevadores colocam como prioridade máxima seguir para o térreo e desabilitam qualquer tipo de pedido de fila. <br> 4. Elevadores seguem para o térreo. <br> 5. Elevadores abrem portas. <br> 6. Elevadores mantém porta aberta até protocolo de emergência for desativado no sistema. <br> |
| **Fluxo alternativo** | 1e1. Sistema envia protocolo de emergência secundário. <br> 1e2. Elevadores recebem protocolo de emergência secundário e desabilitam qualquer recebimento de pedido de transporte. <br> 1e3. Elevadores seguem para o andar mais próximo (podendo ser inferior ou inferior). <br> 1e4. Elevadores abrem as portas. <br> 1e5. Elevadores verificam que o peso estar nulo. <br>1e6. Elevadores fecham as portas.<br> 1e7. Elevadores mantém porta fechada até protocolo de emergência for desativado no sistema.|
| **Fluxo de exceção** | |

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-04: Verificar Peso |
| **Função** | Verificar peso de acordo com o limite |
| **Atores** |  |
| **Pré-condição** | Estar recebendo passageiros |
| **Pós-condição** | Estar dentro do peso limite |
| **Fluxo principal** | 1. Elevador recebe passageiro. <br> 2. Sistema verifica peso do elevador. <br> 3. Sistema verifica o peso com o peso limite dado pelo fabricante do elevador. <br> 4.1.1. Se o peso estiver a baixo, sistema libera elevador para seguir. <br> 4.1.2. Segue para o Caso de Uso UC-01.< br> 4.2.1. Se o peso estiver acima, sistema envia mensgaem que peso está acima do limite permitido. <br> 4.2.2. Elevador realiza um sinal sonoro para indicar que está acima do peso. <br> 4.2.3. Sistema fica pesando o elevador até que o peso seja abaixo do limite. <br> 4.2.4. Quando o peso for igual ou abaixo do limite, sistema libera elevador para poder seguir. <br> 4.2.5. Segue para o Caso de Uso UC-01.|
| **Fluxo alternativo** | |
| **Fluxo de exceção** | |

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-05: Controlar Elevadores |
| **Função** | Programar elevadores |
| **Atores** | Funcionário e Funcionário Master |
| **Pré-condição** | Existir elevadores |
| **Pós-condição** | Elevadores estarem configurados |
| **Fluxo principal** | 1.Funiconário entra no sistema <br> 2.Funcionário seleciona o elevador que deseja configurar pelo menu principal. <br> 2.1.1. Funcionário seleciona a opção de sair do sistema. <br> 3.Sistemas tema mostra as opções de configuração no menu de configurações do elevador. <br> 3.1.1. Funcionário define o peso limite do elevador. <br> 3.1.2. Funcionário determina os andares em que o elevador irá operar. <br> 3.1.3. Funcionário determina os andares "VIPs". <br> 4. Funcionário salva as configurações. <br> 5. Sistema volta ao menu principal|
| **Fluxo alternativo** | 1a.1. Funcionário Master loga no sistema <br> 1a.2. Sistema mostra o menu principal com a opção extra de cadastrar funcionário <br> 1a.3. Funcionário Master seleciona opção de cadastrar funcionários <br> 1a.4.Funcionário Master cadastra novo funcionário com sua matrícula <br> 1a.5. Funcionário Master entra novamente no menu principal e seleciona a opção de sair do sistema.|
| **Fluxo de exceção** | |

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-06: Controlar Acesso |
| **Função** | Cadastrar novos funcionários ao sistema |
| **Atores** | Funcionário Master |
| **Pré-condição** | Ter um funcionário não cadastrado |
| **Pós-condição** |  |
| **Fluxo principal** | 1. Funcionário Master loga no sistema <br> 2. Sistema mostra o menu principal com a opção extra de cadastrar funcionário <br> 3. Funcionário Master seleciona opção de cadastrar funcionários <br> 4.Funcionário Master cadastra novo funcionário com sua matrícula <br> 5. Funcionário Master entra novamente no menu principal e seleciona a opção de sair do sistema.| |
| **Fluxo alternativo** | |
| **Fluxo de exceção** | 4e.1. Sistema não reconhece a matrícula cadastrada. |

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-07: Realizar Registros de Auditoria |
| **Função** | Realização de Registros pelo sistema |
| **Atores** |  |
| **Pré-condição** | Ocorrer uma OC |
| **Pós-condição** |  |
| **Fluxo principal** | 1. Sistema registra uma ação. <br> 2. Sistema registra a ação ocorrida, hora da ocorrencia e se houve algum erro enquanto este evento ocorria.  |
| **Fluxo alternativo** | |
| **Fluxo de exceção** | |

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-08: Verificar Acesso VIP |
| **Função** | Ferificar acesso aos andares VIP |
| **Atores** | Usuário |
| **Pré-condição** | Andar VIP escolhido|
| **Pós-condição** | Acesso concedido ou negado ao andar |
| **Fluxo principal** | 1. O usuário seleciona um andar vip. <br>2. O sistema solicita o reconhecimento facial pela camera da botoadeira. <br> 3. O Usuário realiza o reconhecimento facial. <br> 4. O Sistema realiza o reconhecimento facial. <br> 5. O sistema reconhece o Usuário como VIP <br> 6. O sistema segue o fluxo do UC-01, fluxo Principal 3|
| **Fluxo alternativo** | 5.a1.1 O Sistema não reconhece o usuário como VIP <br> 5a1.2 O sistema emite um sinal de acesso negado para o usuário e limpa o display da botoadeira. |
| **Fluxo de exceção** | |