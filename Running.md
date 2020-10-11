# Running

Before running, make sure to follow our [installation instructions](#).

## Parser

Parser reads messages from your exported file (or in some cases folder) and converts them to a list of Message objects.

### Supported social media platforms

Each social media platform requires a special parser. DramaGenerator is currently supporting the following social media platforms:

- [Facebook Messenger](https://www.messenger.com/)
- [Telegram](https://telegram.org/)
- [WhatsApp](https://www.whatsapp.com/)

### Parser input

Depending on the social media platform, the parsers may require file or a folder as an input.

| Parser type | File / Folder |
| --- | --- |
| Facebook Messenger | `folder` |
| Telegram | `file` |
| WhatsApp | `folder` |

### Parser flags

Parsers can be manipulated by setting certain flags.

|USABLE IN PARSER    |FLAG           |ARGUMENT|DEFAULT              |MEANING|
|--------------------|---------------|:------:|---------------------|-------|
|`FacebookHTMLParser`|`--date-format`|string  |`%b %d, %Y, %I:%M %p`|format of the datetime from the file with your exported messages to be used when parsing|
|`FacebookHTMLParser`|`--locale`     |string  |`english_us`         |locale from the file with your exported messages to be used when parsing dates\*|
|`WhatsAppParser`    |`--date-format`|string  |`%d/%m/%Y, %H:%M`    |format of the datetime from the file with your exported messages to be used when parsing|

\* in case date format contains localized date strings such as `Marec` / `March` / `März` / ...

## Message
Under the hood, DramaGenerator uses `Message` objects to represent messages. The most basic form of Message object consists of three fields: 

- `sender` - string
- `message` - string
- `date` - [datetime](https://docs.python.org/3/library/datetime.html) object

## Processor

Processor modifies the content of the list of Message objects. This can mean filtering the Messages or modifying their content.

Each modification requires its own processor. DramaGenerator is currently supporting the following modifications:

|Processor|Modification|
|---------|------------|
|`filter_by_date`|Only use messages after and/or before a certain date|
|`remove_emojis`|Remove emojis from messages|
|`remove_persons`|Remove messages sent by specified persons|
|`uppercase_message`|Convert all messages to uppercase|

Processors can be manipulated with the following flags:

|PROCESSOR|FLAG       |SHORTER FLAG|ARGUMENT|MEANING|
|---------|-----------|:----------:|:------:|-------|
|`filter_by_date`|`--after`  |-`a`        |string  |date in format `YYYY-MM-DD-HH:MM:SS` or `YYYY-MM-DD`, only messages sent after this date will be used in generation process|
|`filter_by_date`|`--before` |`-b`        |string  |date in format `YYYY-MM-DD-HH:MM:SS` or `YYYY-MM-DD`, only messages sent before this date will be used in generation process|
|`remove_persons`|`--exclude`|`-e`        |string  |list of persons separated by `,`, whose messages should not be used in generation process|
|`uppercase_message`|`--shout`  |            |none    |if this flag is present, all messages in generated drama will be written in capital letters|
|`remove_emojis`|`--remove-emojis`|      |none    |if this flag is present, emojis will be removed from the text before generating the desired output, recommended for generating drama because emojis turn into white squares in generated pdf, not recommended for generating statistics as some statistics are about emojis|

## Generator

## Examples

### Facebook Messenger chat, generate drama

### Facebook Messenger chat, generate statistics

### Facebook Messenger chat, export to drama, make everything uppercase

### Facebook Messenger chat, export to drama, custom processor that replaces word shit with $h1T
```python
class Replacer
```

### Telegram chat, export to drama, remove emojis
...

## Faster parsing

Sometimes we want to use the same data ... but generate different results...