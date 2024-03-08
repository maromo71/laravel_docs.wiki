## Capítulo 5: Controladores e o Sistema de Templates Blade

Controladores e views são componentes essenciais na maioria das aplicações web, incluindo as construídas com Laravel. Neste capítulo, vamos aprender como extrair lógicas das rotas para controladores e como utilizar o sistema de templates Blade para criar views dinâmicas e reutilizáveis.

### Controladores
Controladores são classes que agrupam lógicas de tratamento de requisições relacionadas, tornando seu código mais modular e fácil de manter. Vamos criar um controlador básico.

#### Criar um Controlador: 

Abra seu terminal na raiz do projeto e execute o comando Artisan para criar um novo controlador chamado WelcomeController.

```bash
php artisan make:controller WelcomeController
```

#### Definir um Método no Controlador: 

Abra o arquivo WelcomeController.php localizado em /app/Http/Controllers e adicione um método chamado index.
```php
<?php

namespace App\Http\Controllers;

class WelcomeController extends Controller
{
    public function index()
    {
        return view('welcome', ['name' => 'Amigo']);
    }
}
```

#### Atualizar a Rota: 

Modifique a rota no arquivo `/routes/web.php` para usar o controlador.

```php
use App\Http\Controllers\WelcomeController;

Route::get('/', [WelcomeController::class, 'index']);
```

### O Sistema de Templates Blade

Blade é o poderoso sistema de templates do Laravel, que permite misturar HTML com código PHP de forma elegante. Vamos explorar alguns recursos do Blade, como layouts e componentes.

**Layouts Blade:** Layouts permitem que você defina um template base que pode ser herdado por outras views, evitando repetições de HTML, como cabeçalhos e rodapés.

#### Criar um Layout: 

Crie um arquivo `layouts/app.blade.php` em `/resources/views`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Laravel App</title>
</head>
<body>
    <header>
        <h1>Laravel Tutorial</h1>
    </header>

    <main>
        @yield('content')
    </main>

    <footer>
        Laravel ©2024
    </footer>
</body>
</html>
```

#### Usar o Layout na View: 

Atualize a view `welcome.blade.php` para estender o layout.
```html
@extends('layouts.app')

@section('content')
    <h2>Bem-vindo ao Laravel, {{ $name }}!</h2>
@endsection
```

**Componentes Blade:** Componentes são úteis para encapsular elementos de UI reutilizáveis. Você pode criar um componente para um botão, por exemplo.

#### Criar um Componente: 

Execute o comando Artisan.

```bash
php artisan make:component Button
```

#### Usar o Componente: 

Após definir a aparência do seu botão no arquivo do componente (localizado em `/resources/views/components`), você pode usá-lo em qualquer view.

```html
<x-button />
```

### Conclusão

Controladores ajudam a organizar a lógica de tratamento de requisições fora das rotas, enquanto o Blade oferece uma abordagem poderosa e flexível para criar layouts e componentes reutilizáveis. Com estes conceitos, você pode construir aplicações web mais sofisticadas e fáceis de manter.

No próximo capítulo, vamos mergulhar nos modelos e no Eloquent ORM, explorando como o Laravel facilita a interação com bancos de dados.

Não hesite em brincar com controladores e explorar mais funcionalidades do Blade. A prática é essencial para se tornar proficient no uso do Laravel.
