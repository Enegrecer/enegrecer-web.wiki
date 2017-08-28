Utilizamos o banco de dados não relacional do firebase para armazenar os dados da aplicação, a estrutura utilizada está descrita abaixo:

# Categoria
Categorias referentes a crimes de racismo a saber Injúria Racial e Racismo.

[[https://github.com/Enegrecer/wikiassets/blob/master/firebase/category.png]]

# Denúncias
Estrutura contendo todas as denúncias registradas no site.

[[https://github.com/Enegrecer/wikiassets/blob/master/firebase/complaints.png]]

### - Detalhamento de _**complaints**_
  - **as345lkjad** - Identificador gerado pelo firebase ao inserir uma denúncia.
    - **categoryId** - Categoria em que a denúncia se enquadra, dentre as especificadas na estrutura acima de Categorias.
    - **createdAt** - Data e hora da criação da denúncia.
    - **informer** - Usuário denunciante que efetuou a criação da denúncia.
    - **legalInformations** - Informações legais que já possam existir para o crime desta denúncia.
      - **category** - Categoria explicitada no Boletim de Ocorrência, caso ele exista.
      - **formalComplaint** - Número do Boletim de Ocorrência, caso ele exista.
      - **lawsuitNumber** - Número do processo criminal, caso ele exista.
      - **legalInstitution** - Instituição onde corre o processo criminal, caso ele exista.
    - **location** - Informações sobre o local onde ocorreu o crime.
      - **address** - Endereço  completo
      - **latidude** - O número (sendo positivo ou negativo) referente a latidude do local.
      - **longitude** - O número (sendo positivo ou negativo) referente a longitude do local.
    - **ocurrenceDate** - Data e hora do crime (informado pelo usuário, diferentemente da data e horário gerado pelo firebase no campo createAt).
    - **report** - Relato livre do crime informado pelo usuário.
    - **statusId** - Status em que a denúncia se enquadra, dentre as especificadas na estrutura abaixo de Status. 

***

[[https://github.com/Enegrecer/wikiassets/blob/master/firebase/person.png]]
[[https://github.com/Enegrecer/wikiassets/blob/master/firebase/involvedPeople.png]]
[[https://github.com/Enegrecer/wikiassets/blob/master/firebase/status.png]]
