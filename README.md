# Конфиг Sakeva Clan

Настройки мода лежат только здесь. Мод просто читает этот файл с GitHub.

```json
{
  "enabled": true,
  "color": "#D32F2F",
  "showIcon": true,
  "showPrefix": true,
  "prefix": "[MAF] ",
  "autoAddPlayers": true,
  "autoAddRequireTag": true,
  "nameTags": ["[MAF]"],
  "manualMembers": []
}
```

- `enabled` - включить или выключить мод.
- `color` - цвет ника.
- `showIcon` - показывать иконку перед ником.
- `showPrefix` - добавлять текстовый префикс.
- `prefix` - сам префикс, например `[MAF] `.
- `autoAddPlayers` - запоминать увиденных игроков.
- `autoAddRequireTag` - если `true`, в локальный список попадают только те, у кого в нике есть тег из `nameTags`.
- `nameTags` - теги клана в нике.
- `manualMembers` - готовый список ников или UUID.
