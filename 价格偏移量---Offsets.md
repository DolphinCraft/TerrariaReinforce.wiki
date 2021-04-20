对于不同的材质，原物品上带的附魔要收不同的钱。  
目前有两种offset，分别是:  
 - 对应物品材质的`materialOffsets(以下简称matOffsets)`
 - 对应物品里附魔(命名空间ID)的`enchantmentOffsets(以下简称enchOffsets)`。
他们共享同一种数据类型，即`Price`
实例(MatOffsets):
```json
{
  "regex": "DIAMOND.*",
  "price": 500
}
```
`regex` 是用于匹配物品枚举的正则表达式。枚举列表: [1.12以及以下](http://docs.zoyn.top/bukkitapi/1.12.2/org/bukkit/Material.html) [1.13以及以上](https://bukkit.windit.net/javadoc/org/bukkit/Material.html)  
`price` 枚举对应的价格。  
需要注意的是，`%mat`在搜索的时候只匹配一次（最前面那个作为价格）。  
~~enchOffsets和MatOffsets差不多，但它可以匹配多次~~ 开启`judgeOnceForMaterial`后可以让 MatOffsets 也匹配多次
实例(enchOffsets):
```json
{
  "regex": "FIRE_ASPECT",
  "price": 500
}
```
关于命名空间ID可以在[这里](https://bukkit.windit.net/javadoc/org/bukkit/enchantments/Enchantment.html)找到
