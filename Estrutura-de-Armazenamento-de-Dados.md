Utilizamos o banco de dados não relacional do firebase para armazenar os dados da aplicação, a estrutura utilizada está descrita abaixo:

# Categoria
Categorias referentes a crimes de racismo a saber Injúria Racial e Racismo.

[[https://github.com/Enegrecer/wikiassets/blob/master/firebase/category.png]]

# Denúncias
Estrutura contendo todas as denúncias registradas no site.

[[https://github.com/Enegrecer/wikiassets/blob/master/firebase/complaints.png]]

### - _**complaints**_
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

# Pessoa

[[https://github.com/Enegrecer/wikiassets/blob/master/firebase/person.png]]

  - **birthDate** - Data de nascimento da pessoa.
  - **complementaryInfo** - Descrição física que pode ajudar a identificar a pessoa.
  - **contactInformation** - Informações de contato da pessoa.
      - **address** - Endereço  completo
      - **email**
      - **phone** 
  - **gender** - Gênero da pessoa.
  - **name** - Nome da pessoa.
  - **race** - Raça da pessoa.


# Pessoas Envolvidas
Abriga todas as pessoas envolvidas em uma denúncia, agrupadas pelo Identificador da denúncia. Separado da estrutura de denúncias para simplificar o mesmo.

[[https://github.com/Enegrecer/wikiassets/blob/master/firebase/involvedPeople.png]]

  - **as345lkjad** - Referencia do identificador de uma denúncia específica.
    - **authors** - Autores do crime em questão (Um array de [Pessoas](#pessoa)).
    - **victims** - Vítimas do crime em questão (Um array de [Pessoas](#pessoa)).
    - **witnesses** - Testemunhas do crime em questão (Um array de [Pessoas](#pessoa)). 


# Status
Status da denúncia que identifica a situação desta para o sistema.

[[https://github.com/Enegrecer/wikiassets/blob/master/firebase/status.png]]

  - **new** - Status inicial de uma denúncia. Indica que ainda não foi revisada.
  - **valid** - Denúncia já revisada e considerada válida por algum moderador.
  - **invalid** - Denúncia já revisada e considerada inválida por algum moderador.
