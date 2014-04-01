This page is about Strehler from 1.1.0.
As "historical" documentation you can find installation procedure for 1.0.0 [here](install-1.0.0).

Install Strehler using CPAN.

    cpan -i Strehler

Remember, Strehler is a Dancer2 App, some knowledge about how Dancer2 works is requested.

# Demo

If you want just see how Strehler works you can just type

    strehler demo

Strehler script will create a Dancer2 app under the directory StrehlerDemo that you can just run with the Dancer2 development server.

    cd StrehlerDemo
    bin/app.pl 
    >> Dancer2 v0.11 server 3451 listening on http://0.0.0.0:3000
    >> Dancer2::Plugin::DBIC (0.0005)
    >> Dancer2::Plugin::Ajax (0.11)

Go at http://localhost:3000/admin, type __admin__ as user and __admin__ as password and you will have access to Strehler backend. Play with it!

# Installation

Go under the root directory of your already created Dancer2 App.

Type

     strehler statics

to copy static resources needed by Strehler

Then

     strehler initdb

__BEWARE__. initdb command will drop every strehler table existing in the schema you configured in your Dancer2::Plugin::DBIC to create them from scratch. Pay attention to avoid losing data and __don't use__ this script to upgrade a already deployed Strehler system.    
During initdb you'll decide the password for your admin user.

In your bin/app.pl

add 

      use Strehler::Admin; 

__under__ the use directive of your main site (es. use My::Site).

Done!

Run your application and under __/admin__ you'll find Strehler structure. Now use Strehler API to use Strehler contents in your site.