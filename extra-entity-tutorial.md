# Raise of the robots

So you have installed Strehler, but you need more power, you need a CRUD for something more specific than articles and images, but you want it in Strehler flavour. Usually this kind of tutorial uses books or CDs as example, but these are boring things. We'll create a collection of bad-ass giant robots.

## Database

Obviously our data will be store in the database, so we'll start with it. We'll trace these data for the robots:
* name
* pilot
* strength
* speed
* defence
We'll also want to know their description and their story, but we want these as mulitlanguage fields. So, let's start with the creation script for the main table (example/SQL/CREATE_TABLE_ROBOTS.sql):

```
CREATE TABLE ROBOTS
(ID INTEGER PRIMARY KEY AUTO_INCREMENT,
 NAME VARCHAR(50),
 PILOT VARCHAR(50),
 STRENGHT INTEGER,
 SPEED INTEGER,
 DEFENCE INTEGER,
 CATEGORY INTEGER,
 PUBLISHED TINYINT(1)
);
```

As you can see we have all the fields we declared, an auto-increment ID, e CATEGORY field ready to become a foreign key and a boolean for published. ID is mandatory in every case, CATEGORY and PUBLISHED are there because we want our robots to be categorized and with a logic of publish/unpublish. If you don't need these features just don't create the fields.

Now, the script for the multi-language attributes (/example/SQL/CREATE_TABLE_ROBOTS_MULTI.sql):

```
CREATE TABLE ROBOTS_MULTI
(ID INTEGER PRIMARY KEY AUTO_INCREMENT,
 ROBOT INTEGER,
 STORY VARCHAR(120),
 DESCRIPTION VARCHAR(120),
 LANGUAGE VARCHAR(2));
```

In this case ROBOT field (the foreign key to ROBOTS table) is mandatory, as the language field (that will distinguish between languages). The name for the foreign key field must be the name of the item type, as configured in the configuration file (see below).

Now the indexes script. We'll make CATEGORY field a foreign to CATEGORIES table, and ROBOT in the ROBOTS_MULTI table a foreign to ROBOTS (IND_ROBOTS.sql).

```
ALTER TABLE `ROBOTS_MULTI` ENGINE = InnoDB;
CREATE INDEX robot ON ROBOTS_MULTI (robot);
ALTER TABLE `ROBOTS_MULTI` 
ADD CONSTRAINT robot FOREIGN KEY ( `ROBOT` ) 
REFERENCES `ROBOTS` (`ID` );

ALTER TABLE `ROBOTS` ENGINE = InnoDB;
CREATE INDEX category_for_robot ON ROBOTS (CATEGORY);
ALTER TABLE `ROBOTS` 
ADD CONSTRAINT category_of_robot FOREIGN KEY ( `CATEGORY` ) 
REFERENCES `CATEGORIES` (`ID` );
```

Database configuration is obviously the heaviest part of the work because here we effectivly write what we want.

Dump all this with schema loader.

## Forms

Strehler do no introspection to elaborate the form to create/edit robots so we have to write it by ourself.
It's just HTML::FormFu syntax. You can do everything you want, just remember to keep fields name the same of  the database fields name and pay some attention on category field (just copy the portion of code about it with no changes) (example/forms/my/robots.yml).

```
attributes:
    class: well 
elements:
    - type: Select
      id: category_selector
      name: category
      label: categoria
      constraints:
        type: Required
        message: 'Categoria necessaria<br />'
    - type: Select
      name: subcategory
      label: sottocategoria
      id: subcat
    - type: Block
      tag: div
      id: tags-place
      attributes:
        class: text label
    - name: name
      label: Name
      attributes: 
        class: span8
      constraints:
        type: Required
        message: 'Name required<br />'
    - name: pilot
      label: Pilot
      attributes: 
        class: span8
    - name: strenght
      label: Strength
      attributes: 
        class: span8
    - name: speed
      label: Speed
      attributes: 
        class: span8
    - name: defence
      label: Defence
      attributes: 
        class: span8
    - name: save
      type: Block
      tag: button
      content: Submit
      attributes:
        type: submit
        class: btn btn-primary
```

I added also some style according to Strehler layout.

Multilang fields have a file by themselves (example/forms/my/robots_multi.yml)

```
elements:
    - name: story
      label: Story
    - name: description
      label: Description
```

## Classes

Now you need a class that will manage robots. Basic implementation of it is just an extension of Element with metaclass_data overridden (example/lib/Site/Element/Robot.pm).

```
package Site::Element::Robot;

use Moo;
use Dancer2;

extends 'Strehler::Element';



sub metaclass_data 
{
    my $self = shift;
    my $param = shift;
    my %element_conf = ( item_type => 'robot',
                         ORMObj => 'Robot',
                         category_accessor => 'robots',
                         multilang_children => 'robots_multis' );
    return $element_conf{$param};
}
```

Let's talk about %element_conf.

* item_type: just the label that will recognize your entity, it can be any string you want
* ORMObj: Name of the main table for DBIx::Class, used in calls like `schema->resultset('Robot')`
* category_accessor: relationship name in Category module. You can read it from Site::SiteDB::Result::Category module, as here:

```
__PACKAGE__->has_many(
  "robots",
  "Site::SiteDB::Result::Robot",
  { "foreign.category" => "self.id" },
  { cascade_copy => 0, cascade_delete => 0 },
);
```

* multilang_children: relationship name to the multilang fields. You can read it from Site::SiteDB::Result::Robot module, as here:

```
__PACKAGE__->has_many(
  "robots_multis",
  "Site::SiteDB::Result::RobotsMulti",
  { "foreign.robot" => "self.id" },
  { cascade_copy => 0, cascade_delete => 0 },
);
```

## Strehler configuration

Now we have to register the new entity. Open the config.yml and write in it:

```
Strehler:
    admin_secured: 1
    languages: ['it', 'en']
    default_language: 'it'
    extra_menu:
        robot:
            auto: 1
            label: Robots
            class: Site::Element::Robot
            form: forms/my/robots.yml
            multilang_form: forms/my/robots_multi.yml
            creatable: 1
            updatable: 1
            deletable: 1
            categorized: 1
            ordered: 0
            publishable: 1
            custom_list_view: ''
            role: ''
```

Under extra_menu place a key with item_name, as configured in the class. Then you have as attributes:

* auto: 1 will make Strehler to auto-generate all the admin paths you need.
* label: just the name that will appear in the topbar
* class: the element-extended class
* form: the form
* multilang_form: the form with multilang elements
* categorized: 1 if the element will have category
* ordered: 1 if the element has an order
* publishable: 1 if we want publish/unpublish logic
* creatable: 1 if you can create new elements
* updatable: 1 if you can modify elements
* custom_list_view: a template different from the standard one for the list visualization. The template will recieve listed objects in the elements array.
* role: put here admin if just admin che manipulate the entity, leave it empty if everyone can.

### Ordered

Some info about this property because it's not used in the example. When turned on it gives you the possibility to give an order to your elements like in the articles. You need a **display_order** field in your database table (INTEGER) and this complex element in the form:

```
    - type: Fieldset
      elements: 
          - name: display_order
            id: order
            label: Order
          - type: Block
            id: last
            name: last
            tag: button
            content: Next!
            attributes:
              type: button
              class: btn btn-warning
```

### Dated

As ordered, when turned on it gives you the possibility to give a date to your elements like in the articles and order using it. You need a **publish_date** field in your database table (TIMESTAMP) and this element in the form:

```
    - id: date_of_pub
      name: publish_date
      label: Date
      inflators:
         - type: DateTime
           parser:
              strptime: "%d/%m/%Y"
      deflator:
         - type: Strftime
           strftime: "%d/%m/%Y"
```

## Well done!

Run your application. Go in robots section. Write down all the robots you want!