Amend current changes and push all submodules. ([apush-submodules])

> Alternatives: [amend-push], [amend-push-submobules].<br>
> Similar: [add-submodule], [init-submobules], [commit-push-submobules], [amend-push-submobules].

<br>

```bash
$ egit amend-push-submodules
```

```bash
# Amend and push changes in "wiki" submodule
$ egit clone-init-submodules nodef/extra-git
$ cd extra-git
$ echo "web-NotreDame" > wiki/graphs.md
$ egit amend-push-submodules
```

<br>
<br>

[apush-submodules]: https://github.com/nodef/extra-git/wiki/apush-submodules
[amend-push]: https://github.com/nodef/extra-git/wiki/amend-push
[add-submodule]: https://github.com/nodef/extra-git/wiki/add-submodule
[init-submobules]: https://github.com/nodef/extra-git/wiki/init-submobules
[commit-push-submobules]: https://github.com/nodef/extra-git/wiki/commit-push-submobules
[amend-push-submobules]: https://github.com/nodef/extra-git/wiki/amend-push-submobules
