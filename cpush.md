Commit current changes and push (inc. submodules).

> Alternatives: [cpush], [cpush-submobules].<br>
> Similar: [cpush], [apush], [xclone].

<br>

```bash
$ egit cpush <message>
```

```bash
# Commit and push changes in "wiki" submodule and main repo
$ egit xclone nodef/extra-git
$ cd extra-git
$ echo "# MTX Market" > README.md
$ echo "web-Stanford" > wiki/graphs.md
$ egit cpush "updated graphs"
```

<br>
<br>

[cpush]: https://github.com/nodef/extra-git/wiki/cpush
[apush]: https://github.com/nodef/extra-git/wiki/apush
[xclone]: https://github.com/nodef/extra-git/wiki/xclone
[cpush-submobules]: https://github.com/nodef/extra-git/wiki/cpush-submobules
