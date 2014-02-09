# MarkdownArticle

Strehler is shipped with no rich text editor and no rich text parser of the content you put in it.

However, when you have large textarea as the content of the article (text field) you probably want it to be rendered as HTML to make it readable on a web page.
I hate WYSIWYG editors, they rarely work the right way, but I love the nerd solution of write all you want using [Markdown notation](http://daringfireball.net/projects/markdown/syntax) and let the Markdown parser write the right code on the final page.

How to make every article text field interpreted as a markdown text and rendered as HTML? Just with a bit of inerithance and Strehler magic!

```
package Valerius::Element::MarkdownArticle;

use Moo;
use Text::Markdown 'markdown';

extends 'Strehler::Element::Article';

sub text
{
    my $self = shift;
    my $text = shift;
    return markdown($text);
}
```

As you can see, it's just an extension of Strehler Article where text is parsed with markdown. In this case we can ignore the language because what we need is just the value of the field, already retrived by the get_ext_data method.

You can find this class at example/lib/Site/Element/MarkdownArticle.pm

You don't need to register thi element as a new entity. Strehler backend will manage articles using Strehler::Element::Article. Use this class writing front-end routes instead of Strehler::Element::Article to have all texts markdowned.

