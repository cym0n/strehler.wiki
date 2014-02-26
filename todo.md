# TODO

From its still-not-released version 1.0.0 Strehler can be used for projects of many scales.

This doesn't mean that Strehler is completed, a lot of work is still to do and i'm writing this page also to see if someone wants to help.

## Appearance

Strehler backend is horrible to see. Twitter Bootstrap helped my poor webdesign abilities, but it's still an ugly interface. I really need someone to take its css/html and write it in a better shape.

## HTML::FormFu::Model::DBIC... or not?

At this time, adding a new entity means writing by hand the form that will manage it. A smarter approach is needed. [HTML::FormFu::Model::DBIC](http://search.cpan.org/~cfranks/HTML-FormFu-Model-DBIC-1.02/lib/HTML/FormFu/Model/DBIC.pm) could help but i'm not sure. Create forms starting from DBIC models could be useful, but Strehler has also its own logic (as for categories) so it's probably cleaner write the introspection of the model from scratch and add what we need.

## RESTful APIs

Every modern framework is used to generate RESTful API, so why don't give them with an automatic mechanism as we already do with CRUD?

## Release

Strehler is not a CPAN package. It could be, but i'm not sure it would be the right way to do things. Main problem is that Strehler needd a database configuration that CPAN can't do, i can't think about it as just a package.
Second problem is i haven't a test suite about it. (yes, i'm a bad boy).
So thinking about the release process for the system (a one-shot script to do all the install operations could be useful too) is here in the TODO list.

## Search

Strehler needs search tools. A search tool must be implemented on the list views in standard entities, one, configurable, should go in the list views of custom entities and probably it would be good to have something easy piece of code to call developing the frontend.
Obviously a LIKE on text fields would be the easy to implement, but i'd like to find some library to do it in a smarter way.

## Cleaner helpers

I tried to implement few sites using Strehler and I still think that writing code using Strehler API is still a bit messed up. I'd like to have cleaner helpers so that custom code can be written in an elegant way. 