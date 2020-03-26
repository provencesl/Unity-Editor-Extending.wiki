MenuItem菜单项 

MenuItem属性允许你添加菜单项到主菜单和检视面板上下文菜单。 

(该属性把任意静态函数变为一个菜单命令。仅静态函数能使用这个MenuItem属性。)

MenuItem(string itemName, bool isValidateFunction, int priority) 
itemName：菜单名称路径 
isValidateFunction：不写为false，true则点击菜单前就会调用 
priority：菜单项显示排序