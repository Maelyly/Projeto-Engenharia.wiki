Casos de Uso 
 

[UC001] Cadastrar usuário
* Ator: Sistema, Usuário.
* Pós-condições: usuário cadastrado.

Fluxo de eventos principal
1. Sistema pede um nome para o login do usuário; 
2. Usuário insere o login [2a]; 
3. Sistema pede uma senha para o usuário; 
4. Usuário insere a senha [4a]; 
5. Sistema armazena e salva as informações; 

Fluxos Alternativos 
[FA01] Fluxo Alternativo 01 
* 2a. Se o nome é inválido, ou já existe usuário cadastrado com o mesmo login, o sistema pede outro nome. 
* 4a. Se a senha é inválida o sistema pede outra senha. 
 


[UC002] Conectar na conta 
* Ator: Sistema, Usuário. 
* Pré-condições: ter um usuário cadastrado. 
* Pós-condições: usuário é conectado. 

Fluxo de eventos principal 
1. Usuário insere o login; 
2. Usuário insere a senha; 
3. Sistema verifica os dados [3a]; 
4. Sistema mostra as informações da conta; 

Fluxos Alternativos 
[FA02] Fluxo Alternativo 02 
* 3a. Se o login e a senha não estão de acordo com os dados salvos no sistema, o sistema pede para o usuário inserir novamente. 

 

[UC003] Cadastrar lista de compras 
* Ator: Sistema, Usuário. 
* Pré-condições: ter um usuário cadastrado. 
* Pós-condições: lista de compras cadastrada e cálculo de gastos realizado. 

Fluxo de eventos principal 
1. Usuário adiciona os produtos na lista [1a]; 
2. Sistema pede pro usuário informar o preço dos produtos; 
3. Usuário informa o preço dos produtos; 
4. Sistema pede pro usuário informar a qual categoria aquele produto pertence; 
5. Usuário informa as categorias dos produtos; 
6. Sistema pede pro usuário informar a data em que as compras foram realizadas; 
7. Usuário informa a data [7a]; 
8. Sistema pergunta se o usuário possui algum desconto [8a] [8b]; 
9. Sistema calcula o gasto com os produtos; 
10. Sistema armazena e salva as informações; 

Fluxos Alternativos 
[FA03] Fluxo Alternativo 03 
* 1a. Se o usuário quiser editar a lista, ele pode remover os produtos; 
* 7a. Se a data for inválida, o sistema pede para o usuário informar novamente; 
* 8a. Caso o usuário possua desconto em algum produto, o sistema pede para o usuário informar quanto é o desconto e em qual/quais produto(s); 
* 8b. Usuário informa o desconto no(s) produto(s); 

 

[UC004] Criar relatório de despesas por categoria de produtos 
* Ator: Sistema. 
* Pré-condições: ter uma lista cadastrada. 
* Pós-condições: despesas por categorias calculadas. 

Fluxo de eventos principal 
1. Sistema verifica quais os produtos de cada lista; 
2. Sistema verifica quais as categorias dos produtos; 
3. Sistema calcula os gastos de cada categoria; 
4. Sistema calcula os gastos mensais de cada categoria; 
5. Sistema calcula os gastos anuais de cada categoria; 
6. Sistema armazena e salva as informações; 

 

[UC005] Criar relatório de despesas geral 
* Ator: Sistema. 
* Pré-condições: ter uma lista cadastrada. 
* Pós-condições: despesas gerais calculadas. 

Fluxo de eventos principal 
1. Sistema verifica quais os produtos de cada lista; 
2. Sistema verifica o período de tempo de cadastro entre cada lista; 
3. Sistema calcula os gastos mensais; 
4. Sistema calcula os gastos anuais; 
5. Sistema armazena e salva as informações; 
 
 

[UC006] Gerenciar quantidade de produtos consumidos 
* Ator: Sistema. 
* Pré-condições: ter uma lista cadastrada. 
* Pós-condições: quantidade de produtos consumidos calculados. 

Fluxo de eventos principal 
1. Sistema verifica quais os produtos de cada lista; 
2. Sistema verifica a quantidade de vezes que os produtos se repetem; 
3. Sistema armazena e salva as informações;