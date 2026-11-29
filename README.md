# Apps2Samsung example repository

A working **independent repository**, set up by hand from the
[manual setup in tizen-community-packages](https://github.com/Apps2Samsung/tizen-community-packages/tree/main/templates/independent-repo).

> **Want your own?** Start from [Apps2Samsung/repository-template](https://github.com/Apps2Samsung/repository-template)
> instead: you set it up by clicking, with no terminal and no JSON.

Look here to see what a finished setup looks like: [`repository.input.json`](repository.input.json),
the [publish workflow](.github/workflows/publish-repository.yml) and its
[runs](https://github.com/Apps2Samsung/repository-example/actions). The format is in
[docs/repositories.md](https://github.com/Apps2Samsung/tizen-community-packages/blob/main/docs/repositories.md).

Each app shows with its own icon: the publish workflow takes it out of the package and publishes it
next to the list, named with its hash (`icon` and `icon_digest` in
[`repository.json`](https://apps2samsung.github.io/repository-example/repository.json)). The site's
[front page](https://apps2samsung.github.io/repository-example/) has the address, the key fingerprint
and the apps.

Beta versions come along by themselves: when one of the apps has a newer release marked as a
pre-release on GitHub, with a higher version in the package, the publish workflow lists it as that
app's `beta`, for users who turn on beta versions
([how it works](https://github.com/Apps2Samsung/tizen-community-packages/blob/main/docs/repositories.md#beta-versions)).

It lists two Apps2Samsung apps, Reolink Viewer and Overscan, which are also in the official catalog.
There's no need to add it for everyday use; you can, to try how a repository looks in Apps2Samsung
("Also offered by", the key check, Send sources to TV).

Repository URL:

```
https://apps2samsung.github.io/repository-example/repository.json.signed
```

Key fingerprint (compare it with what Apps2Samsung shows):

```
f4085b51158ba86be21552c39a720ae0cf27c670989b930c02a7896784eb589c
```

The repository id is `io.github.apps2samsung.pilot`: it started as the pilot for end-to-end testing,
and an id can never change.
