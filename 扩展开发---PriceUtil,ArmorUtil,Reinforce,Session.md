~~一口气讲完了全部要讲的~~
# PriceUtil
` public static double calcPrice(ItemStack item)` 用于计算物品价格  
# ArmorUtil
` public static ArmorType typeOf(ItemStack itemStack)` 用于判断装备类型，当所有判断器不通过的时候返回`UNRECOGNIZED`  
ArmorType.java:
```java
public enum ArmorType {
    ARMOR, //装甲，包括饰品
    RANGED, //弓
    MELEE, //近战
    TRIDENT, //万恶的三叉戟
    UNRECOGNIZED
}
```
# Reinforce
插件的主类，通过`Reinforce.getInst()`获取。
`public void registerTypeJudge(TypeJudge judge)` 注册判断器  
`public boolean isValidItem(ItemStack itemStack)` 判定这个物品是否被TerrRein修改  
`public ItemStack applyModifier(ItemStack itemStack, Modifier mod,Player itemOwner)` 给物品添加Modifier。**数量自己检查**  
`public ItemStack randModifier(ItemStack item,Player itemOwner)` 给物品添加随机修饰语  
`public ItemStack resetModifier(ItemStack item)` 重置物品的修饰语  
`public ScriptEngine getScriptEngine()` 获取JavaScriptEngine，算数用

# Session
开放了一个静态sessionMap对象，玩家的UUID作为Key，Session作为值。  
```java
@AllArgsConstructor
public class Session {
    public static final Map<UUID, Session> sessionMap = new HashMap<>();
    public final int targetedItemHash;
    public final double price;
}
```
`targetedItemHash` 是玩家准备锻造的时候拿着的物品，防止卡bug。  
`price` 锻造物品的价格。（session用于确认）