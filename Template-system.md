The template system proposed by Chubby favors reusable views by using a template file containing the page skeleton where views are inserted at render time.

In this context we would have a template file that would look something like this:

```html
    <html>
        <head>
        </head>

        <body>
            <header>
                <?php $this->render('header'); ?>
            </header>

            <div class="content">
                <?php $this->render('content'); ?>
            </div>

            <footer>
                <?php $this->render('footer'); ?>
            </footer>
        </body>
    </html>
```

We could have many template files to suit specific needs and choose which one to use somewhere in the controller but the important thing to note here is that this is a complete skeleton where we inset the different parts. Of course this is just one possible approach. 

Then, depending on the request being processed, we would pass specific views to the template. For instance, a possible view for the content could be: 

```php
    // hello.php 
    <p>Hello Chubby World!</p>
```

In the controller we would pass this view to the template like this: 

```php
    $this->template->importView('hello as content'); 
```

Here comes the thing about *reusable views*. We could for instance have another view:

```php
    // home.php
    <h1>Home</h1>
    <?php $this->render('hello'); ?>
```

And then in the controller: 

```php
    $this->template
        ->importView('home as content')
        ->importView('hello'); 
```

We are reusing the `hello.php` view. Since we are not importing portions of the template in any of the views, we are able to reuse them anywhere.  


**Where does the `$this->template` variable come from?**  
Lets remember that -as in plain Slim- from the route's closure we can access Slim's DI services implicitly as `$this->serviceName`. Although Chubby discourages closures in favor of controller methods, it tries its best to provide the same functionality so, from withing a controller we can also access Slim's DI implicitly, and that's what we're doing here.  

Where was this injected? As per Chubby proposal, it was very likely to be injected in `MainModule::onLoad()` method:

```php
    // Modules/Main/MainModule.php
    public function onLoad( \Slim\Container $container )
    {
        $container['template'] = new \Chubby\Template();
    }
```

## Placeholders   
Template placeholders are a way to put in the rendered page, content created in the views. 

The first thing to do is to decide where in the page we might need to inject content. From experience I know of two: the page header and after all content right above `</body>`: 

```html
    <html>
        <head>
            <chubby-styles>
        </head>
        <body>
            <!-- my content -->
            <chubby-scripts>
        </body>
    </html>
```
These two are so commonly used that they're built-in in Chubby out of the box; but we can add more if we need to. 

**chubby-styles** and **chubby-scripts**  
It is a recognized good practice to have all the styles definitions, via links or inline, inside the page's `<head>`. As for scripts references, it is suggested in many situations to locate them at the end of the document right before the closing `</body>` tag.   
One way to make sure that we will always have all our assets available is to stuff everything in the template file, even if many of them are needed only in one page. The other way is via **Chubby placeholders**.   

So we already declared the placeholders in the template file, now lets see a use case. 

Imagine that we have a Web site where many elements appear only in the home page. These elements are undoubtedly styled via CSS, so we need to make sure to have those links in the page `<head>`. But, these styles are only used in the home page so instead of adding the `<link>` tags in the template file we edit the `home.php` view and add content for the placeholders. Since we are at it, also lets assume that we have some javascript code that should only run in the home page.

```php
    // home.php
    <chubby-styles>
        <link rel="stylesheet" href="//styles-for-everybody/" media="screen" />
        <link rel="stylesheet" href="//styles-for-everybody/carousel.css" media="screen" />
    </chubby-styles>

    <h1>Home</h1>
    <?php $this->render('hello'); ?>

    <chubby-scripts>
        <script>
            alert('This shows up only in the home page!');
        </script>
    </chubby-scripts>
```

Now, when the home page is rendered, whatever content is inside the `<chubby-styles></chubby-styles>` block will be located in the page where the `<chubby-styles>` placeholder is. The same logic applies for the `<chubby-scripts>` placeholder. 

#### Custom placeholders
The two placeholders mentioned above are available out of the box; but we can add any placeholder we want via the `Chubby\Template::registerCustomPlaceholder()`. This method accepts the placeholder's name, and makes Chubby's view parser aware of it. Everything said about the two built-in placeholders applies to custom ones. 

