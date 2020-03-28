## OnInspectorGUI:


OnInspectorGUI()是Unity的Editor类里的相关函数，通过对该方法的重写，可以自定义对Inspector面板的绘制。

方式一：

```
  public class Test:MonoBehaviour
  {
   public bool myBool;
    public string myString;

  }


using UnityEngine;
using UnityEditor;

[CustomEditor(typeof(Test))]
public class TestEditor : Editor
{
    private TestEditor _target
    {
        get
        {
            return _target as TestEdtor;
        }
    }

    //GUI重新绘制
    public override void OnInspectorGUI()
    { 
       _target.myBool = EditorGUILayout.Toggle("myBool",_target.myBool);
    }
}
```

方式二：
 
```
[CustomEditor(typeof(TestEditor))]
public class TestEditor : Editor
{
    private SerializedProperty myBool;
    private SerializedProperty myString;

    private void OnEnable()
    {
       myBool = serializedObject.FindProperty("myBool");
       myString = serializedObject.FindProperty("myString");
    }

    public override void OnInspectorGUI()
    {
       serializedObject.Update();
        
       EditorGUILayout.PropertyField(myBool);
       EditorGUILayout.PropertyField(myString);  
    }

}

```





