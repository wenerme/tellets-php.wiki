auto_update
===========

自动更新插件

主要功能
-------

* 自动设置间隔进行更新
* 后台更新
* 同时只会运行一个更新

参数
----

* update_interval=1800 更新间隔,时间单位为秒
* allow_force_update=false 使用 action/update?force 来进行强制更新

实现
----

插件数据存储于 data/auto_update.data,主要记录了上次更新时间.
并且该文件使用文件锁来确保当前只有一个更新运行.
会移除系统默认的 update hook,添加处理 action/update 的hook.
并且在 生成 头的hook中,添加
`<script src="<?=BLOG_URL?>/action/update>" />`,确保每次页面都会对其进行
调用.