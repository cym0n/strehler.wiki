# What and why

## About Strehler

Perl world is full of good software that can be used for many things, but i think that there're very few tools that give you out-of-the-box components that you can just use while thinking about the features you care. This is really painfully in an environment like web, where a lot of people just seek something to install and use without problems.

Strehler is designed to give you a complete backoffice to administrate generic purpose objects on a website, so that you can create contents using it and then publish them on your site in the way you like.

I know, this definition could appear a little generic so let me clarify what Strehler **is not**:

* **Strehler is not** a complete product like [Wordpress](http://www.wordpress.com) or [Joomla!](http://www.joomla.it/). You'll see it can be used to manage articles and images. You'll see you can classify articles and images using categories and tags, but there's no frontend in this software that will display your contents. Strehler is just a backend.

* **Strehler is not** a smart representation of you database. [Django Admin](https://www.djangoproject.com/) was an inspiration for my work, but the result is very different. Streheler does many abstractions about its database giving you high-level features about manipulating contents and hiding low-level aspects about their structure. Also, at this point of development Strehler doesn't do any introspection on the models you use so it can't automatically generate forms or management functions. It can help you doing something similar in a very fast way, but it's a different tool.

* **Strehler is not** a framework. [Dancer2](http://search.cpan.org/~xsawyerx/Dancer2-0.11/lib/Dancer2.pm) is and I used it to create my piece of software. You decide to use Strehler because you already decided to use Dancer2 to design your website. After Strehler installation you keep all Dancer2 features and capabilities, you just add to them the ones coming with Strehler.

So, Strehler is just a backend where you can write and manage contents (texts and images), multilanguage contents if you need them. It's just one half of the site you're thinking about, but you can take that half as already done and work only on the other one.

## About Dancer2

I will not say too many words about [Dancer2](http://search.cpan.org/~xsawyerx/Dancer2-0.11/lib/Dancer2.pm). It's just one of the most smart and clever MVC framework written in perl on the stage today. I chose it as my framework when I want to write a site with perl, so I naturally wrote Strehler on top of it.

## About Giorgio Strehler

The name of the software is just a joke. [Giorgio Strehler](http://en.wikipedia.org/wiki/Giorgio_Strehler) was an important italian threatre director. I thought he was the right man to manage a Dancer! And remember that i'm italian, so I wanted a bit of italian pride in my project.