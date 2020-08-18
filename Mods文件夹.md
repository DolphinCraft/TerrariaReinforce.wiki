全都塞在一个配置文件里很难看，所以我写了多文件支持。
在`plugins/TerrariaReinforce/mods`下新建一个`.json`后缀的文件，里面写**单个Modifier**即可。  
扩展开发者不需要担心获取问题，启动后会自动归类到`Config.inst.modifier`集合里。