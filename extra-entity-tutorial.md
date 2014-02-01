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

In this case ROBOT field (the foreign key to ROBOTS table) is mandatory, as the language field (that will distinguish between languages).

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

# Forms