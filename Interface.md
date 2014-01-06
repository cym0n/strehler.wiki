Login with the admin user you creater during the [installation](/wiki/install). On the top on the screen, in the navigation bar, you can now see all the entities Strehler can manage.

## Users

The are two profiles in Strehler. The **admin** profile can do everything, the **editor** profile doesn't have access to users and categories. Categories are hidden for editors because they are strongly connected to the site structure, so just the admin should manage them (along with tags, as we will see).

## Categories

Everything, in Strehler can have one (and just one) category. Categories can be arranged in a two-levels (and just two) tree.
These are strong limitations, but possibilities should be enough to manage most of the cases you'll meet designing your site.

On the main categories page you have a little form for quick creation of categories, where you need to give only the name of the category and its parent (if there's one). 

The big category form give you also the possibility to determinate which tags a category/entity couple can accept. If no tags are configured the user will be free to add tags as a list of words (foo,bar,third...). If tags are configured in the editor interface will appear just checkboxes to check and no free insert will be allowed.

## Articles

An article has:

* Immagine, an image chosen from the images uploaded via the image form
* Categoria, a category [mandatory]
* Tags. As we said, tags field could be a free text field or a set of checkboxes. This change changing article category.
* Capitolo. Just a numeric index to order articles. When the category is selected you can use the "Prossimo!" button to fetch the bigget number available under that category.
* data. The date.

Then you have the multilang fields. These fields will be replicated for every language you configured for the CMS.

* Titolo, the article title.
* Testo, the article content.

## Images

Images as categories and tags as articles, a field to upload the image itself and, as multilanguage fields, just Titolo (title) and Descrizione (description).
