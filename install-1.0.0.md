> This is the long and messy install procedure if you want to use the buggy and insidious 1.0.0 version of Strehler.
> Ok, ok, use of Strehler 1.0.0 is __discouraged__, but I wanted to keep documentation about it anyway.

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

SQL init script is written looking for a MySQL server. It has no indexes, so you can use it also with a MyISAM engine.

Database indexes are all in the **INDEXES.sql** script. You can run it after the INIT_STREHLER. It will changes all the engines to InnoDB (where needed) and it will apply all the indexes that Strehler will use.
It's an automatic generated script too, the **single_script_ind.sh** concatenate all the IND00X_ scripts in the SQL directory. Obviously indexes scripts are suitable for a MySQL system too.
See below why you _should_ run it.

If you're updating Strehler and not installing it from scratch, you can just run all the scripts in the SQL directory that wasn't there on the first installation (speaking about both 00x_ and IND00x_ scripts). DO NOT re-run the init scripts, they could destroy data from your already running site.

## Admin user

There's just one more script to launch, not added to the project for security reasons.
In the scripts directory you'll find a perl script **create_admin.pl**. Launch it wherever you like, its only requirement is _Authen::Passphrase::BlowfishCrypt_, so make sure it's available. After inserting your preferred admin password, the script will generate a SQL insert. Putting it in your database will give you an admin user (username: admin) to enter the Strehler backend. Using that, you can create all the other users you like.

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

If you run also the indexes scripts when creating database, all the models will be dumped by the schema loader in the way Strehler need them. If you don't have indexes you have a problem, because relationships will not be dumped together with the tables.
You can still use Strehler this way, but you have first to add all the needed relationships to the DBIx::Class modules.
In the directory **example/lib/Site/SiteDB/Result** you can find all the packages with the correct relationships. You can just copy them from here to your project, changing all the occurencies of Site::SiteDB (the namespace of the dummy project I used as example).


As I said SQL scripts don't carry any index so no relationships will be created by the schema loader.
BUT relationships are used by Strehler... so you have to add them to the models...

(remember! Change all the Site::SiteDB occurrences with your project namespace and write relationships where you're allowed to, not in the automatical generated part of the file.)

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