## 文件

- [kcdata](https://github.com/kcwikizh/kcdata)/[quest](https://github.com/kcwikizh/kcdata/tree/gh-pages/quest)/[poi.json](https://github.com/kcwikizh/kcdata/blob/gh-pages/quest/poi.json)

## 字段说明

- `game_id` `number`api上使用的任务识别号
- `wiki_id` `string`任务在wiki的编号
- `category`任务类别
  - `1`编成
  - `2`出击
  - `3`演习
  - `4`远征
  - `5`补给/入渠
  - `6`工厂
  - `7`改装
  - `8`出击(2)
  - `9`其他？
- `type` `number`任务类型
  - `1`单次
  - `2`日常
  - `3`周常
  - `4`-3rd/-7th/-0th
  - `5`-2nd/-8th
  - `6`月常
  - `7`季常
- `name` `string`任务名
- `detail` `string`任务细节
- `reward_fuel` `number`任务奖励 油
- `reward_ammo` `number`任务奖励 弹
- `reward_steel` `number`任务奖励 钢
- `reward_bauxite` `number`任务奖励 铝
- `reward_other` `array[object]`任务奖励 其他奖励
- `prerequisite` `array[number]`前置任务game_id
- `requirements` `object`任务满足条件

## Example
```
  {
    "game_id": 101,
    "wiki_id": "A01",
    "category": 1,
    "type": 1,
    "name": "はじめての「編成」！",
    "detail": "２隻以上の艦で構成される「艦隊」を編成せよ！",
    "reward_fuel": 20,
    "reward_ammo": 20,
    "reward_steel": 0,
    "reward_bauxite": 0,
    "reward_other": [
      {
        "name": "白雪",
        "category": "艦娘",
        "amount": 1
      }
    ],
    "prerequisite": [

    ],
    "requirements": {
      "category": "fleet",
      "groups": [
        {
          "ship": "艦",
          "amount": 2
        }
      ]
    }
  }
```

## 参考文献

- [艦これ任务描述 json 格式设计](http://gizeta.me/other/2017/06/21/kancolle-quest-json-format.html)
- [ElectronicObserver/apilist](https://github.com/andanteyk/ElectronicObserver/blob/develop/ElectronicObserver/Other/Information/apilist.txt)
- [poooi/plugin-quest](https://github.com/poooi/plugin-quest/blob/master/index.es)