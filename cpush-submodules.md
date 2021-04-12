Commit current changes and push all submodules.

> Alternatives: [cpush], [cpush-submobules].<br>
> Similar: [add-submodule], [init-submobules], [cpush-submobules], [apush-submobules].

<br>

```bash
$ egit cpush-submodules <message>
```

```bash
# Commit and push changes in "wiki" submodule
$ egit xclone nodef/extra-git
$ cd extra-git
$ echo "web-Stanford" > wiki/graphs.md
$ egit cpush-submodules "updated wiki"
```

<br>
<br>

[cpush]: https://github.com/nodef/extra-git/wiki/cpush
[add-submodule]: https://github.com/nodef/extra-git/wiki/add-submodule
[init-submobules]: https://github.com/nodef/extra-git/wiki/init-submobules
[cpush-submobules]: https://github.com/nodef/extra-git/wiki/cpush-submobules
[apush-submobules]: https://github.com/nodef/extra-git/wiki/apush-submobules
