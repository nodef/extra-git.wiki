Amend current changes and push all submodules.

> Alternatives: [apush], [apush-submobules].<br>
> Similar: [add-submodule], [init-submobules], [cpush-submobules], [apush-submobules].

<br>

```bash
$ egit apush-submodules
```

```bash
# Amend and push changes in "wiki" submodule
$ egit xclone nodef/extra-git
$ cd extra-git
$ echo "web-NotreDame" > wiki/graphs.md
$ egit apush-submodules
```

<br>
<br>

[apush]: https://github.com/nodef/extra-git/wiki/apush
[add-submodule]: https://github.com/nodef/extra-git/wiki/add-submodule
[init-submobules]: https://github.com/nodef/extra-git/wiki/init-submobules
[cpush-submobules]: https://github.com/nodef/extra-git/wiki/cpush-submobules
[apush-submobules]: https://github.com/nodef/extra-git/wiki/apush-submobules
