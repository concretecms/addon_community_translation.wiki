Community Translation allows you to keep the translatable strings up-to-date with one or more git repositories.

In order to import the translations, go to the `Community Translation` > `Strings from Git Repositories` dashboard page.

For every repository, you may define a specific directory to be parsed (maybe you may want to avoid parsing tests and examples).

When Community Translation extract the translatable strings, it keeps track of the file where these strings came from.
Since the path inside the repository may be different from the one that final users may have, we have another option that allows you to specify a prefix to be added to the found locations.

If you use tags to mark the releases of your project, you can instruct Community Translation to fetch and process those tags too. In order to determine the version from the tag, you may specify a regular expression whose first match is the version. For instance: if your tags are in the form of `r. x.x.x`, this regular expression could be `/^r\. (\d+(?:\.\d+))$/`

So, this functionality can be used for importing strings from both releases and development versions.

Once you defined the git repositories, you can schedule the execution of the `concrete/bin/concrete5 ct:git-repository` command: it will import the tagged versions (just once per tag) and the development branches.

### Example

Let's analyze what could be done for concrete5 (but the same approach can be applicable for any other project).

Currently, concrete5 has two repositories (the [legacy one](https://github.com/concrete5/concrete5-legacy) and the [current one](https://github.com/concrete5/concrete5)).
The legacy repository contains old versions (before 5.7).
The current repository contains newer versions. Until version 5.7, the translatable strings where in the `web/concrete` directory, from version 8 these strings are in the `concrete` directory.

So, we'll need to define these 3 "Git Repositories".

| Mnemonic name             |                     concrete5 Legacy                     | concrete5 5.7                                     | concrete5                                         |
|---------------------------|:--------------------------------------------------------:|---------------------------------------------------|---------------------------------------------------|
| Package handle            | concrete5                                                | concrete5                                         | concrete5                                         |
| Repository URL            | [url](https://github.com/concrete5/concrete5-legacy.git) | [url](https://github.com/concrete5/concrete5.git) | [url](https://github.com/concrete5/concrete5.git) |
| Directory to parse        | `web/concrete`                                           | `web/concrete`                                    | `concrete`                                        |
| Base directory for places | *empty*                                                  | *empty*                                           | *empty*                                           |
| Parse tags                | Yes, with filter: < 5.7                                  | Yes, with filter: ≥ 5.7 and < 7                   | Yes, with filter: ≥ 8                             |
| Tag-to-version regex      | `/^(\d+(?:\.\d+)*)$/`                                    | `/^(\d+(?:\.\d+)*)$/`                             | `/^(\d+(?:\.\d+)*)$/`                             |
| Development branches      | `master` branch assigned to the `dev-5.6` version        | `5.7.x` branch assigned to the `dev-5.7` version  | `develop` branch assigned to the `dev-8` version  |