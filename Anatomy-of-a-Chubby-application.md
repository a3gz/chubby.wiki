##Getting started

A typical Chubby application requires the `index.php` somewhere under the server's document root. I would recommend to read [Slim's documentation page about Web Servers](http://www.slimframework.com/docs/start/web-servers.html). 
It hast to be said that I'm building Chubby in a WAMP environment and I don't have plans to test it beyond that (other than LAMP of course). In this context, the next thing would be to create the `.htaccess` configuration file following the directions found in the above Slim documentation page.   

###index.php
The `index.php` file should be self explanatory, it contains mostly definitions to help Chubby find important files. The one piece that may need some brief comments is this: 

    \Chubby\AppFactory::getApp()->run(); 

Chubby uses a factory to create the main application. Note that here we are working with a Chubby\App object; Slim hasn't made it's entrance yet. 

Every application must have a root namespace. It is up to us to decide what would that be but if we say nothing, Chubby will use `ChubbyApp` by default.   
We can set our own namespace root via the `Chubby\App::run()` method as shown below.

    \Chubby\AppFactory::getApp()->run('ChubbyBlog'); 


###Chubby\AppFactory
The application factory `\Chubby\AppFactory::getApp()` returns a singleton instance of `Chubby\App`. 


###Chubby\App::run()
A Chubby application is organized as a set of modules. Each module resides in its own directory located under `APP_PATH/Modules/`. An application may have any number of modules but it must have at least one and it must be called `Main`. 

When `Chubby\App::run()` is invoked the modules are scanned and added to an array sorted by priority. Then, by order of priority they are initialized.

The `Main` module is the only one that will always have the highest priority; which is zero; and it is the only one allowed to have that priority. Other modules may declare themselves as having priority zero but they will be automatically forced to priority one instead.

During the loading process, modules have an opportunity to inject dependencies into the container that will ultimately be passed to `Slim\App`'s constructor. 
After all modules have been processed, the slim instance is created:

    $this->slim = new \Slim\App( $container );

Again: when this occurs, the `$container` variable has an instance of `Slim\Container` that has been populated by the modules. 

Having the Slim application object available the modules are initialized one by one, this time in order of priority. The first one will be -of course- `Main`.

The last thing that `Chubby\App::run()` does before returning is running the Slim application: 

    $this->slim->run();


### Modules

Information about modules has been moved to its own page: [Modules](https://github.com/a3gz/chubby/wiki/Modules).

