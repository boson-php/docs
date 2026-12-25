# Container

The component provides a service container divided into layers with different
lifetimes. For example, one service can exist in a single instance for the
whole application, while another one is created separately for each window.

It is based on the [Symfony DependencyInjection](https://symfony.com/doc/current/components/dependency_injection.html)
component, so autowiring, tags, decoration and compiler passes work the same way
as in any [Symfony application](https://symfony.com/doc/current/service_container.html).

> This component is not included by default in the `boson-php/runtime`
> and must be installed separately.
{.warning}


## Installation

Via [Composer](https://getcomposer.org/doc/01-basic-usage.md#installing-dependencies):

```bash
composer require boson-php/container
```

**Requirements:**

* `PHP ^8.4`
* `symfony/dependency-injection ^7.4|^8.0`


## Usage

A layer is a named set of services with its own lifetime. All layers are
described in the same configuration file: the services of the root layer as
usual, and the rest inside the `layer@<name>` sections.

```yaml
# config/services.yaml
services:
  # One instance for the whole application
  App\Database:
    public: true

layer@window:
  services:
    # One instance for each window
    App\Title:
      public: true

layer@webview:
  services:
    # One instance for each webview
    App\Page:
      public: true
```

The layers must also be added to the `LayeredContainerBuilder`, which builds
a factory of containers.

```php
use Boson\Component\Container\LayeredContainerBuilder;

$factory = new LayeredContainerBuilder([__DIR__ . '/config/services.yaml'])
    ->withAddedLayer('window')
    ->withAddedLayer('webview', parent: 'window')
    ->build();

$global  = $factory->root;
$window  = $factory->create('window');
$webview = $factory->create('webview', $window);

$global->get(App\Database::class); // The service of the application
$window->get(App\Title::class);    // The service of this window
$webview->get(App\Page::class);    // The service of this webview
```

> You can use any layer names except `root`, which is reserved for the root
> layer. The component does not associate them with the windows and webviews of
> the application.
{.note}


## Layers

The layers form a tree. Each layer sees its own services and the services of
all layers above it.

```mermaid
flowchart LR
    root --> window
    window --> webview
```

A service of the upper layer is the same object in all nested containers.

```php
// The same title of the window
$webview->get(App\Title::class) === $window->get(App\Title::class); // true

// Another window has its own title
$another = $factory->create('window');
$another->get(App\Title::class) === $window->get(App\Title::class); // false
```

A `webview` service may depend on a `window` service, but not vice versa. If a
service requires another one from the layer below, the build will fail with
an error.

> The same applies to tags. A collection of tagged services in the root layer
> does not include services of the `window` layer, since there may be several
> windows or none at all.
{.warning}

### Replacing Services

A service of the upper layer cannot be declared again in the nested one. To
replace it, use [decoration](https://symfony.com/doc/current/service_container/service_decoration.html).
The replacement is visible only in this layer and the layers nested in it.

```yaml
layer@window:
  services:
    App\WindowDatabase:
      decorates: App\Database
```

> When registering classes using the `resource` option, keep the classes of
> different layers in different directories, or use the `exclude` option.
{.note}


## Creating Containers

The root container is created together with the factory and is available in the
`$root` property. All others are created using the `create()` method.

The second argument is a container of the layer specified as `parent` in the
builder. It can be omitted only if the parent is the root layer.

```php
$window = $factory->create('window');

$factory->create('webview', $window); // OK
$factory->create('webview');          // Error: the "window" container is required
```

### External Objects

Objects created outside the container are passed in the `services` argument.
They must be declared as [synthetic](https://symfony.com/doc/current/service_container/synthetic_services.html)
services.

```yaml
layer@window:
  services:
    Boson\Window\Window: { synthetic: true }
```

```php
$window = $factory->create('window', services: [
    $app->window,
]);
```

The class of the object is used as the service identifier. If the identifier is
different, specify it as a key.

```php
$window = $factory->create('window', services: [
    'app.window' => $app->window,
]);
```


## Lifetime

The container is freed together with its services when there are no more
references to it. The root one exists as long as the factory or any container
created by it.

> Store the container itself, not just the services received from it. If the
> container is destroyed, its services may stop working correctly.
{.warning}

To free the container immediately, use the `dispose()` method. The containers
nested in it will also be freed, while the services of the upper layers will not
be affected.

```php
$window->dispose();

$window->isDisposed;  // true
$webview->isDisposed; // true

$window->get(App\Title::class); // Error: the container has been disposed
```


## Configuration

You can pass several configuration files, both YAML and PHP, using absolute
paths. They are common to all layers.

```php
use Boson\Component\Container\LayeredContainerBuilder;

$builder = new LayeredContainerBuilder([
    __DIR__ . '/config/services.yaml',
    __DIR__ . '/config/services.php',
]);
```

The `layer@<name>` section may contain the same keys as the file itself,
including `parameters` and `imports`. The `_defaults` options of the file, except
for `bind`, are applied to it too. The parameters of the upper layers are also
available.

### PHP Files

An array has the same format as a YAML file.

```php
return [
    'services' => [
        App\Database::class => ['public' => true],
    ],
    'layer@window' => [
        'services' => [
            App\Title::class => ['autowire' => true, 'public' => true],
        ],
    ],
];
```

A function configures only the root layer by default. If it has the
`string $layer` parameter, it is called for each layer.

```php
use Symfony\Component\DependencyInjection\Loader\Configurator\ContainerConfigurator;

return static function (ContainerConfigurator $container, string $layer): void {
    if ($layer === 'window') {
        $container->services()
            ->set(App\Title::class)
                ->autowire()
                ->public();
    }
};
```

### Environments

The name of the environment is passed as the second argument. The `when@<env>`
and `layer@<name>` sections can be nested in any order.

```php
use Boson\Component\Container\LayeredContainerBuilder;

$builder = new LayeredContainerBuilder([
    __DIR__ . '/config/services.yaml',
], 'dev');
```

```yaml
layer@window:
  when@dev:
    parameters:
      app.title: 'Development'

when@dev:
  layer@webview:
    parameters:
      app.url: 'http://localhost:8080'
```

> As in Symfony, the `_defaults` options are not applied to the services
> declared inside the `when@<env>` section.
{.note}

### Configuration From Code

Each layer can be configured by a function that receives its Symfony
`ContainerBuilder`. It is called before the configuration files are loaded.

```php
use Boson\Component\Container\LayeredContainerBuilder;
use Symfony\Component\DependencyInjection\ContainerBuilder;

$factory = new LayeredContainerBuilder([__DIR__ . '/config/services.yaml'])
    ->withAddedLayer('window', configure: function (ContainerBuilder $container): void {
        $container->addCompilerPass(new App\WindowCompilerPass());
    })
    // The root layer is configured during the build
    ->build(configure: function (ContainerBuilder $container): void {
        $container->setParameter('app.directory', __DIR__);
    });
```

> Compiler passes, extensions and autoconfiguration rules affect only the layer
> in which they are registered.
{.note}


## Caching

By default, the containers are compiled in memory on every `build()` call. To
compile them only once, specify a directory for the compiled code.

```php
$factory = $builder->build(__DIR__ . '/var/cache');
```

After that, changes in the configuration have no effect until the directory is
deleted. During development, enable the debug mode to compile the containers on
every `build()` call.

```php
use Boson\Component\Container\LayeredContainerBuilder;

$builder = new LayeredContainerBuilder(
    files: [__DIR__ . '/config/services.yaml'],
    environment: 'dev',
    debug: true,
);
```

> Use a separate directory for each application and each environment.
{.warning}