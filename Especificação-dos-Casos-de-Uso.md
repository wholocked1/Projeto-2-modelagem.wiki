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
| **Função** |  |
| **Atores** |  |
| **Pré-condição** | |
| **Pós-condição** |  |
| **Fluxo principal** | |
| **Fluxo alternativo** | |
| **Fluxo de exceção** | |

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-04: Verificar Peso |
| **Função** |  |
| **Atores** |  |
| **Pré-condição** | |
| **Pós-condição** |  |
| **Fluxo principal** | |
| **Fluxo alternativo** | |
| **Fluxo de exceção** | |

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-05: Controlar Elevadores |
| **Função** |  |
| **Atores** |  |
| **Pré-condição** | |
| **Pós-condição** |  |
| **Fluxo principal** | |
| **Fluxo alternativo** | |
| **Fluxo de exceção** | |

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-06: Controlar Acesso |
| **Função** |  |
| **Atores** |  |
| **Pré-condição** | |
| **Pós-condição** |  |
| **Fluxo principal** | |
| **Fluxo alternativo** | |
| **Fluxo de exceção** | |

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-07: Realizar Registros de Auditoria |
| **Função** |  |
| **Atores** |  |
| **Pré-condição** | |
| **Pós-condição** |  |
| **Fluxo principal** | |
| **Fluxo alternativo** | |
| **Fluxo de exceção** | |

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-08: Verificar Acesso VIP |
| **Função** |  |
| **Atores** |  |
| **Pré-condição** | |
| **Pós-condição** |  |
| **Fluxo principal** | |
| **Fluxo alternativo** | |
| **Fluxo de exceção** | |