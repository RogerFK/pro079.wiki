# Translations

Translations are inside the `sm_translations` folder. You can modify them in order to make this plugin suitable for your language. It's really handful, because maybe in a Russian server most wouldn't know what this plugin does; but also spanish, italians, french, etc. and in general younger non-native speakers will appreciate these translations.

If you want to contribute, feel free to do so!

## Aliases

To change aliases, you have these as default
```
teslacmd: te
teslascmd: teslas
mtfcmd: mtf
gencmd: gen
scpcmd: scp
infocmd: info
suicidecmd: suicide
ultcmd: ultimate
chaoscmd: chaos
tipscmd: tips
```

For example: "tipscmd: basics"

Take into account that these **will not** change those at the `.079` command (the help one). For that, you MUST change a whole bunch of translations. If you're **really** going to modify it, it's because you're translating things like "suicide" to, let's say, "Selbstmord" in german (or the whole chaos command to use a custom one, more on that later), so you're probably going to have to end up checking **everything**. This is to give **full** control to the users to rearrange, change, etc. without sacrificing CPU to do 1000 checks/changes in the same frame, which could end up delaying the entire server.

## Protip for the chaos command

You can change the entire chaos command and make it a serpent's hand command, or a meme command by changing "chaoscmd: anything" and then in config_gameplay.txt just change p079_chaos_msg to your meme.