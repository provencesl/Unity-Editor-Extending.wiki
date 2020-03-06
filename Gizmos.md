## Gizmos作为辅助调试工具：

是Scene的可视化调试或者辅助工具，可以通过两种方式实现。

### 通过OnDrawGizmo或者OnDrawGizmosSelected

OnDrawGizmos在每一帧都会调用，其渲染的Gizmos是一直可见的，而OnDrawGizmosSelected是选中的时候才会显示。



```Unity
public class GizmosExample : MonoBehaviour
{
   //绘制效果一直显示
   private void OnDrawGizmos()
   {
      var color = Gizmos.color;
      Gizmos.color = Color.white;
      Gizmos.DrawCube(transform.position,Vector3.one);
      Gizmos.color = color;
    }

    //绘制效果选中对象显示
}
```


### 通过DrawGizmos特性：

```Unity
public class GizmosTest
{
    //表示物体显示并且呗选中，绘制Gizmos
    [DrawGizmos(GizmoType.Active | GizmoType.Selected)]
    //第一个参数需要制定目标类，目标类需要挂在在场景对象中
    private static void MyCustomOnDrawGizmos(TargetExample target)
    {
        var color = Gizmos.color;
        Gizmos.color = Color.white;
        //target为挂载组件的对象
       Gizmos.DrawCube(target.transform.position,Vector3.one);
       Gizmos.color = color;
    }

}
```


### 关卡编辑器：

```Unity
using UnityEngine;
#if UNITY_EDITOR
using UnityEditor;
#endif
 
[ExecuteInEditMode]
public class MapEditor : MonoBehaviour {
 
    public Color sideColor = Color.white;
    public Color insideColor = Color.black;
 
        //定义可配置参数
        每格尺寸大小：width,height
        网格总体尺寸：mapHeight

	public float width = 10.0f;
	public float height = 1.0f;
 
	public int mapHeight = 10;
	public int mapWidth = 100;
 
	//public float autoDPos = 0.1f;
 
	// Use this for initialization
	void Start () {
	
	}
	
	void OnDrawGizmos()
	{
        DrawBGLine();
	}
 
    public void DrawBGLine(){
#if UNITY_EDITOR
        Gizmos.color = insideColor;
		
        for (float y = 0; y < mapHeight; y += height)
		{
			Gizmos.DrawLine(new Vector3(0, y , -1f),
			                new Vector3(mapWidth, y , -1f));
			
            Handles.Label(new Vector3(-1f,y+0.5f , 0f), "" + y);
		}
		
		for (float x = 0; x < mapWidth; x += width)
		{
            Gizmos.DrawLine(new Vector3(x,0, -1f),
                            new Vector3(x,mapHeight, -1f));
			
            Handles.Label(new Vector3(x,-0.2f, 0f), "" + x);
        }
 
        Gizmos.color = sideColor;
        
        Gizmos.DrawLine(new Vector3(0, 0 , -1f),new Vector3(mapWidth, 0 , -1f));
        Gizmos.DrawLine(new Vector3(mapWidth, 0 , -1f),new Vector3(mapWidth, mapHeight, -1f));
        Gizmos.DrawLine(new Vector3(mapWidth, mapHeight , -1f),new Vector3(0, mapHeight , -1f));
        Gizmos.DrawLine(new Vector3(0, mapHeight  , -1f),new Vector3(0, 0 , -1f));
 
#endif
	}
 
}

```





