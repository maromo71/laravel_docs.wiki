## Capítulo 3: Estrutura de Diretórios do Laravel

A estrutura de diretórios do Laravel é projetada para ser intuitiva e flexível, facilitando a organização do seu código de maneira lógica e eficiente. Vamos dar uma olhada nas principais pastas e arquivos que você encontrará em um projeto Laravel padrão.

`/app`

Esta é uma das pastas mais importantes do seu projeto Laravel. Ela contém o código-fonte da sua aplicação, incluindo modelos (Models), controladores (Controllers) e políticas de autorização (Policies). A pasta /app é organizada da seguinte forma:

`/Models`

Contém os modelos Eloquent, que são sua principal abstração para interagir com o banco de dados.

`/Http:`

Abriga os controladores (Controllers), que lidam com as requisições HTTP, e middlewares, que são camadas intermediárias que filtram e processam as requisições antes e depois de chegarem aos controladores.

`/config`

Contém arquivos de configuração para diferentes aspectos do seu aplicativo Laravel, como banco de dados, serviços de e-mail, sistemas de fila e mais. Estes arquivos são facilmente acessíveis e editáveis, permitindo que você ajuste o comportamento do seu aplicativo conforme necessário.

`/database`

Esta pasta contém suas migrações de banco de dados, modelos de fábrica para a geração de dados de teste (Factories) e seeds, que permitem popular seu banco de dados com dados iniciais para desenvolvimento e teste.

`/migrations` 

As migrações são como controle de versão para seu banco de dados, permitindo que você modifique e compartilhe a estrutura do banco de dados de forma fácil.

`/factories:`

As fábricas são usadas para definir como seus modelos Eloquent devem ser gerados quando você precisa criar vários registros para testes ou seeders.

`/seeds:`

Os seeders permitem que você alimente seu banco de dados com dados iniciais após a migração.

`/public`

O diretório público (/public) é a raiz do seu aplicativo web. Ele contém o arquivo index.php, que é o ponto de entrada do seu aplicativo Laravel, além de arquivos de assets como imagens, JavaScript e CSS.

`/resources`

Aqui, você encontrará seus arquivos de views (Blade templates), arquivos de idiomas para internacionalização e seus arquivos raw de assets que serão processados pelo Laravel Mix.

`/views:`

As views contêm o HTML do seu aplicativo, que pode ser gerado dinamicamente usando o sistema de template Blade.

`/lang:`

Contém arquivos de tradução para suportar múltiplos idiomas no seu aplicativo.

`/routes`

Laravel maneja as rotas da aplicação de maneira muito simples. Neste diretório, você encontrará os arquivos de rota, que definem as URLs do seu aplicativo e seus correspondentes controladores.

`web.php:`

Contém rotas para sua interface web.

`api.php: `

Usado para definir rotas de API.

`/storage`

Este diretório é usado para armazenar logs, sessões, e arquivos gerados pelo framework e pelos usuários. É subdividido em várias pastas, incluindo /app, /framework e /logs.

`/tests`

Aqui você colocará seus testes unitários e de feature. Laravel é construído com testes em mente, e esta pasta vem configurada para usar o PHPUnit.

### Conclusão
A estrutura de diretórios do Laravel é projetada para oferecer um equilíbrio perfeito entre funcionalidade e simplicidade. Familiarizar-se com esta estrutura é fundamental para o desenvolvimento eficiente de aplicações Laravel. No próximo capítulo, mergulharemos no mundo das rotas e views, explorando como Laravel lida com as requisições HTTP e renderiza o conteúdo da web.

Com esse conhecimento, você estará bem equipado para começar a organizar e desenvolver sua aplicação Laravel de forma eficaz. Mantenha este guia por perto à medida que avança em seu projeto, e sinta-se à vontade para explorar e experimentar dentro desta estrutura conforme você se torna mais confortável com o Laravel.