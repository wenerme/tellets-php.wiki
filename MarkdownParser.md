Markdown Parser
===============

扩展名匹配
---------

`#\.(markdown|md|mdown|mkd|mkdn|mdwn|mdtxt|mdtext|text)$#i`

see [file-extension-for-markdown-files](http://superuser.com/questions/249436/) on stackoverflow.

Meta 格式
---------

使用 HTML 注释格式
: `<!-- key:value -->`

多值分割符
: `,|`

more 匹配格式
: `^<!--\s*more\s*-->\s*$`

实现
----

使用的 Michelf 的 [MarkdownExtra](https://github.com/michelf/php-markdown).



