Para registrar um relato de uma denúncia
Como um denunciante
Gostaria de conseguir registrar os detalhes do fato ocorrido

- Campos:
  - Categoria: Obrigatório; 
  - Combo [Injúria Racial e Racismo]; (Negro / Pardo)
  - Detalhamento: obrigatório; (Texto com múltiplas linhas)
  - Data e hora do ocorrido: Obrigatório;  

Critérios de Aceite: 

- AC01 - Formulário
Dado um usuário logado na tela principal
Quando clico em "Denuncie aqui"
Então vejo um formulário com a categoria, o detalhamento, data e hora do ocorrido

- AC02 - Status
Dado que usuário preencheu todos campos obrigatórios
Quando clico em "Salvar"
Então a denúncia é salva com o status "Nova"

- AC03 - Data e Hora atual
Dado que usuário preencheu todos campos obrigatórios
Quando clico em "Salvar"
Então a denúncia é salva com a data e hora atual