#Chubby
Adding some fat to [Slim Framework](http://www.slimframework.com/).

Chubby is a wrapper for [Slim Framework](http://www.slimframework.com/) that proposes a way to organize the code in re-usable modules.  

The main goals are:

* **Slim at core**. The very first and important goal is to take advantage of Slim's power and versatility while staying out of its way. Chubby proposes one way to organize the source code and provides one solution to some common tasks, but at the end we are always dealing directly with Slim. 

* **Modules**. The source files are organized as a set of semi-self-contained modules. Each module contains its own controllers, models, views, client-side controllers and specific assets as well as middleware and any other source of callables. Chubby modules can be application specific therefore exist under `APP_PATH/Modules` or composer packages distributed as `vendor/package-name`. Check the [Modules](https://github.com/a3gz/chubby/wiki/Modules) page to know more about this.

* **Built-in template system**. In this context a *template system* is how we assemble a Web page. This has nothing to do with template engines like twig or smarty. A Chubby template is a php file that defines the HTML container where the views are injected. Check the [Template System](https://github.com/a3gz/chubby/wiki/Template-system) page to know more about this.

* **Localization**. Not every Web site needs to support many languages, but when you live in a bilingual country you become very aware of the value of a simple, ready-to-go localization system that is SEO-aware. Chubby proposes a system for adding localization seamlessly into any application (Distributed as a separate package: [Chubby Locale](https://github.com/a3gz/chubby-locale)).