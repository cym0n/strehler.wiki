Developing the frontend for your site based on Strehler you'll need to access contents produced using Strehler backend. To do so the right way, most important classes you've to learn to use are Strehler::Element and Strehler::Meta::Category.

## Strehler::Element APIs

Element module contains all the needed logic to retrieve information inserted with Strehler backend. This is the class standard entities (Articles and Images) inherit from and the one used also to create non-standard entities.

Go to [its documentation](https://github.com/cym0n/strehler/blob/master/src/lib/Strehler/Element.pod) to read how it works.

## Strehler::Meta::Category APIs

Categories are the easiest way to organize your contents so, when you'll display them, probably you'll use some category logic to choose where show what.

Go to [its documentation](https://github.com/cym0n/strehler/blob/master/src/lib/Strehler/Meta/Category.pod) to read how it works.
