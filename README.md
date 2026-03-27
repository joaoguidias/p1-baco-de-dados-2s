# p1-baco-de-dados-2s
# Guia de Estudo: Manipulação de Dados e Transações em SQL

---

## 1. Inserção de Dados (INSERT)

O comando `INSERT` é utilizado para adicionar novas linhas a uma tabela.

*   **Forma Recomendada:** Sempre especifique a **lista de colunas**. Isso torna o código resistente a mudanças no esquema da tabela (como alteração na ordem das colunas) e evita bugs difíceis de rastrear.
    *   *Exemplo:* `INSERT INTO pessoas (nome, cpf) VALUES ('Ana Lima', '11122233344');`
*   **INSERT Múltiplo:** É muito mais eficiente inserir várias linhas em um único comando do que fazer múltiplos comandos individuais.
    *   *Exemplo:* `INSERT INTO categorias (nome) VALUES ('Eletrônicos'), ('Vestuário');`
*   **INSERT com SELECT:** Utilizado para copiar dados de uma tabela para outra, sendo muito útil em migrações e relatórios.
*   **Tratamento de Conflitos (MariaDB/MySQL):**
    *   **INSERT IGNORE:** Ignora a inserção se ela violar uma restrição de unicidade (`UNIQUE`).
    *   **ON DUPLICATE KEY UPDATE:** Se houver conflito de chave primária ou `UNIQUE`, o banco realiza um `UPDATE` nos campos especificados em vez de inserir uma nova linha.

---

## 2. Atualização de Dados (UPDATE)

O `UPDATE` modifica valores em linhas que já existem no banco de dados.

*   **Atenção ao WHERE:** Um `UPDATE` sem a cláusula `WHERE` altera **todas as linhas** da tabela.
    *   *Exemplo de perigo:* `UPDATE produtos SET estoque = 0;` (Zera o estoque de todos os itens).
*   **Múltiplas Colunas:** É possível atualizar vários campos simultaneamente separando-os por vírgula.
    *   *Exemplo:* `UPDATE produtos SET preco = 3200.00, estoque = estoque + 50 WHERE id_produto = 5;`.
*   **Subqueries no UPDATE:** Pode-se usar uma consulta interna para definir quais registros devem ser atualizados.

---

## 3. Exclusão de Dados (DELETE vs. TRUNCATE)

Existem duas formas principais de remover dados, com diferenças técnicas importantes:

| Característica | **DELETE** | **TRUNCATE** |
| :--- | :--- | :--- |
| **Escopo** | Pode remover linhas específicas com `WHERE`. | Remove **todas** as linhas da tabela. |
| **Velocidade** | Mais lento (registra cada linha no log). | Muito mais rápido. |
| **Auto_Increment** | **Não** reinicia o contador. | **Reinicia** o contador de `AUTO_INCREMENT`. |
| **Transação** | Pode ser revertido com `ROLLBACK`. | No MariaDB, **não pode** ser revertido (é DDL). |

*   **Dica de Segurança:** No MariaDB/MySQL, use `SET sql_safe_updates = 1;` para que o banco rejeite comandos `UPDATE` ou `DELETE` que não possuam um `WHERE` com coluna indexada.

---

## 4. Controle de Transações

Uma transação é uma unidade de trabalho que deve ser executada por completo ou não executada de forma alguma, seguindo o princípio da **Atomicidade (ACID)**.

*   **Comandos de Controle:**
    *   **BEGIN / START TRANSACTION:** Inicia uma transação explícita.
    *   **COMMIT:** Confirma permanentemente todas as operações feitas desde o `BEGIN`.
    *   **ROLLBACK:** Desfaz todas as alterações desde o `BEGIN`, retornando ao estado original.
*   **Modo AUTOCOMMIT:** Por padrão, o banco opera com `AUTOCOMMIT ON` (valor 1), salvando cada comando instantaneamente. Para maior segurança, pode ser desativado com `SET autocommit = 0;`.
*   **SAVEPOINT (Retorno Parcial):** Permite criar um "ponto de restauração" dentro de uma transação. Se algo falhar, você pode usar `ROLLBACK TO SAVEPOINT` para desfazer apenas o que ocorreu após aquele marco, mantendo o progresso anterior.

---

## 5. Funções Especiais

*   **LAST_INSERT_ID():** Recupera o último ID gerado automaticamente (por um `AUTO_INCREMENT`) na conexão atual. É essencial para vincular registros em tabelas diferentes, como inserir um pedido e logo em seguida usar esse ID para inserir os itens do pedido.
*   **DATE_SUB(NOW(), INTERVAL 1 YEAR):** Função útil em exclusões para filtrar registros baseados em intervalos de tempo (ex: remover pedidos cancelados há mais de um ano).

