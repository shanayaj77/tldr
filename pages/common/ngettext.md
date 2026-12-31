# ngettext

> Translate a message and choose the plural form based on a number, using stored translations in a compiled `.mo` file.
> Translations are stored in `/usr/share/locale/locale_name/LC_MESSAGES/` with `domain` being the filename without its extension.
> See also: `gettext`.
> More information: <https://www.gnu.org/software/gettext/manual/gettext.html#ngettext-Invocation>.

- Get the translation of a singular message (falls back to the given `msgid` if no translation exists):

`LANGUAGE={{locale}} ngettext "{{msgid}}" "{{msgid_plural}}" {{1}}`

- Get the translation of a plural message:

`LANGUAGE={{locale}} ngettext "{{msgid}}" "{{msgid_plural}}" {{2}}`

- Get the translation from a specific domain:

`LANGUAGE={{locale}} ngettext {{[-d|--domain]}} {{domain}} "{{msgid}}" "{{msgid_plural}}" {{2}}`

- Get the translation for a specific context:

`LANGUAGE={{locale}} ngettext {{[-c|--context]}} {{context}} "{{msgid}}" "{{msgid_plural}}" {{2}}`

- Display help:

`ngettext {{[-h|--help]}}`

- Display version:

`ngettext {{[-V|--version]}}`
