Amend current changes and push (inc. submodules).

> Alternatives: [apush], [apush-submobules].<br>
> Similar: [cpush], [apush], [xclone].

<br>

```bash
$ egit apush <message>
```

```bash
# Amend and push changes in "wiki" submodule and main repo
$ egit xclone nodef/extra-git
$ cd extra-git
$ echo "Web graphs" > README.md
$ echo "web-NotreDame" > wiki/graphs.md
$ egit apush
```

<br>
<br>

[cpush]: https://github.com/nodef/extra-git/wiki/cpush
[apush]: https://github.com/nodef/extra-git/wiki/apush
[xclone]: https://github.com/nodef/extra-git/wiki/xclone
[apush-submobules]: https://github.com/nodef/extra-git/wiki/apush-submobules
