### 1. Como o projeto funciona.
O projeto é um programa de terminal feito pra cadastrar e organizar vagas de estágio. Ele usa apenas Python e SQL puro, sem precisar de frameworks ou servidores externos.

# CRUD:
são 4 ações básicas pra lidar com dados: Create (criar), Read (ler), Update (atualizar) e Delete(remover).

# Ao cadastrar uma vaga:
o app.py lê os dados no terminal, chama criar_vaga no crud.py, o crud.py roda o INSERT no SQLite e o commit() salva tudo no arquivo vagas.db.

# Arquivos principais:
src/app.py: mostra o menu, lê o que é digitado e exibe as mensagens na tela.
src/crud.py: conecta no banco e faz as operações do CRUD (criar_vaga, listar_vagas, buscar_vaga, atualizar_vaga e remover_vaga).
sql/: guarda o schema.sql e arquivos SQL de exemplo e exercícios.

### 2. Exemplo de execução.

# PASSO 1 - Executar:
python src/app.py

=== Vagas de Estágio ===
1 - Cadastrar
2 - Listar
3 - Detalhar
4 - Atualizar
5 - Remover
0 - Sair

# PASSO 2 - Cadastrar duas vagas:

Opção: 1
Título: Estágio de Programador
Empresa: Vivo
Telefone (DDD 19): 19 9999-1000
Vaga cadastrada com o id 1.

Opção: 1
Título: Estágio de Programador Junior
Empresa: Bar do seu zé
Telefone (DDD 19): 19 7777-2000
Vaga cadastrada com o id 2.

# PASSO 3 - Listar as vagas:

Opção: 2
[1] ESTÁGIO DE PROGRAMADOR | Vivo | 19 9999-1000
[2] ESTÁGIO DE PROGRAMADOR JUNIOR | Bar do seu zé | 19 7777-2000

# PASSO 4 — Atualizar uma vaga:

Opção: 4
ID da vaga: 1
Título: ESTÁGIO DE PROGRAMADOR SENIOR
Empresa: Vivo
Telefone (DDD 19): 19 8000-9000
Vaga atualizada.

# PASSO 5 - Remover uma vaga:

Opção: 5
ID da vaga: 1
Vaga removida.

Opção: 2
[2] ESTÁGIO DE PROGRAMADOR JUNIOR | Bar do seu zé | 19 7777-2000

### 3. Explicação de uma função: criar_vaga.
A função criar_vaga salva uma vaga nova no banco:

 def criar_vaga(conexao, titulo, empresa, telefone):
    sql = 'INSERT INTO vaga (titulo, empresa, telefone) VALUES (?, ?, ?)'
    cursor = conexao.execute(sql, (titulo.upper(), empresa, telefone))
    conexao.commit()
    return cursor.lastrowid

O "INSERT INTO vaga (titulo, empresa, telefone) VALUES (?, ?, ?)" adiciona uma vaga nova nas colunas titulo, empresa e telefone (o id é criado sozinho). O conexao.commit() salva a mudança no arquivo.

O "?" separa o comando SQL do que o usuário digitou, evitando SQL injection e problemas com aspas no texto.

A função devolve cursor.lastrowid (id da nova vaga). O app.py pega esse retorno e mostra: "Vaga cadastrada com o id X".

### 4. Easter egg
O easter egg é uma regra no banco de dados que barra dados "errados".
Como provocar: tente cadastrar ou atualizar uma vaga colocando uma empresa com menos de 3 letras ou um telefone que não comece com 19.

Onde fica: no arquivo sql/schema.sql, na criação da tabela vaga:

    empresa  TEXT NOT NULL CHECK (length(empresa) >= 3),
    telefone TEXT NOT NULL CHECK (telefone LIKE '19%')

A empresa precisa ter pelo menos 3 letras e o telefone começar com 19. Se não tiver, o SQLite dá erro, o app.py mostra O banco recusou os dados: ... e não salva a vaga.

Por que deixar no banco: protege os dados mesmo se alguém mexer direto no banco ou usar outro código sem validação.