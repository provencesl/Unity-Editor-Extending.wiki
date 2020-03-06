继承自EditorWindow:


MenuItem














public class NewWindow : EditorWindow
{
     public static NewWindow _instance;
     
     public static void show(){
         _instance = (NewEditor)EditorWindow.GetWindow(typeof(NewWindow));
         _instance.titleContent = new GUIContent("Palette");
     }


}


