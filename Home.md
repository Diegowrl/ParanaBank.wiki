Boa tarde Projeto CRUD Parana Banco

## Versionamento
Foi tudo feito em uma feature depois mergeado na main aonde deveria ser develop, seguindo padrão de gitFlow

## DB
Em anexo um txt com criação da tabela do BD
[Create_Table_Client.txt](https://github.com/Diegowrl/ParanaBank/files/10943229/Create_Table_Client.txt)


- Database : ParanaBankDb
- LocalDB : (localdb)\Local
- Para criação do servidor local no cmd digite o comando : sqllocaldb create "Local"

![image](https://user-images.githubusercontent.com/31078690/223820294-a3dd7d84-2dea-4c05-ab9c-1af53c9a515d.png)

## Testes
Os testes foram feitos com Xunit, e para verificação da cobertura de codigo usei a extenção do VS Fine code coverage, confira abaixo.

![image](https://user-images.githubusercontent.com/31078690/223819785-46465126-71ee-487c-8ed7-6b7612a14ce5.png)

## Projeto
O projeto e relativamente simples, mas como e um teste eu tomei a liberdade de usar um design Pattern e fazer uma construção um pouco mais robusta mostrando um pouco mais do meus conhecimentos na linguagem.

E possivel que seja feita algumas melhorias no projeto e no banco de dados que eu gostaria de discutir na entrevista tecnica, não e nada empeditivo mas e bastante usado no ramo bancario sendo assim podemos ter um bom assunto na entrevista.

Abaixo print do swagger:
![image](https://user-images.githubusercontent.com/31078690/223821596-10f4c8b7-9d11-42f0-9189-5b9eaea11f22.png)

Rotas:
- Post - e necessario informar o Nome e Email, sendo verificado na command especifica se o mesmo ja existe.
- Get - e realizada a busca de todos os registros do DB
- Get/Email - e realizada a busca do usuario pelo email
- Update - e realizada a alteração do nome ou email, sendo verificado na command especifica se o mesmo existe.
- Delete - e realizada a deleção do registro, sendo verificado na command especifica se o mesmo existe.






