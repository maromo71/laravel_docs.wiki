## Capítulo 4: Rotas e Views no Laravel

O Laravel torna extremamente fácil e intuitivo definir rotas e retornar views. Vamos explorar como você pode configurar rotas básicas e retornar conteúdo HTML simples ou dados dinâmicos usando views.

### Definindo Rotas
Rotas no Laravel são definidas no diretório `/routes`. O arquivo web.php é onde você define as rotas que sua aplicação web irá responder. Vamos criar uma rota simples que responde ao URL raiz da nossa aplicação.

Abrir o arquivo de rotas: Navegue até `/routes/web.php` em seu projeto Laravel.

Definir uma rota básica:
```php
Route::get('/', function () {
    return 'Olá, mundo!';
});
```

Esta rota responde a solicitações HTTP GET para o URL raiz (`/`) e retorna a string "Olá, mundo!".

### Criando e Retornando Views

Views são usadas para separar a lógica da aplicação da apresentação do seu conteúdo. As views geralmente contêm HTML que será enviado ao navegador do usuário. Laravel usa o sistema de templates Blade para as views, que permite incorporar PHP de forma limpa e concisa.

#### Criar uma View: 

Vá para o diretório `/resources/views` e crie um novo arquivo chamado `welcome.blade.php`.

Adicionar conteúdo à View:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <h1>Bem-vindo ao Laravel!</h1>
</body>
</html>
```

#### Retornar a View na Rota: 

Modifique a rota que você definiu anteriormente para retornar esta view.

```php
Route::get('/', function () {
    return view('welcome');
});
```

#### Passando Dados para Views

Você pode passar dados da sua rota para a view, tornando seu conteúdo dinâmico.

#### Modifique a rota para passar um nome para a view:

```php
Route::get('/', function () {
    return view('welcome', ['name' => 'Amigo']);
});
```

#### Atualize a view para exibir o nome:
```html
<body>
    <h1>Bem-vindo ao Laravel, {{ $name }}!</h1>
</body>
```

Agora, quando você acessar o URL raiz da sua aplicação, verá "Bem-vindo ao Laravel, Amigo!".

### Conclusão

Você acabou de aprender como definir rotas básicas no Laravel e como criar e retornar views. Também viu como passar dados para essas views, permitindo que o conteúdo seja dinâmico. Com estas habilidades, você pode começar a construir a lógica de apresentação do seu aplicativo web Laravel.

No próximo capítulo, mergulharemos em Controladores e como eles podem ajudar a organizar melhor a lógica das suas rotas, além de introduzir mais funcionalidades do sistema de templates Blade.

Fique à vontade para experimentar com rotas e views, tentando diferentes tipos de conteúdo e passando diversos dados para as suas views. Experimentação é uma ótima maneira de aprender e se familiarizar com as capacidades do Laravel.