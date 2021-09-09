## 概要

- 这篇wiki描述的文件位于[kcdata](https://github.com/kcwikizh/kcdata)/[quest](https://github.com/kcwikizh/kcdata/tree/gh-pages/quest)/[poi.json](https://github.com/kcwikizh/kcdata/blob/gh-pages/quest/poi.json)
- 该文件是提供给poi任务信息插件[plugin-quest](https://github.com/poooi/plugin-quest)使用，插件内数据文件位置`%appdata%\poi\plugins\node_modules\poi-plugin-quest-info\assets\data.json`(windows)或`/Users/$USER_NAME/Library/Application Support/poi/plugins/node_modules/poi-plugin-quest-info/assets/data.json`(macOS)
- **注意：**`poi.json`是由脚本生成的，请不要直接修改该文件，需要修改时请修改对应`game_id`对应的json文件，然后运行`kcdata/scripts/quest_tool.py --merge --no-patch`生成`poi.json`

## 字段说明

- `game_id` `number`api上使用的任务识别号 [game_id 获取地址](https://api.poi.moe/dump/quests.csv.gz)
- `wiki_id` `string`任务在wiki的编号
- `category` `number`任务类别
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
  - `4`-3rd/-7th/-0th(在日期末尾为3, 7, 0的日子里出现的任务)(仅Bd4 截止20180113)
  - `5`-2nd/-8th(在日期末尾是2, 8的日子出现的任务)(仅Bd6 截止20180113)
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
  - `category` `string`任务满足条件的类别
    - `simple`简单任务
    - `fleet`编成
    - `sortie`出击
    - `sink`击沉
    - `excercise`演习
    - `expedition`远征
    - `modelconversion`机种转换
    - `scrapequipment`废弃某种装备
    - `equipexchange`装备准备
    - `modernization`近代化改修/舰装合成
    - `and` 复杂任务连接多个条件
    - `a-gou`あ号作戦

## requirements详细说明

- 详见 [plugin-quest/reqstr.es](https://github.com/poooi/plugin-quest/blob/master/reqstr.es)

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

## 测试方法

通过在`poi`开发者工具中以如下方式设置自定义数据的路径`config.set('plugin.quest.path', YOUR_PATH)`之后只需要禁用再启用任务插件就可以重新加载任务数据

## 附录

## 常见任务奖励名词表

- 開発資材
- 高速修復材
- 改修資材
- 特注家具職人
- 給糧艦「伊良湖」
- 新型砲熕兵装資材
- 戦闘糧食
- 勲章
- 給糧艦「間宮」
- 高速建造材
- 応急修理要員
- 家具箱（大）
- 家具箱（中）
- 熟練搭乗員
- 戦闘詳報
- 補強増設
- 新型航空兵装資材
- 大発動艇
- プレゼント箱
- 洋上補給
- 紫電改二
- 瑞雲(六三四空)
- 家具箱（小）
- 試製甲板カタパルト
- 菱餅
- ドラム缶(輸送用)
- 戦闘糧食(特別なおにぎり)
- 新型航空機設計図
- 応急修理女神
- ネ式エンジン

## 参考文献

- [艦これ任务描述 json 格式设计](http://gizeta.me/other/2017/06/21/kancolle-quest-json-format.html)
- [ElectronicObserver/apilist](https://github.com/andanteyk/ElectronicObserver/blob/develop/ElectronicObserver/Other/Information/apilist.txt)
- [poooi/plugin-quest](https://github.com/poooi/plugin-quest/blob/master/index.es)
- [KC3Kai/kc3-translations/quests.json](https://github.com/KC3Kai/kc3-translations/blob/master/data/jp/quests.json)
- [名词翻译表 poooi/plugin-translator](https://github.com/poooi/plugin-translator)