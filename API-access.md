## Introduction

This package offers a set of entry points that can be remotely called (for instance via cURL calls).

## Access control

To control who can use these entry points, go to the dashboard page `/dashboard/system/community_translation/options` and assign a user group to the various operations in the `API Access` section.
You can use the special group `Guest` to allow everyone to use the API functions, or `Registered Users` to allow all registered users.

If you specify a user group different from `Guest`, the API calls must include a special header named `API-Token`, whose value can be created for every user in the `/dashboard/users/search` dashboard page. If public profiles are enabled, every registered user can create/change/remove their own access token in the `/account/edit_profile` page.

## Entry points

### List the available languages

You can call `/api/locales/` (with a `GET` method) to get a list of available languages.
The result will be a JSON array like for instance this one:
```json
[  
   {  
      "id":"ar",
      "name":"Arabic"
   },
   {  
      "id":"ast_ES",
      "name":"Asturian (Spain)"
   },

   {  
      "id":"vi_VN",
      "name":"Vietnamese (Vietnam)"
   }
]
```

### List all the packages

You can call `/api/packages/` (with a `GET` method) to get the list of all the packages whose translations are managed by Community Translation.
The list will be a simple JSON array with the package handles.
Please note that the handle of the concrete5 core will be an empty string.

Sample result:

```json
[
   "",
   "community_translation"
]
```

### List the available versions of a package

You can call `/api/package/PACKAGE_HANDLE/versions/` (with a `GET` method) to get the list of the versions for a package that hare managed by Community Translation.
Instead of `PACKAGE_HANDLE` you have to use the package handle (that's an empty string for the concrete5 core).
For instance, to list all the core versions managed you can call `/api/package//versions/`, obtaining this result:

```json
[
   "5.4.2",
   "5.4.2.1",
   "5.7.5.6",
   "dev-5.6",
   "dev-5.7"
]
```
(the versions starting with `dev-` are for the development repositories).

### Get some translation progress of a specific package version

In order to retrieve the translation progress of a package versio, you have to make a `GET` call to `/api/locales/PACKAGE_HANDLE/PACKAGE_VERSION/MINIMUM_LEVEL/`, where:
- `PACKAGE_HANDLE` is the handle of the package (that's an empty string for the concrete5 core)
- `PACKAGE_VERSION` is the version of the package
- `MINIMUM_LEVEL` is the minimum translation progress (from 0 to 100) of the languages (the languages that are below that thresold will be excluded from the results). Use a value of `0` to list all the languages.

For instance, to retrieve the stats about the concrete5 core - 5.7 development series, for the languages that are translated at 90% or above, simply call `/api/locales//dev-5.7/90/` to get a result like this:

```json
[  
   {  
      "id":"cs_CZ",
      "name":"Czech (Czech Republic)",
      "total":4335,
      "translated":4246,
      "progressShown":98,
      "updated":"2016-03-08T16:51:32+00:00"
   },
   {  
      "id":"da_DK",
      "name":"Danish (Denmark)",
      "total":4335,
      "translated":4330,
      "progressShown":99,
      "updated":"2016-03-08T16:51:52+00:00"
   }
]
```
Where:
- `id` is the language identifier
- `name` is the language name
- `total` is the total number of strings that should be translated
- `translated` is the number of translated strings
- `progressShown` is a sort of rounded progress percentage: it's not exact since it's `0` if and only if there's no translated string, and it's `100` if and only if all the strings are translated.
- `updated` is the ISO 8601 representation of the date/time when the last translation has been submitted (or `null` if there's no translations at all). For convenience, the timezone is always set to UTC.

### Retrieve the translations

Translations can be retrieved both in `po` format (useful when translating) and in `mo` format (to be used when you need the compiled translations).
To retrieve a translation file, simply perform a `GET` call to `/api/FORMAT/PACKAGE_HANDLE/PACKAGE_VERSION/LANGUAGE_ID/`, where:
- `FORMAT` may be `po` or `mo`
- `PACKAGE_HANDLE` is the handle of the package (that's an empty string for the concrete5 core)
- `PACKAGE_VERSION` is the version of the package
- `LANGUAGE_ID` is the language identifier

For instance, to retrieve the Italian translations in the `po` format of the concrete5 core - 5.7 development series, simply call `/api/po//dev-5.7/it_IT`, and you'll get this result:

```po
msgid ""
msgstr ""
"Project-Id-Version: \n"
"Report-Msgid-Bugs-To: \n"
"Last-Translator: \n"
"Language-Team: \n"
"MIME-Version: 1.0\n"
"Content-Type: text/plain; charset=UTF-8\n"
"Content-Transfer-Encoding: 8bit\n"
"POT-Creation-Date: 2016-03-14T17:44:02+01:00\n"
"PO-Revision-Date: 2016-03-14T17:44:02+01:00\n"
"Language: it_IT\n"
"Plural-Forms: nplurals=2; plural=n != 1;\n"

#: concrete/blocks/autonav/templates/responsive_header_navigation
msgctxt "TemplateFileName"
msgid "Responsive Header Navigation"
msgstr "Intestazione navigazione responsive"

# ...
```

### Add/update strings from packages

Every time a new package (or a new package version) gets uploaded to the PRB and/or to the approved marketplace, a call should be made to extract the translatable strings.

The call should be a POST to `/api/package/import/translatable/` with the following fields:
- `handle`: the package handle
- `version`: the package handle
- `archive`: the ZIP archive containing the package

In case of errors, you'll receive a response with a 400 code, and a JSON object containing a field named `error` with the error description.  
Example:
```json
{
    "error": "This is the reason why the package could not be parsed"
}
```

If the operation gets completed succesfully, you'll receive a response code 200, with a JSON object containing a field named `changed` whose value is `true` if new strings have been found, of `false` if nothing changed.  
Example:
```json
{
    "changed": true
}
```
