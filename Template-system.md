The template system proposed by Chubby favors reusable views by using a template file containing the page skeleton where views are inserted at render time.

In this context we would have a template file that would look something like this:

    <html>
        <head>
            <?php echo $this->styles(); ?>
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

            <?php echo $this->scripts(); ?>
        </body>
    </html>

We could have many template files to suit specific needs and choose which one to use somewhere in the controller but the important thing to note here is that this is a complete skeleton where we inset the different parts. Of course this is just one possible approach. 

Then, depending on the request being processed, we would pass specific views to the template. For instance, a possible view for the content could be: 

    // hello.php 
    <p>Hello Chubby World!</p>

In the controller we would pass this view to the template like this: 

    $template->importView('hello as content'); 

Here comes the thing about *reusable views*. We could for instance have another view:

    // home.php
    <h1>Home</h1>
    <?php $this->render('hello'); ?>

And then in the controller: 

    $template
        ->importView('home as content')
        ->importView('hello'); 

We are reusing the `hello.php` view. Since we are not importing portions of the template here, these views can fit any container.
