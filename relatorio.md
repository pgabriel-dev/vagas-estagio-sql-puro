# Relatório - CRUD de vagas com SQLite puro

**Aluno:** Paulo Gabriel Da Silva Lopes
**Curso:** Desenvolvimento de Sistemas - ETEC Valdivino Antonio Marcusso
**Data:** 28/11/2026

## 1. Como o projeto funciona

O projeto é um programa de terminal para cadastrar vagas de estágio. Ele não usa
framework nenhum, só Python e SQL. O banco é o SQLite, que já vem junto com o
Python, então não precisei instalar nada.

CRUD são quatro operações básicas: criar, ler, atualizar e apagar (Create, Read,
Update, Delete). Cada uma delas virou uma função no arquivo `crud.py`.

Os dados ficam numa tabela chamada `vaga`, com quatro colunas: `id`, `titulo`,
`empresa` e `telefone`. O `id` é a única que o programa não preenche, porque o
próprio banco cria o número sozinho.

Quando eu cadastro uma vaga, acontece isto:

1. O `app.py` mostra o menu e lê o que eu digito.
2. Ele junta os três campos e passa para a função `criar_vaga`, do `crud.py`.
3. A função monta o comando `INSERT` e manda para o banco.
4. O `commit()` grava de verdade no arquivo `vagas.db`.
5. A função devolve o id que o banco criou, e o `app.py` mostra na tela.

O `commit()` é importante porque, sem ele, o dado fica só na memória. Se eu
fechar o programa, a vaga desaparece.

Os arquivos do projeto:

- `app.py`: o menu. Lê o que eu digito e chama as funções. Não tem SQL dentro.
- `crud.py`: os comandos SQL. É quem conversa com o banco.
- `test_crud.py`: testes automáticos, que usam um banco na memória.
- `schema.sql`: cria a tabela e define as regras.
- `dados_exemplo.sql`: vagas prontas para testar.
- `exercicios.sql`: consultas para praticar.

## 2. Exemplo de execução

Rodei o programa com `python src/app.py` e fiz a sequência toda: cadastrei duas
vagas, listei, atualizei a segunda e apaguei a primeira.

O menu aparece de novo a cada operação. Deixei ele inteiro na primeira vez e,
depois, só a parte que muda.

### Cadastrando as duas vagas

```text
=== Vagas de Estágio ===
1 - Cadastrar
2 - Listar
3 - Detalhar
4 - Atualizar
5 - Remover
0 - Sair
Opção: 1
Título: Desenvolvedor Web Júnior
Empresa: Agência Pixel
Telefone (DDD 19): 19 3444-5000
Vaga cadastrada com o id 1.

Opção: 1
Título: Suporte Técnico
Empresa: Help Desk Boituva
Telefone (DDD 19): 19 3333-2000
Vaga cadastrada com o id 2.
```

Digitei título, empresa e telefone. O id quem escolheu foi o banco.

### Listando

```text
Opção: 2
[1] DESENVOLVEDOR WEB JÚNIOR | Agência Pixel | 19 3444-5000
[2] SUPORTE TÉCNICO | Help Desk Boituva | 19 3333-2000
```

### Atualizando a vaga 2

```text
Opção: 4
ID da vaga: 2
Título: Suporte Técnico N2
Empresa: Help Desk Boituva
Telefone (DDD 19): 19 3333-2001
Vaga atualizada.
```

Aqui ele pede o id primeiro e depois os dados novos.

### Listando de novo

```text
Opção: 2
[1] DESENVOLVEDOR WEB JÚNIOR | Agência Pixel | 19 3444-5000
[2] SUPORTE TÉCNICO N2 | Help Desk Boituva | 19 3333-2001
```

A vaga 2 mudou, mas o id continuou o mesmo.

### Apagando a vaga 1

```text
Opção: 5
ID da vaga: 1
Vaga removida.
```

### Listagem final

```text
Opção: 2
[2] SUPORTE TÉCNICO N2 | Help Desk Boituva | 19 3333-2001
```

Sobrou só a vaga 2. Se eu cadastrar outra agora, ela vai receber o id 3, porque
o banco não volta a usar o número 1.

## 3. A função criar_vaga

Escolhi essa porque é a que cadastra.

```python
def criar_vaga(conexao, titulo, empresa, telefone):
    sql = 'INSERT INTO vaga (titulo, empresa, telefone) VALUES (?, ?, ?)'
    cursor = conexao.execute(sql, (titulo.upper(), empresa, telefone))
    conexao.commit()
    return cursor.lastrowid
```

O que cada parte do SQL faz:

- `INSERT INTO vaga`: pede para criar uma linha nova na tabela `vaga`.
- `(titulo, empresa, telefone)`: são as colunas que eu vou preencher.
- `VALUES (?, ?, ?)`: são os lugares onde os valores vão cair, um `?` para
  cada coluna, na mesma ordem.

Sobre os `?`: o comando vai para o banco separado dos valores. Primeiro o
SQLite recebe o texto do comando e só depois os dados. Se eu montasse o comando
juntando as partes com `+` ou f-string, o que a pessoa digitasse ia virar parte
do comando. Se alguém digitasse uma aspa e escrevesse outro comando SQL, o banco
ia executar. Isso se chama SQL injection. Com `?` isso não acontece, porque o
texto é tratado como texto. Tem até um teste no projeto que prova isso.

O que a função devolve é o `cursor.lastrowid`, que é o id que o banco acabou de
criar. O `app.py` usa esse número para mostrar a mensagem "Vaga cadastrada com o
id 1". Se a função não devolvesse nada, o programa gravava a vaga mas não
conseguia avisar qual id ela ganhou.

O `.upper()` deixa o título em maiúsculo antes de salvar. Assim não fica uma
vaga escrita de um jeito e outra de outro.

## 4. Easter egg

A regra escondida está no `schema.sql`, na hora de criar a tabela:

```sql
empresa  TEXT NOT NULL CHECK (length(empresa) >= 3),
telefone TEXT NOT NULL CHECK (telefone LIKE '19%')
```

São duas regras:

- **empresa**: precisa ter pelo menos 3 caracteres. "AB" não entra, "ABC" entra.
- **telefone**: precisa começar com 19. O `LIKE '19%'` quer dizer "começa com 19
  e depois qualquer coisa".

Para testar, tentei cadastrar duas vagas erradas de propósito: uma com a empresa
"AB" e outra com o telefone começando em 11.

```text
Opção: 1
Título: Vaga de Teste
Empresa: AB
Telefone (DDD 19): 19 1111-1111
O banco recusou os dados: CHECK constraint failed: length(empresa) >= 3

Opção: 1
Título: Vaga de Teste
Empresa: Empresa Boa
Telefone (DDD 19): 11 1111-1111
O banco recusou os dados: CHECK constraint failed: telefone LIKE '19%'
```

Nenhuma das duas foi gravada, e o banco continuou com as vagas que já existiam.

O erro que aparece é o `IntegrityError`. Ele não é criado pelo `app.py`: vem do
próprio SQLite, que percebe que a regra do `CHECK` foi quebrada e se recusa a
gravar. O `app.py` só pega esse erro no `main()` e mostra a mensagem na tela. O
programa não fecha, volta para o menu.

Por que a regra fica no banco e não no Python: se estivesse só no `app.py`,
qualquer outro programa que abrisse o banco poderia gravar dado errado. Deixando
no banco, a regra vale para todo mundo, não importa quem está escrevendo.

Duas coisas que eu notei lendo o código: o telefone só confere o começo, então
"19abc" passaria; e o título só não pode ser nulo, mas pode ficar vazio.
