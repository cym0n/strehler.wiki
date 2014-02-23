# Configuration

Installation of Strehler could be a lot of work, but its configuration is just fun!

Pulling down the Strehler project you fetched also the directory **example** containing a file named **config.yml.strehler**. In it there're all the lines you can add to your config.yml to configure Strehler. Let's see it:

```
Strehler:
    admin_secured: 0
    languages: ['it', 'en']
    default_language: 'it'
    timezone: 'Europe/Rome'
    extra_menu: [...]
```

* admin_secured: with 0 can turn off the login in the backend. You should use this configuration only for development purpose, never in production.
* languages: all the managed languages. For every language Strehler will ask multilanguage data on element creation.
* default_language: the default language
* timezone: timezone that will be used to display timestamp columns
* extra_menu: the extra_menu part will have a section by itself.

### Note aboute timezone

Strehler saves datetime data in UTC and than displays it using the cofigurated timezone. Best practice to manage time data is:

* Use datetime type for database fields
* Use DateTime inflator in forms
* When you write a custom save of a form field remember to save the datetime object with timezone UTC
