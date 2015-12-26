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


###Chubby modules
A Chubby module is a set of files consistently organized into a predefined directory structure. A module's root directory gives name to the module itself: 

    Modules
        Main

Inside the module's root directory there must exist at least one file, named as the module and having the `Module` suffix, as so: 

    Modules
        Main
            MainModule.php

This is called the module's class and it must extend `Chubby\Module`. During module initialization in `Chubby\App::run()` the `Chubby\Module::init()` method is called for each module. We must implement that method and create there our Slim routes:

    // Using the slim object.
    $slim = $this->app->getSlim();
    $slim->get( '/', function( $request, $resposne) {
        // do stuff
        return $response
    });


Although the above code is correct and works, Chubby proposes to leave closures aside and move the controller logic to controller classes. 
Since this very briefly documented, you may have overlooked that Slim allows for an alternative form of passing a callable to the router as a string having the form `Class:method`. 
Chubby proposes to locate all our controllers under the directory `APP_PATH/Modules/TheModule/Controllers`. For instance, to attend the home route above we could do:

    // Using the slim object.
    $slim = $this->app->getSlim();
    $slim->get( '/', '\\ChubbyApp\\Modules\\Main\\Controllers\\HomeController:get');

Our application's tree structure would therefore look like this so far

    my-app-root
        Modules
            Main
                MainModule.php
                Controllers
                    HomeController.php


And then inside `HomeController.php`

    public function get( ServerRequestInterface $request, ResponseInterface $response )
    {
        $body = $response->getBody();
        $body->write( "Hello Chubby World!" );
        return $response->withBody( $body );
    } 

Chubby also provides a few wrapper methods inside `Chubby\Module` that allow for more compact syntax, so the route above could also be defined as this: 

    $this->get( '/', '\\Controllers\\HomeController:get');

Note that in this case we are not using the Slim object but a module's method `$this->get()`. There are wrappers for `get()`, `post()`, `put()`, `delete()`, `patch()`, `options()`, `any()` and `group()`. 

Chubby can go this far because it is possible to provide the wrappers mentioned above without touching Slim's core. However, that is as far as it can go, for instance: **imagine that we wanted to add a route middleware**: 

    $this->get( '/', '\\Controllers\\HomeController:get')
        ->add( '\\ChubbyApp\\Modules\\Main\\Controllers\\HomeController:middle' );

Chubby can't provide a wrapper for that `add()` method since that happens inside Slim's core code. However, we could avoid having to type the fully qualified namespace using `Chubby\Module::resolveCallable()`: 

    $this->get( '/', '\\Controllers\\HomeController:get')
        ->add( $this->resolveCallable('Controllers\\HomeController:middle') );

As a matter of fact, that is the method used by the wrappers to convert the short mode `Controllers\HomeController:get` to the fully qualified form that Slim is capable to understand. 


Before all this though, each module has an opportunity to inject settings or services into the container that will ultimately be passed to the Slim application's constructor. We do in the module's `Chubby\Module::onLoad()` method like this: 

    public function onLoad( \Slim\Container $container )
    {
        $container['var'] = 'value';
    }


-- THIS IS WORK IN PROGRESS --