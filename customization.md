# Customization

## Homepage

Strehler homepage is _empty_. Every function is in the topbar so nothing where added in the page.   
[Here](http://search.cpan.org/~cymon/Strehler/lib/Strehler/Dancer2/Plugin.pm) is describe a simple way to customize it.

## Extra elements

One of the most powerful features of Strehler is the possibility to add new entities besides Articles and Images very quickly. Once added, the user will be able to manipulate them as the standard ones, with the same interface.
See the [extra entity tutorial](extra-entity-tutorial) to see how to do it.

## Strehler::FormFu::Element::EntitySelect 

[here](http://search.cpan.org/~cymon/Strehler/lib/Strehler/FormFu/Element/EntitySelect.pm) for its documentation on CPAN.

If you want in your form a select populated with the elements from an entity managed by Strehler you can use the EntitySelect, included in the project. Just add it to your form configuration YAML file as this:

```
- type: '+Strehler::FormFu::Element::EntitySelect'
  name: foreign
  element: Site::Element::Foreign
```

Element is the Element module of the entity you want.

## Hooks

Extending Strehler::Element to create new entities allow you to override every method of that class to fit your needs. In particular, you'll probably work a lot with the __get_form_data__ and the __save_form__ methods, if the logic of your data is more complicated than expected by Strehler.

There're also two hooks to make life easier. Think about a situation where you have an Entity Site::Element::Foo with an attribute _bar_. If you want it back from the get_basic_data or get_ext_data in a  shape different by what you have in your database, just define a *sub bar* in the class returning it the way you want it. A good example of this is the image field in the Strehler::Element::Article. *sub bar* will receive as arguments the value of the attribute (the one returned with no hook) and the language, if the attribute is multilanguage.  
If bar is a field elaborated from the form but not contained in the form, you can implement the logic to save it creating in your class a sub *save_bar* that returns what you want to save. Again, look at Strehler::Element::Article, save_slug method. In this case the hook receive the id of the object and the form object as input.

For more details look at the [MarkdownArticle tutorial](markdown-article)

## Strehler::Dancer2::Plugin

CPAN documentation ([here](http://search.cpan.org/~cymon/Strehler/lib/Strehler/Dancer2/Plugin.pm))

You could need to extend admin routes for many reasons: to rewrite an add/edit route that is not managed well by standard behaviour, to keep in the hands of the admin pages  and functionalities other than the ones offered by Strehler itself.

To do this you just need to create an app including Strehler::Dancer2::Plugin, a Dancer2 plugin shipped with all the other code and already used by Strehler::Admin.
The plugin will:

* put all your routes under /admin prefix.
* set layout to Strehler layout, giving you Strehler header and footer in every page.
* check that only logged user can see your pages.

To use Strehler layout in your App this layout must be imported.

Type

       strehler layout

under the root directory of your Dancer2 app before start developing Strehler Admin pages.