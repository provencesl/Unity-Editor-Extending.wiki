## 继承自EditorWindow:














### 消息事件：

* Awake：当新窗体被打开时回调
* OnDestroy：当关闭窗体时被回调
* OnFocus：当窗体获取到焦点时回调
* OnLostFocus：当窗体失去焦点时回调
* OnGUI：绘制时回调，用来实现我们自定义的 GUI
* OnHierarchyChange：当编辑器的 Hierarchy 有变化时回调
* OnProjectChange： 当编辑器的 Project 有变化时回调
* OnSelectionChange：当编辑器中选中的对象有变换时回调
* OnInspectorUpdate：每秒调用10帧，为了给Inspector更新变化
* Update：在可显示的情况下每秒调用许多次


1. 点击触发打开MyWindow时：Awake -> OnEnable -> OnFocus -> 多个 OnGUI
1. 点击关闭MyWindow时：多个 OnGUI -> OnLostFocus -> OnDisable -> OnDestroy






## 通过OnGUI()绘制面板


```
public class NewWindow : EditorWindow
{
   [MenuItem("Window/NewWindow")]
   public static void ShowWindow()
   {
      EditorWindow.GetWindow(typeof(NewWindow));
      
   }     

   private void OnGUI()
   {
     Debug.Log("OnGUI()");
     
     GUILayout.Label("Base Setting",EditorStyles.boldLabel);


   }


}

```
