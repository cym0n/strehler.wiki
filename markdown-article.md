# MarkdownArticle

Strehler is shipped with no rich text editor and no rich text parser of the content you put in it.

However, when you have large textarea as the content of the article (text field) you probably want it to be rendered as HTML to make it readable on a web page.
I hate WYSIWYG editors, they rarely work the right way, but I love the nerd solution of write all you want using [Markdown notation](http://daringfireball.net/projects/markdown/syntax) and let the Markdown parser write the right code on the final page.

How to make every article text field interpreted as a markdown text and rendered as HTML? Just with a bit of inerithance and Strehler magic!

