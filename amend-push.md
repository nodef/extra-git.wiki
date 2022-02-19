Amend current changes and push (inc. submodules). ([apush])

> Alternatives: [amend-push], [amend-push-submobules].<br>
> Similar: [commit-push], [amend-push], [clone-init-submodules].

<br>

```bash
$ egit amend-push
```

```bash
# Amend and push changes in "wiki" submodule and main repo
$ egit clone-init-submodules nodef/extra-git
$ cd extra-git
$ echo "Web graphs" > README.md
$ echo "web-NotreDame" > wiki/graphs.md
$ egit amend-push
```

<br>
<br>

[apush]: https://github.com/nodef/extra-git/wiki/apush
[commit-push]: https://github.com/nodef/extra-git/wiki/commit-push
[amend-push]: https://github.com/nodef/extra-git/wiki/amend-push
[clone-init-submodules]: https://github.com/nodef/extra-git/wiki/clone-init-submodules
[amend-push-submobules]: https://github.com/nodef/extra-git/wiki/amend-push-submobules
