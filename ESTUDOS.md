Name (Nome da conexao): ADMIN

Nome do Usuário = sys
senha  = adm1234 (senha atribuída na instalação do oracle)
Atribuído = SYSDBA
Detalhe > Nome do Serviço: XEPDB1

Criar novo usuario
> Outros Usuarios > Botão direito "Criar Usuário" <br>
        Nome do usuario: TESTE (sempre em maiusculo)
> Nova senha: teste



---
CRIAR USUARIO POR PROMPT DE COMANDO
> ABRA SQL PLUS
NOME DE USUARIO: SYS /AS SYSDBA <br>
SENHA: SENHA CONFIGURADO NO SISTEMA <br>

show user
ALTER SESSION SET"_ORACLE_SCRIPT" = TRUE;
CREATE USER (NOME DE USUARIO) IDENTIFIED BY (SENHA);
GRANT DBA TO (NOME DE USUARIO)

https://www.youtube.com/watch?v=t7gyZHGpFFw

---














