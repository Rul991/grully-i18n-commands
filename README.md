# @grully/i18n-commands

Localizes command descriptions for [`@grammyjs/commands`](https://www.npmjs.com/package/@grammyjs/commands) using the locale files from [`@grully/i18n`](https://www.npmjs.com/package/@grully/i18n). You reuse your existing `locales/` folder and renderer plugin, then call `.localize()` on each command for every language found at its description key.

- **One translation source.** Command descriptions come from the same locale files as regular `ctx.t()` messages.
- **Works with command groups.** Pass your `CommandGroup` instances and the plugin localizes each command in place, then returns the same groups for `bot.use(...groups)`.
- **Template variables included.** Description templates receive `{ commandName, fullKey }`.
- **Runs once at startup.** `i18nCommands()` loops through the groups when called; command handling stays with `@grammyjs/commands`.
- **Typed with grammY contexts.** `i18nCommands<C extends Context>()` preserves your `CommandGroup<C>[]` types.

```typescript
// locales/ru/commands/start.pug: | Запустить бота
i18nCommands({
    i18n: i18nMiddleware.i18n,
    groups: [botCommands],
    startKey: "commands",
})

botCommands.commands[0]!.getLocalizedDescription("ru") //=> "Запустить бота"
```

## Contents

- [Getting started](#getting-started)
- [Options](#options)
- [How keys and variables map](#how-keys-and-variables-map)
- [Related packages](#related-packages)

## Getting started

Install grammY, the commands plugin, the core i18n package, this package, and one i18n renderer:

```bash
npm install grammy @grammyjs/commands @grully/i18n @grully/i18n-commands @grully/i18n-pug
```

Use one `.pug` file per command description. The locale folder and the renderer extension are up to you:

`locales/en/commands/start.pug`:

```pug
| Start the bot
```

`locales/ru/commands/start.pug`:

```pug
| Запустить бота
```

Create command groups, pass their descriptions to `i18nCommands()`, and register everything on the bot:

```typescript
import { Api, Bot, session, type Context, type SessionFlavor } from "grammy"
import i18n, {
    type GrullyI18nApiFlavor,
    type GrullyI18nFlavor,
    type GrullyI18nSessionData,
} from "@grully/i18n"
import { CommandGroup, commands, type CommandsFlavor } from "@grammyjs/commands"
import { i18nCommands } from "@grully/i18n-commands"
import i18nPug from "@grully/i18n-pug"

type BotContext = GrullyI18nFlavor<
    Context & SessionFlavor<GrullyI18nSessionData> & CommandsFlavor
>
type BotApi = GrullyI18nApiFlavor<Api>

const bot = new Bot<BotContext, BotApi>(process.env.TOKEN!)

const botCommands = new CommandGroup<BotContext>()

botCommands.command("start", "Start the bot", async ctx => {
    await ctx.reply("Started")
})

botCommands.command("set_lang", "Set language", async ctx => {
    const lang = ctx.match || "en"
    const applied = ctx.i18n.setLanguage(lang)

    await ctx.reply(applied)
})

const i18nMiddleware = i18n<BotContext>({
    folder: "locales",
    defaultLocale: "en",
    plugin: i18nPug(),
})

const groups = i18nCommands<BotContext>({
    i18n: i18nMiddleware.i18n,
    groups: [botCommands],
    startKey: "commands",
})

bot.use(session({
    initial: () => ({ languageCode: "en" }),
}))
bot.use(i18nMiddleware)
bot.use(commands())
bot.use(...groups)

await botCommands.setCommands(bot)

bot.start()
```

`setCommands(bot)` sends the localized descriptions to Telegram. Call it after `i18nCommands()` has localized the commands.

## Options

```typescript
type GrullyCommandsOptions<C extends Context> = {
    i18n: Pick<GrullyI18nFlavor["i18n"], "locales" | "availableLanguages">
    groups: CommandGroup<C>[]
    separator?: string
    startKey: string
}
```

- `i18n`: the `i18n` object returned by `@grully/i18n`, usually `i18nMiddleware.i18n`.
- `groups`: command groups to localize. The function mutates their commands with `.localize()` and returns the same array.
- `startKey`: prefix for description keys. The full key is `${startKey}${separator}${command.stringName}`. When `startKey` is an empty string, the key is just the command name.
- `separator`: joins `startKey` and the command name. Defaults to `"/"`.

## How keys and variables map

For a command named `start` with `startKey: "commands"` and the default separator, the description key is `commands/start`. With `@grully/i18n-pug`, that reads `locales/<lang>/commands/start.pug`.

The plugin iterates over the languages present in `locales[fullKey]` and calls:

```typescript
command.localize(lang, command.stringName, description({ commandName, fullKey }))
```

Commands with no matching translation key keep their original description, and languages without a file for that key are left unset so Telegram uses the default description.

## Related packages

- [@grully/i18n](https://www.npmjs.com/package/@grully/i18n): core i18n plugin
- [@grully/i18n-pug](https://www.npmjs.com/package/@grully/i18n-pug): Pug renderer
- [@grully/i18n-nunjucks](https://www.npmjs.com/package/@grully/i18n-nunjucks): Nunjucks renderer
- [@grully/i18n-rmu](https://www.npmjs.com/package/@grully/i18n-rmu): Rul MarkUp renderer
