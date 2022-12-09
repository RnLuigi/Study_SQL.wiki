## A história dos bancos de dados

Todos sabemos que os dados/informações foram armazenados durante décadas dentro de bibliotecas, salas de registros, pastas físicas, fichas em papel, enfim, armazenados de maneira impressa para **consultas** posteriores.
<br>
<br>
Com décadas de informações geradas, é claro que esse volume todo trazia uma série de desafios em sua manipulação e organização.
<br>
<br>
A partir dos anos 60, os computadores passaram a ser um recurso importante dentro das empresas, e junto com eles, veio a possibilidade de armazenar informações em **formato digital** (deixando de ser exclusivamente impresso).
<br>
<br>
Após alguma evolução nos modelos de bancos de dados, no início dos anos 70, Edgar Frank propõe o **modelo de dados relacional**, um marco na forma de pensar em banco de dados.
<br>
<br>
Ainda na década de 70, foram desenvolvidos dois protótipos de sistema relacional.
1. Ingres, desenvolvido pela UCB.
2. System R, desenvolvido pela IBM.

Foi nesse período que também foi criado o termo **Sistema de Gerenciamento de Banco de Dados** (SGBDR, ou RDBMS em inglês).

## Banco de Dados Relacional

Um BANCO DE DADOS RELACIONAL é um conjunto de tabelas que armazenam informações sobre algum negócio. Essas tabelas se relacionam por meio de colunas em comum, conhecidas como chaves.

<div align="center">
<img src="https://user-images.githubusercontent.com/114597240/206604545-bdd3a6d3-96f6-431c-b638-aedd3ef7a1d9.PNG" width="700px" />
</div>

Por meio da coluna **DEPARTMENT_ID** é possível estabelecer uma relação entre as tabelas. Repare que o Steven, de EMPLOYEE_ID igual a 100 da tabela FUNCIONÁRIOS é do **departamento 90**. Mas qual é o departamento 90?

O departamento 90 é o Executive, que podemos verificar na tabela **DEPARTAMENTOS**.

<div align="center">
<img src="https://user-images.githubusercontent.com/114597240/206605979-f2d76c89-31d0-4e7f-bb3a-b88f51c22483.PNG" width="700px" />
</div>




