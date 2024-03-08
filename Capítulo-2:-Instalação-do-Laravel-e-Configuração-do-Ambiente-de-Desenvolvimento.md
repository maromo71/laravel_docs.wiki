## Capítulo 2: Instalação do Laravel e Configuração do Ambiente de Desenvolvimento

Antes de começarmos a desenvolver com Laravel, precisamos configurar nosso ambiente de desenvolvimento. Este capítulo guiará você através do processo de instalação do Laravel e da configuração do Laravel Sail, que é uma ferramenta simples para gerenciar o ambiente de desenvolvimento Docker do Laravel.

## Pré-requisitos
* PHP (^7.3 ou ^8.0) instalado em sua máquina.
* Composer, o gerenciador de dependências para PHP.
* Docker, caso você opte por usar o Laravel Sail para o ambiente de desenvolvimento.

## Instalando o Laravel

### Via Laravel Installer

Primeiro, você pode optar por instalar o Laravel através do Laravel Installer para uma experiência mais rápida e direta. Abra seu terminal e execute o seguinte comando:

```
composer global require laravel/installer
```
Após a instalação, você pode criar um novo projeto Laravel usando o Laravel Installer:

```
laravel new nome_do_projeto
```

### Via Composer Create-Project

Alternativamente, você pode usar o Composer para criar um novo projeto Laravel. Isso pode ser útil se você ainda não tem o Laravel Installer. No seu terminal, execute:

```
composer create-project --prefer-dist laravel/laravel nome_do_projeto
```

### Configurando o Laravel Sail
Laravel Sail é uma interface de linha de comando leve para interagir com o ambiente de desenvolvimento Docker do Laravel. Com o Sail, você pode facilmente iniciar um ambiente de desenvolvimento Docker sem a necessidade de instalação e configuração manual de software no seu sistema.

### Iniciando com Sail

Para projetos novos, o Laravel Sail já está incluído como dependência. Para um projeto existente, você pode adicionar o Laravel Sail executando o seguinte comando no diretório do seu projeto:

```
composer require laravel/sail --dev
```

Em seguida, publique o arquivo Docker Compose do Sail usando o comando Artisan:

```
php artisan sail:install
```

Após a instalação, inicie o Sail com:

```
./vendor/bin/sail up
```

Este comando construirá os contêineres Docker necessários e iniciará seu ambiente de desenvolvimento. Você poderá acessar seu aplicativo Laravel em http://localhost.

#### Usando Sail para tarefas comuns

O Laravel Sail simplifica várias tarefas de desenvolvimento e manutenção, permitindo que você execute comandos Artisan, Composer, e npm dentro do seu ambiente Docker. Por exemplo, para executar uma migração de banco de dados, você usaria:

```
./vendor/bin/sail artisan migrate
```

## Conclusão
Parabéns! Você configurou com sucesso o ambiente de desenvolvimento Laravel usando o Laravel Sail. Agora você está pronto para começar a desenvolver sua aplicação Laravel. No próximo capítulo, exploraremos a estrutura de diretórios do Laravel, ajudando você a entender como os aplicativos Laravel são organizados.


Fique à vontade para experimentar e explorar seu novo ambiente de desenvolvimento Laravel. A prática é essencial para se familiarizar com o framework e suas poderosas funcionalidades.