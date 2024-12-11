
Entendendo o Banco de Dados - Postgress

-> Ter instalado na máquina o Postgres - https://www.postgresql.org/download/
-> Criar um BD no Postgres
-> Fazer um script no VS 


-> Após a criação do Script. Vá ao CMD para mexer no banco:

-> Aberto o cmd:
-> Digite para entrar no BD>
psql -h localhost -U Postgres \c nome_do_banco

-> Após entrar conecte-se ao banco especifíco
\c trabalho2;

-> Após conectar use \i para rodar o script dentro do banco e importar as tabelas criadas:
Use >> \i 'caminho/do/arquivo/script.sql' >> para rodar um arquivo .sql no banco.


| **Comando**      | **Descrição**                                                                 |
|-------------------|-------------------------------------------------------------------------------|
| `SELECT`         | Consulta dados em uma tabela.                                                |
| `INSERT`         | Insere novos registros em uma tabela.                                        |
| `UPDATE`         | Atualiza registros existentes em uma tabela.                                 |
| `DELETE`         | Remove registros de uma tabela.                                              |
| `CREATE TABLE`   | Cria uma nova tabela no banco de dados.                                       |
| `ALTER TABLE`    | Modifica a estrutura de uma tabela (adicionar/alterar colunas, etc.).         |
| `DROP TABLE`     | Remove uma tabela do banco de dados.                                          |
| `TRUNCATE`       | Remove todos os registros de uma tabela rapidamente.                         |
| `CREATE DATABASE`| Cria um novo banco de dados.                                                 |
| `DROP DATABASE`  | Exclui um banco de dados.                                                    |
| `CREATE INDEX`   | Cria um índice para melhorar o desempenho das consultas.                     |
| `DROP INDEX`     | Remove um índice existente.                                                  |
| `GRANT`          | Concede permissões a usuários ou funções.                                    |
| `REVOKE`         | Revoga permissões de usuários ou funções.                                    |
| `BEGIN`          | Inicia uma transação.                                                        |
| `COMMIT`         | Finaliza uma transação confirmando as alterações.                            |
| `ROLLBACK`       | Cancela uma transação, revertendo alterações.                                |
| `EXPLAIN`        | Mostra o plano de execução de uma consulta.                                  |
| `VACUUM`         | Limpa e otimiza espaço em tabelas.                                           |
| `ANALYZE`        | Atualiza as estatísticas do otimizador de consultas.                         |
| `SET`            | Define variáveis de configuração para a sessão atual.                        |
| `SHOW`           | Exibe valores de configurações do banco de dados.                            |
| `CREATE VIEW`    | Cria uma visão baseada em uma consulta.                                      |
| `DROP VIEW`      | Exclui uma visão.                                                            |
| `CREATE FUNCTION`| Cria uma função definida pelo usuário.                                       |
| `DROP FUNCTION`  | Remove uma função definida pelo usuário.                                     |
| `CREATE TRIGGER` | Cria um gatilho que executa uma ação após um evento em uma tabela.            |
| `DROP TRIGGER`   | Remove um gatilho.                                                           |
| `CREATE ROLE`    | Cria um novo papel (usuário ou grupo).                                       |
| `DROP ROLE`      | Remove um papel.                                                             |
| `COPY`           | Importa ou exporta dados entre arquivos e tabelas.                           |
| `\l`             | Lista todos os bancos de dados disponíveis.                                 |
| `\dt`            | Lista todas as tabelas no esquema atual.                                    |
| `\du`            | Lista todos os papéis (usuários e grupos).                                  |
| `\d`             | Mostra informações sobre tabelas, visões ou índices.                        |
| `\q`             | Sai do terminal interativo do PostgreSQL (psql).                            |
| `\c`             | Conecta a um banco de dados específico.                                     |
| `pg_dump`        | Realiza backup de um banco de dados.                                         |
| `pg_restore`     | Restaura um backup de um banco de dados.                                     |



Lista de Exemplos de Consultas 
