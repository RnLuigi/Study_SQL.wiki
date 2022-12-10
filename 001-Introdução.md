## home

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
<img src="https://user-images.githubusercontent.com/114597240/206604545-bdd3a6d3-96f6-431c-b638-aedd3ef7a1d9.PNG" width="600px" />
</div>

Por meio da coluna **DEPARTMENT_ID** é possível estabelecer uma relação entre as tabelas. Repare que o Steven, de EMPLOYEE_ID igual a 100 da tabela FUNCIONÁRIOS é do **departamento 90**. Mas qual é o departamento 90?

O departamento 90 é o Executive, que podemos verificar na tabela **DEPARTAMENTOS**.

<div align="center">
<img src="https://user-images.githubusercontent.com/114597240/206605979-f2d76c89-31d0-4e7f-bb3a-b88f51c22483.PNG" width="600px" />
</div>

Relacionar as tabelas de um banco de dados relacional é a sua principal característica. **Por meio de uma coluna em comum, conhecida como chave, é possível conectar as informações de duas ou mais tabelas**.

Você deve lembrar que essas chaves podem ser identificadas como **CHAVE PRIMÁRIA** (ou **PK**, do inglês **primary key**) e **CHAVE ESTRANGEIRA** (ou **FK**, do inglês **foreign key**). 

<div align="center">
<img src="https://user-images.githubusercontent.com/114597240/206607009-a952c28b-e1e5-4bec-af03-e751b392fb2c.png" width="600px" />
</div>

## Conceitos básicos de bancos de dados relacionais

Uma tabela dentro de um banco de dados é dividida em colunas e linhas, mas temos muito mais definições do que se imagina.

1. **Chave Primária** <br>
Uma coluna que identifica de forma única cada linha da tabela. É composta por valores que nunca se repetem. Ela será fundamental para se criar relações com outras tabelas.

2. **Campo/Atributo** <br>
É o nome dado para uma **coluna** de uma tabela. A coluna sempre será de um tipo específico: número, texto, data.

3. **Chave Estrangeira** <br>
Nome dado à coluna que irá se relacionar com a chave primária de uma outra tabela. No exemplo, a coluna DEPARTMENT_ID possibilitará a relação com uma tabela de departamentos.

4. **Registro/Tupla** <br>
É o nome dado par uma **linha** de uma tabela.

<div align="center">
<img src="https://user-images.githubusercontent.com/114597240/206607415-c347b2aa-94f6-4d59-a017-722893577b79.PNG" width="500px" />
</div>

## A história da Linguagem SQL

Agora, voltando aos dois protótipos de sistema  relacional mencionados anteriormente:

1. **Ingres**, desenvolvido pela UCB.
2. **System R**, desenvolvido pela IBM.

Cada um desses protótipo usava linguagens para consultas aos banco de dados. Respectivamente, as linguagens QUEL e SEQUEL. Mas, com a popularização dos modelos de banco de dados relacionais e o surgimento de SGBDRs, viu-se a necessidade de se criar um padrão para a linguagem de banco de dados relacionais.

Foi aí que, na década de 1980, a linguagem foi padronizada pela American National Standards Institute (ANSI), sendo criado o **SQL** (Structured Query Language ou, Linguagem de Consulta Estruturada).
