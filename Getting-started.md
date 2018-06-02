# Getting started

## Installation
Pour installer phpgone, vous avez besoin de composer.

```composer create-project bemang/phpgone```

Voila, c'est tout, le projet est déjà prêt ! (Executer cette commande pour être sur : ```./vendor/bin/robo creat:tmp-dir```

## Setup Routes
Les routes sont configurées dans le fichier de configuration app/config.php .
Celui-ci renvoie un array.

Voici un exemple de configuration de routes : 
```php
'routes' => [
        new Route('/', 'Demo\Show', 'index'),
        new Route('/doc', 'Demo\Show', 'doc')
    ]
```
Le premier paramètre d'une route est l'url, le deuxième est le controller qui prend en charge la route et le dernier est la méthode à executer.

Pour les url, il est possible de faire des urls comme cela : 
```'/blog/(:any)'```
```'/blog/(:num)'```

Les slugs sont disponibles dans la variable $_GET .($_GET['slug1],...)

## Setup controller
Les controllers sont des enfants de la classe **\phpGone\Core\BackController** .

On peut y ajouter une méthode setUp, qui est exécutée avant la méthode de la route.

Le rendu de vue est disponible de différente manière (php classique et twig): 
```php
Renderer::twigRender('Demo/index.twig', [], true);
Renderer::render('Demo/doc', []);
```

Le premier paramètre est la vue à rendre, le deuxième sont les données à passer et le troisème est l'activation du cache.

### Exemple
```php
namespace app\Controllers\Demo;

use phpGone\Renderer\Renderer;


class Show extends \phpGone\Core\BackController
{
    protected $mainView;

    public function setUp()
    {
        $this->mainView = 'Demo/index.twig';
    }

    public function index()
    {
        Renderer::twigRender($this->mainView, []);
    }

    public function doc()
    {
        Renderer::twigRender('Demo/index.twig', [], true);
        Renderer::render('Demo/doc', []);
    }
}
```
## Config
Dernier petit point, pour utiliser la configuration :) .

Vous pouvez définir de nouvelles clés pour la config dans **app/config.php**. Vous y accédez ainsi : 
```php
\bemang\Config::getInstance()->get('mykey');
```

Voici la configuration basique : 
```php
use phpGone\Router\Route;

return [
    'basePath' => '/', //base path for de application (better to no change)
    'routes' => [
        new Route('/', 'Demo\Show', 'index'),
        new Route('/doc', 'Demo\Show', 'doc')
    ], //Route de l'application
    'errorPage' => ['Error\Error', 'index'], //Page pour les erreurs 404
    'TwigExtensions' => [ //Extensions twig à charger pour le rendu
        phpGone\Renderer\TwigExtensions\UrlExtension::class,
        phpGone\Renderer\TwigExtensions\AssetsExtension::class
    ]
];
```