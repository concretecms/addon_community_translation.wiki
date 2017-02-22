Community Translation allows you to import translations directly from Transifex.

For this, you can use the `ct:transifex-translations` command.

When importing, you may decide if you want to create locales not yet defined in Community Translation, or if you want to skip them.

### Example

To import the concrete5 translations from Transifex, creating locales if they don't yet exist:

```sh
crete/bin/concrete5 ct:transifex-translations --create concrete5 core-562
crete/bin/concrete5 ct:transifex-translations --create concrete5 core-5621
crete/bin/concrete5 ct:transifex-translations --create concrete5 core-563
crete/bin/concrete5 ct:transifex-translations --create concrete5 core-dev-56
crete/bin/concrete5 ct:transifex-translations --create concrete5 core-dev-57
crete/bin/concrete5 ct:transifex-translations --create concrete5 core-dev-8
```