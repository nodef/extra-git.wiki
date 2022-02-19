Commit current changes and push all submodules.

> Alternatives: [commit-push], [commit-push-submobules].<br>
> Similar: [add-submodule], [init-submobules], [commit-push-submobules], [amend-push-submobules].

<br>

```bash
$ egit commit-push-submodules <message>
```

```bash
# Commit and push changes in "wiki" submodule
$ egit clone-init-submodules nodef/extra-git
$ cd extra-git
$ echo "web-Stanford" > wiki/graphs.md
$ egit commit-push-submodules "updated wiki"
```

<br>
<br>

[commit-push]: https://github.com/nodef/extra-git/wiki/commit-push
[add-submodule]: https://github.com/nodef/extra-git/wiki/add-submodule
[init-submobules]: https://github.com/nodef/extra-git/wiki/init-submobules
[commit-push-submobules]: https://github.com/nodef/extra-git/wiki/commit-push-submobules
[amend-push-submobules]: https://github.com/nodef/extra-git/wiki/amend-push-submobules
