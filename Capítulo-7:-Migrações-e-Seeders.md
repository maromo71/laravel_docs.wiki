## Capítulo 7: Migrações e Seeders

### Migrações

Migrações são uma forma de versionar a estrutura do seu banco de dados, permitindo que você modifique e compartilhe a estrutura do banco de dados de maneira fácil e confiável. Com migrações, você pode criar, modificar e excluir tabelas e colunas diretamente de seu código Laravel.

**Criar uma Migração:** Para criar uma nova tabela users, você usaria o comando Artisan make:migration:

```bash
php artisan make:migration create_users_table --create=users
```

Este comando gera um arquivo de migração em /database/migrations com métodos up e down. O método up é usado para adicionar novas tabelas, colunas ou índices ao banco de dados, enquanto o down reverte o que foi feito pelo up.

**Escrevendo Migrações:** Abra o arquivo de migração gerado e defina a estrutura da tabela users no método up:

```php
Schema::create('users', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('email')->unique();
    $table->timestamps();
});
```

**Executando Migrações:** Para aplicar suas migrações ao banco de dados, execute:
```bash
php artisan migrate
```

### Seeders

Seeders são úteis para preencher o banco de dados com dados iniciais ou de teste. Isso é especialmente útil durante o desenvolvimento e para testes automatizados.

**Criar um Seeder:** Para criar um seeder para a tabela users, use o comando Artisan:

```bash
php artisan make:seeder UsersTableSeeder
```

**Escrevendo Seeders:** Abra o arquivo gerado em /database/seeders e use o Eloquent ou o Query Builder para inserir dados:

```php
DB::table('users')->insert([
    'name' => 'Nome do Usuário',
    'email' => 'email@exemplo.com',
]);
```

**Executando Seeders:** Para executar seus seeders e preencher o banco de dados, utilize:

```bash
php artisan db:seed --class=UsersTableSeeder
```

Ou, para executar todos os seeders disponíveis:

```bash
php artisan db:seed
```

## Conclusão

Migrações e Seeders são ferramentas essenciais no desenvolvimento com Laravel, permitindo que você mantenha a estrutura do seu banco de dados e dados de teste ou iniciais versionados juntamente com seu código. Isso facilita a colaboração em equipes e a implantação de seu aplicativo em diferentes ambientes.

No próximo capítulo, abordaremos Autenticação, demonstrando como utilizar as funcionalidades do Laravel para implementar sistemas de login e registro em suas aplicações.

Praticar a criação de migrações e seeders é crucial para entender como o Laravel gerencia o banco de dados. Experimente criar diferentes estruturas de tabelas e povoá-las com dados utilizando as técnicas aprendidas.