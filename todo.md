# TODO

Strehler can be used for projects of many scales.

This doesn't mean that Strehler is completed, a lot of work is still to do and i'm writing this page also to see if someone wants to help.

## Appearance

Strehler backend is horrible to see. Twitter Bootstrap helped my poor webdesign abilities, but it's still an ugly interface. I really need someone to take its css/html and write it in a better shape.

## HTML::FormFu::Model::DBIC... or not?

At this time, adding a new entity means writing by hand the form that will manage it. A smarter approach is needed. [HTML::FormFu::Model::DBIC](http://search.cpan.org/~cfranks/HTML-FormFu-Model-DBIC-1.02/lib/HTML/FormFu/Model/DBIC.pm) could help but i'm not sure. Create forms starting from DBIC models could be useful, but Strehler has also its own logic (as for categories) so it's probably cleaner write the introspection of the model from scratch and add what we need.

## RESTful APIs

Every modern framework is used to generate RESTful API, so why don't give them with an automatic mechanism as we already do with CRUD?

## Search

Strehler has a search box in the admin interface, it's just a like on some fields. Should I implement something smarter? I'm not thinking about the backend where the like is enough, but something optimized for the frontend could help.

## Cleaner helpers

I tried to implement few sites using Strehler and I still think that writing code using Strehler API is still a bit messed up. I'd like to have cleaner helpers so that custom code can be written in an elegant way. 

## Scripter custom elements

I tried to make custom elements procedure as slim as possible, but it's not enough. A script to make instantly a DB table a Strehler class could be useful...