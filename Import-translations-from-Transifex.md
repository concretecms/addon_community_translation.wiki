Community Translation allows you to import translations directly from Transifex.

For this, you can use the `ct:transifex-translations` command.

When importing, you may decide if you want to create locales not yet defined in Community Translation, or if you want to skip them.

### Example

To import all the resources of the `concrete5-packages` Transifex project, creating locales if they don't yet exist:

```sh
concrete/bin/concrete5 ct:transifex-translations --create concrete5-packages
```

To import the concrete5 translations from Transifex, creating locales if they don't yet exist, a resource at a time:

```sh
concrete/bin/concrete5 ct:transifex-translations --create concrete5 core-562
concrete/bin/concrete5 ct:transifex-translations --create concrete5 core-5621
concrete/bin/concrete5 ct:transifex-translations --create concrete5 core-563
concrete/bin/concrete5 ct:transifex-translations --create concrete5 core-dev-56
concrete/bin/concrete5 ct:transifex-translations --create concrete5 core-dev-57
concrete/bin/concrete5 ct:transifex-translations --create concrete5 core-dev-8
```

You may also decide to import all the resource