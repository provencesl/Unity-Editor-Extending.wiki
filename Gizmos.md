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

