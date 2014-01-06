So you decided to use Strehler. It's time for you to discover that installation could be a little tricky...

Unfortunately at this time there's not a one-click installation for Strehler. I'm thinking a lot about how to make it smart, but i'm encountering some problems. You can't just get Strehler from CPAN because i'm not sure that the software i create is suitable for a CPAN package. It's... a collection of things, it was designed as a proto-dancer site that you can expand to make it complete. As you can see the project has a structure very similar to the one of a Dancer2 project because... IT IS a Dancer2 project... well, pieces of it.
Other than that, Strehler needs a database structure that you have to create for it. But let us see the procedure step by step.

## Requirements

* **Dancer2**: obviously,  _0.11 version_ or superior.
* **Dancer2::Plugin::DBIC**: we'll work with databases...
* **HTML::FormFu**: we'll work also with forms...
* **Authen::Passphrase::BlowfishCrypt**: for backend authentication

## Software installation

Just fetch the Strehler project from the github repository. Then copy all the directories from under the src directory in your Dancer2 project. Strehler is designed to be self-contained so nothing of what you'll copy will overwrite something written by you. Just remember that in many cases (forms, views...) strehler elements are in the admin subdirectory.

In my projects, the Dancer2 site starts always from src directory, so I can easly manage Strehler software using git. I just add the Strehler repository as a remote named strehler and when I want to update things I just do **git pull strehler master**. As I said, nothing from the Strehler software should be changed working on the site, after installation, so there's no risk of overlap between site work and strehler work.

## Database init

Database connection is done via Dancer2, so you can use every database Dancer2 can manage. In the SQL directory you can find SQL scripts to create Strehler tables. THe only script you need is the **INIT_STREHLER.sql** script. It's just the concatenation of all the other scripts you find in the directory (done using the little **single_script.sh** script). Launching it is like launching all the scripts needed in the right order (the right order is obviously the one give by scripts names 001_... 002_...)

SQL scripts are written looking for a MySQL server. They have no indexes so you can use them also with a MyISAM engine (problems come with this, we'll talk about them soon).

## Admin user

There's just one more script to launch, not added to the project for security reasons.
In the scripts directory you'll find a perl script **create_admin.pl**. Launch it wherever you like, it's only requirement is Authen::Passphrase::BlowfishCrypt, so make sure it's available. After inserting your preferred admin password, the script will generate a SQL insert. Putting it in your database will give you an admin user (username: admin) to use to enter the Strehler backend. Using that, you can create all the other users you like.

Problem launching the create_admin.pl script?

This insert:

```
INSERT INTO USERS (USER, PASSWORD_HASH, PASSWORD_SALT, ROLE) 
VALUES ('admin', 'SnbwVypRtNBehDfZrMMUKEIVfCEDZcW', 
'AdFvGp4nXVVfj984NWlYI.', 'admin');
```

will create a user admin with password admin. CHANGE THE PASSWORD AT YOUR FIRST LOGIN.

## DBIx::Class models

After tables creation you need to create the DBIx::Class models to manage them. Fastest way is to use [DBIx::Class::Schema::Loader](http://search.cpan.org/~ilmari/DBIx-Class-Schema-Loader-0.07038/). This is the very standard way I dump the schema:

```
dbicdump -o dump_directory=. -o components='["InflateColumn::DateTime"]' Site::SiteDB dbi:mysql:database=dbname dbuser dbpassword
```

This IS NOT enough.
As I said SQL scripts don't carry any index so no relationships will be created by the schema loader.
BUT relationships are used by Strehler... so you have to add them to the models...

(remember! Change all the Site::SiteDB occurrences with your project namespace)

In the Article.pm:

```
__PACKAGE__->has_many(
  "contents",
  "Site::SiteDB::Result::Content",
  { "foreign.article" => "self.id" },
  { cascade_copy => 0, cascade_delete => 0 },
);

__PACKAGE__->belongs_to(
  "category",
  "Site::SiteDB::Result::Category",
  { id => "category" },
  {
    is_deferrable => 1,
    join_type     => "LEFT",
    on_delete     => undef,
    on_update     => undef,
  },
);
```

In the Category.pm

```
__PACKAGE__->has_many(
  "images",
  "Site::SiteDB::Result::Image",
  { "foreign.category" => "self.id" },
  { cascade_copy => 0, cascade_delete => 0 },
);

__PACKAGE__->has_many(
  "articles",
  "Site::SiteDB::Result::Article",
  { "foreign.category" => "self.id" },
  { cascade_copy => 0, cascade_delete => 0 },
);

__PACKAGE__->belongs_to(
  "parent_category",
  "Site::SiteDB::Result::Category",
  { id => "parent" },
  {
    is_deferrable => 1,
    join_type     => "LEFT",
    on_delete     => undef,
    on_update     => undef,
  },
);

__PACKAGE__->has_many(
  "subcategories",
  "Site::SiteDB::Result::Category",
  { "foreign.parent" => "self.id" },
  { cascade_copy => 0, cascade_delete => 0 },
);
```

Content.pm

```
__PACKAGE__->belongs_to(
  "article",
  "Site::SiteDB::Result::Article",
  { id => "article" },
  {
    is_deferrable => 1,
    join_type     => "LEFT",
    on_delete     => "CASCADE",
    on_update     => "CASCADE",
  },
);
```

Description.pm

```
__PACKAGE__->belongs_to(
  "image",
  "Site::SiteDB::Result::Image",
  { id => "image" },
  {
    is_deferrable => 1,
    join_type     => "LEFT",
    on_delete     => "CASCADE",
    on_update     => "CASCADE",
  },
);
```

Image.pm

```
__PACKAGE__->has_many(
  "descriptions",
  "Site::SiteDB::Result::Description",
  { "foreign.image" => "self.id" },
  { cascade_copy => 0, cascade_delete => 0 },
);

__PACKAGE__->belongs_to(
  "category",
  "Site::SiteDB::Result::Category",
  { id => "category" },
  {
    is_deferrable => 1,
    join_type     => "LEFT",
    on_delete     => undef,
    on_update     => undef,
  },
);
```

I know how painful can it be, i'm looking for a cleaner way to do this but it's still in the todo list. Probably the most urgent issue.

As help, in the directory **example/lib/Site/SiteDB/Result** you can see all the set of models, correct and complete. If you want you can change the namespace of the packages in these files (an easy find and replace) and put them in your project.

## bin/app.pl

In the bin/app.pl you just need to import the Strehler::Admin module before your main module.

```
#!/usr/bin/env perl

use FindBin;
use lib "$FindBin::Bin/../lib";

use Strehler::Admin;
use Site;

Site->dance;
```

(you can find this file at **example/bin/app.pl**)
