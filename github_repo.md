GitHub repo
===========


主要功能
-------

该插件使 tellets 可以使用 GitHub 上的repo

配置
----

* enable Boolean 是否启用
* repos Array 需要读取的repo列表

repo 格式
---------

`user/repo[:branch][/path][;auth=username|password]`

e.g.

```php

$plugins['github_repo']['repos'] = preg_split('#[\n\r]+#',<<<REPOS
WenerLove/blog
WenerLove/asp.net.SaySay/README.md
WenerLove/greedy_snake/README.md
WenerLove/java.blog/README.md
WenerLove/tellets/README.md
WenerLove/GTetris/README.md
REPOS
);

```

### 关于 Auth/ About the auth token

由于 GitHub 有[访问频度限制](http://developer.github.com/v3/#rate-limiting),
如果你包含了过多的 repo,则可能超过该值,默认的rate limit 是 `60`,
而使用 auth 登录后则是 `5000`.

实现
----

添加了 FIND_POST_LIST hook,在生成 文章列表时会触发,
此时读入所有的repo,读取出所有的分支 sha 值,然后获取
文件树,判断该文件后缀是否可解析,判断是否有缓存,
下载过滤后的文件列表,缓存到 CACHE_DIR/github_repo,
添加缓存后的本地文件列表.