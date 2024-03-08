## Capítulo 6: Modelos e o Eloquent ORM

O Eloquent ORM (Object-Relational Mapping) é uma das características mais poderosas do Laravel, fornecendo uma abordagem elegante e fluída para interagir com bancos de dados. Com o Eloquent, cada tabela do banco de dados tem um "Modelo" correspondente que é usado para interagir com essa tabela. Vamos aprender como definir modelos e utilizar o Eloquent para realizar operações no banco de dados.

### Definindo um Modelo
**Criar um Modelo:** Para representar uma tabela users no banco de dados, por exemplo, você criaria um modelo chamado User. Abra o terminal e use o Artisan para gerar o modelo:


```bash
php artisan make:model User
```

Este comando cria um novo arquivo de modelo em /app/Models/User.php. Por padrão, o Eloquent espera que o nome da tabela seja a versão plural do nome do modelo (ou seja, users para o modelo User).

### Operações Básicas com o Eloquent

O Eloquent ORM permite realizar uma ampla variedade de operações no banco de dados de maneira simples e expressiva.

**Inserir Dados:** Você pode criar uma nova instância do modelo, definir seus atributos e salvar no banco de dados.

```php
$user = new User();
$user->name = 'Novo Usuário';
$user->email = 'email@exemplo.com';
$user->save();
```

**Atualizar Dados:** Localize um registro existente, altere seus atributos e salve.

```php
$user = User::find(1); // Encontra o usuário com id 1
$user->email = 'novoemail@exemplo.com';
$user->save();
```

**Deletar Dados:** Apagar um registro é tão simples quanto chamá-lo e deletá-lo.

```php
$user = User::find(1);
$user->delete();
```
**Consultar Dados:** O Eloquent fornece métodos intuitivos para consultas, como encontrar um registro pelo ID ou buscar todos os registros de uma tabela.

```php
$user = User::find(1); // Encontra um único usuário por ID
$users = User::all(); // Recupera todos os usuários
```

### Relacionamentos

O Eloquent também suporta a definição de relacionamentos entre modelos, como **hasOne**, **hasMany**, **belongsTo**, e **belongsToMany**. Por exemplo, se um usuário pode ter muitos posts, você definiria uma relação **hasMany** no modelo User.

```php
public function posts()
{
    return $this->hasMany(Post::class);
}
```

E no modelo Post, você definiria uma relação belongsTo para vinculá-lo ao usuário.

```php
public function user()
{
    return $this->belongsTo(User::class);
}
```

## Conclusão

O Eloquent ORM do Laravel simplifica a interação com bancos de dados através de uma abordagem orientada a objetos. Aprender a utilizar eficazmente o Eloquent permitirá que você desenvolva funcionalidades relacionadas a banco de dados em suas aplicações de forma rápida e com menos código.

No próximo capítulo, exploraremos as Migrações e Seeders, ferramentas que o Laravel oferece para versionar a estrutura do banco de dados e alimentá-lo com dados de teste ou iniciais.

Encorajo você a experimentar com o Eloquent, criando modelos para suas tabelas, realizando operações **CRUD (Criar, Ler, Atualizar, Deletar)** e definindo relacionamentos entre eles. Esta prática irá solidificar seu entendimento e habilidade no uso do Eloquent ORM.
