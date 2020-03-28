## OnInspectorGUI:


OnInspectorGUI()是Unity的Editor类里的相关函数，通过对该方法的重写，可以自定义对Inspector面板的绘制。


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
    public override void OnInspectorGUI()
    { 
       
    }
}
```