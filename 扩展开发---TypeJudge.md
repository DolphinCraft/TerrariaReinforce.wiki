~~这么简单的插件竟然还有扩展~~  
考虑到Bukkit插件大部分都是基于原版物品做的技能，自带的类型决定器不一定能起到作用。  
比如~~喷尿~~海蓝权杖这样的东西在Minecraft中实现可能就不得已使用木棍一类的东西，因此TerrRein提供了接口让其他插件接入:`pw.illusion.reinforce.api.TypeJudge`  
参考下面的例子(Vanilla_1_13_R2的代码):
```java
package pw.illusion.reinforce.support;

import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;
import pw.illusion.reinforce.api.TypeJudge;
import pw.illusion.reinforce.util.ArmorType;

public class Vanilla_1_13_R2 implements TypeJudge {
    @Override
    public ArmorType typeOf(ItemStack itemStack) {
        Material mat = itemStack.getType();
        if (mat.name().endsWith("CHESTPLATE")
                || mat.name().endsWith("HELMET")
                || mat.name().endsWith("BOOTS")
                || mat.name().endsWith("LEGGINGS")) {
            return ArmorType.ARMOR;
        }
        if (mat == Material.BOW) {
            return ArmorType.RANGED;
        }
        if (Material.getMaterial("TRIDENT") != null && mat == Material.TRIDENT) { //1.13 support
            return ArmorType.TRIDENT;
        }
        if (mat.name().endsWith("SWORD") || mat.name().endsWith("AXE")) {
            return ArmorType.MELEE;
        }
        return ArmorType.UNRECOGNIZED;
    }

    @Override
    public String name() {
        return "1.13.2 and below";
    }
}
```
接着我们通过`Reinforce.getInst().registerTypeJudge(new Vanilla_1_13_R2());`来注册`Vanilla_1_13_R2`的适配器。  