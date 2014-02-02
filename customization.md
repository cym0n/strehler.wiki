# Customization

## Homepage

Strehler homepage is _empty_. Every function is in the topbar so nothing where added in the page. 
However, Strehler gives to the user the opportunity to customize it. If you add to your project a __strehler-home.tt__ file under your _/views_ root directory that template will be rendered instead of the empty page. 

## Extra elements

One of the most powerful features of Strehler is the possibility to add new entities besides Articles and Images very quickly. Once added, the user will be able to manipulate them as the standard ones, with the same interface.
See the [extra entity tutorial](extra-entity-tutorial) to see how to do it.

## HTML::FormFu::Strehler::EntitySelect

If you want in your form a select populated with the elements from an entity managed by Strehler you can use the EntitySelect, included in the project. Just add it to your form configuration YAML file as this:

```
- type: Strehler::EntitySelect
  name: foreign
  element: Site::Element::Foreign
```

Element is the Element module of the entity you want.
