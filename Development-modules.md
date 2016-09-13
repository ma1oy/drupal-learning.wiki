|Name|Version|Install|Requirements|Description|
|----|:-----:|:-----:|------------|:---------:|
|<a name="chaos-tools"></a>[Chaos tools](https://www.drupal.org/project/ctools)|[7.x-1.10](https://www.drupal.org/project/ctools/releases/7.x-1.10)|[tar.gz (420.12 KB)](https://ftp.drupal.org/files/projects/ctools-7.x-1.10.tar.gz) / [zip (647.63 KB)](https://ftp.drupal.org/files/projects/ctools-7.x-1.10.zip)|-|[>>>](#chaos-tools-description)
|[Elysia Cron](https://www.drupal.org/project/elysia_cron)|[7.x-2.2](https://www.drupal.org/project/elysia_cron/releases/7.x-2.2)|[tar.gz (42.43 KB)](https://ftp.drupal.org/files/projects/elysia_cron-7.x-2.2.tar.gz) / [zip (49.52 KB)](https://ftp.drupal.org/files/projects/elysia_cron-7.x-2.2.zip)|-|
|[Relation](https://www.drupal.org/project/relation)|[7.x-1.0](https://www.drupal.org/project/relation/releases/7.x-1.0)|[	tar.gz (69.79 KB)](https://ftp.drupal.org/files/projects/relation-7.x-1.0.tar.gz) / [zip (94.06 KB)](https://ftp.drupal.org/files/projects/relation-7.x-1.0.zip)|-|[>>>](#relation-description)

# <a name="chaos-tools-description"></a> Chaos tools
This suite is primarily a set of APIs and tools to improve the developer experience. It also contains a module called the Page Manager whose job is to manage pages. In particular it manages panel pages, but as it grows it will be able to manage far more than just Panels.

For the moment, it includes the following tools:

- Plugins -- tools to make it easy for modules to let other modules implement plugins from .inc files.
- Exportables -- tools to make it easier for modules to have objects that live in database or live in code, such as 'default views'.
- AJAX responder -- tools to make it easier for the server to handle AJAX requests and tell the client what to do with them.
- Form tools -- tools to make it easier for forms to deal with AJAX.
- Object caching -- tool to make it easier to edit an object across multiple page requests and cache the editing work.
- Contexts -- the notion of wrapping objects in a unified wrapper and providing an API to create and accept these contexts as input.
- Modal dialog -- tool to make it simple to put a form in a modal dialog.
- Dependent -- a simple form widget to make form items appear and disappear based upon the selections in another item.
- Content -- pluggable content types used as panes in Panels and other modules like Dashboard.
- Form wizard -- an API to make multi-step forms much easier.
- CSS tools -- tools to cache and sanitize CSS easily to make user-input CSS safe.

# <a name="relation-description"></a>Relation
Relation is an API module and storage model for both simple and the most complex relations between entities. The module can handle both directional and symmetrical relations very well.

Relations are entities and can therefore have fields. This makes Relation the most flexible and powerful relation model out there. (Still, using Relation with anything but the default SQL storage will not work in most cases.)