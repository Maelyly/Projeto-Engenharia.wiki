Casos de Uso 
 

[UC001] Cadastrar usuário 

 

* Ator: Sistema, Usuário. 

* Pós-condições: usuário cadastrado. 

* Fluxo de eventos principal 

* Sistema pede um nome para o login do usuário; 

* Usuário insere o login [2a]; 

* Sistema pede uma senha para o usuário; 

* Usuário insere a senha [4a]; 

* Sistema armazena e salva as informações; 

* Fluxos Alternativos 

* [FA01] Fluxo Alternativo 01 

* 2a – Se o nome é inválido, ou já existe usuário cadastrado com o mesmo login, o sistema pede outro nome. 

* 4a – Se a senha é inválida o sistema pede outra senha. 
 

 

[UC002] Conectar na conta 

* Ator: Sistema, Usuário. 

* Pré-condições: ter um usuário cadastrado. 

* Pós-condições: usuário é conectado. 

* Fluxo de eventos principal 

* Usuário insere o login; 

* Usuário inseres a senha; 

* Sistema verifica os dados [3a]; 

* Sistema mostra as informações da conta; 

* Fluxos Alternativos 

* [FA02] Fluxo Alternativo 02 

* 3a – Se o login e a senha não estão de acordo com os dados salvos no sistema, o sistema pede para o usuário inserir novamente. 

 

[UC003] Cadastrar lista de compras 

* Ator: Sistema, Usuário. 

* Pré-condições: ter um usuário cadastrado. 

* Pós-condições: lista de compras cadastrada e cálculo de gastos realizado. 

* Fluxo de eventos principal 

* Usuário adiciona os produtos na lista [1a]; 

* Sistema pede pro usuário informar a qual categoria aquele produto pertence; 

* Usuário informa as categorias dos produtos; 

* Sistema pede pro usuário informar a data em que as compras foram realizadas; 

* Usuário informa a data [5a]; 

* Sistema pergunta se o usuário possui algum desconto [6a] [6b]; 

* Sistema calcula o gasto com os produtos; 

* Sistema armazena e salva as informações; 

* Fluxos Alternativos 

* [FA03] Fluxo Alternativo 03 

* 1a – Se o usuário quiser editar a lista, ele pode remover os produtos; 

* 5a – Se a data for inválida, o sistema pede para o usuário informar novamente; 

* 6a – Caso o usuário possua desconto em algum produto, o sistema pede para o usuário informar quanto é o desconto e em qual/quais produto(s); 

* 6b - Usuário informa o desconto no(s) produto(s); 

 

 

[UC004] Criar relatório de despesas por categoria de produtos 

* Ator: Sistema. 

* Pré-condições: ter uma lista cadastrada. 

* Pós-condições: despesas por categorias calculadas. 

* Fluxo de eventos principal 

* Sistema verifica quais os produtos de cada lista; 

* Sistema verifica quais as categorias dos produtos; 

* Sistema calcula os gastos de cada categoria; 

* Sistema calcula os gastos mensais de cada categoria; 

* Sistema calcula os gastos anuais de cada categoria; 

* Sistema armazena e salva as informações; 

 

[UC005] Criar relatório de despesas geral 

* Ator: Sistema. 

* Pré-condições: ter uma lista cadastrada. 

* Pós-condições: despesas gerais calculadas. 

* Fluxo de eventos principal 

* Sistema verifica quais os produtos de cada lista; 

* Sistema verifica o período de tempo de cadastro entre cada lista; 

* Sistema calcula os gastos mensais; 

* Sistema calcula os gastos anuais; 

* Sistema armazena e salva as informações; 

 

 

[UC006] Gerenciar quantidade de produtos consumidos 

* Ator: Sistema. 

* Pré-condições: ter uma lista cadastrada. 

* Pós-condições: quantidade de produtos consumidos calculados. 

* Fluxo de eventos principal 

* Sistema verifica quais os produtos de cada lista; 

* Sistema verifica a quantidade de vezes que os produtos se repetem; 

* Sistema armazena e salva as informações; 