## Команда

```json
{
    "cNhlOnlineGameType": "5",
    "losses": "0",
    "memberString": "6 \/ 6", //Формат_игры
    "ppg": "1", //Реализовано_попыток_в_большинстве
    "ppo": "2", //Попыток_реализации_большинства
    "result": "6",
    "score": "2", //Забито_голов
    "scoreString": "2 - 3", //Счёт_матча
    "teamSide": "1", //Сторона_команды
    "toa": "268", //Время_в_большинстве
    "winnerByDnf": "0",
    "winnerByGoalieDnf": "0",
    "goalsAgainst": 3,//Пропущено_голов
    "goals": 2, //Забито_голов
    "details": {
        "name": "HC VIRTUOSO", //Название_команды
        "clubId": 295491, //ID_клуба_в_EA_NHL
        "regionId": 3,
        "teamId": 5128,
        "customKit": {
            "isCustomTeam": 1,
            "crestAssetId": 24,
            "useBaseAsset": 1
        }
    }
}
```

teamSide  
```
0 — гости  
1 — хозяева
```

## Игрок
```json
{
    "class": "2", //Класс
    "glbrksavepct": "0.00",
    "glbrksaves": "0",
    "glbrkshots": "0",
    "gldsaves": "0",
    "glga": "0",
    "glgaa": "0.00",
    "glOverallMmr": "0.00",
    "glpensavepct": "0.00",
    "glpensaves": "0",
    "glpenshots": "0",
    "glpokechecks": "0",
    "glsavepct": "0.00",
    "glsaves": "0",
    "glshots": "0",
    "player_dnf": "0",
    "playerLevel": "199", //Уровень_игрока
    "playername": "Hair1k", //Тэг
    "pNhlOnlineGameType": "5",
    "position": "4", //Позиция_в_игре
    "posSorted": "5", //Позиция_в_протоколе
    "ratingDefense": "80.00", //Рейтинг_защиты
    "ratingOffense": "95.00", //Рейтинг_нападения
    "ratingTeamplay": "70.00", //Рейтинг_командной_игры
    "skassists": "1", //Голевые_передачи
    "skbs": "0", //Заблокировал_бросков
    "skfol": "13", //Проиграно_вбрасываний
    "skfopct": "40.91", //Процент_выигранных_вбрасываний
    "skfow": "9", //Выиграно_вбрасываний
    "skgiveaways": "20", //Потери_шайбы
    "skgoals": "2", //Заброшенные_шайбы
    "skgwg": "1", //Победный_гол
    "skhits": "2", //Силовые_приёмы
    "skOverallMmr": "794.47", //Сетевой_рейтинг
    "skpim": "0", //Штрафные_минуты
    "skplusmin": "0", //+/-
    "skppg": "0", //Голы_в_большинстве
    "skshg": "0", //Голы_в_меньшиестве
    "skshotpct": "66.67", //Процент_реализации_бросков
    "skshots": "3", //Броски_в_створ_ворот
    "sktakeaways": "2", //Перехваты_шайбы
    "teamSide": "0", //Сторона_команды
    "toi": "64", //Игровое_время_в_минутах
    "toiseconds": "3829" //Игровое_время_в_секундах
}
```

position  
```
0 — вратарь  
1 — защитник (ПЗ и ЛЗ)
2 — ???
3 — левый нападающий
4 — центр
5 — правый нападающий
```

skgwg
```
0 — нет
1 — да
```

teamSide  
```
0 — гости  
1 — хозяева
```