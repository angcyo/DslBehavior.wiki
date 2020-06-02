# 使用方式

```xml
<RCoordinatorLayout>
    <!--内容层-->
    <RecyclerView
        app:layout_behavior="com.angcyo.behavior.refresh.RefreshContentBehavior">
    </RecyclerView>
    <!--标题栏-->
    <TitleBar
        app:layout_behavior="com.angcyo.behavior.linkage.LinkageGradientTitleBehavior">
    </TitleBar>
    <!--阴影线-->
    <TitleLine
        app:layout_behavior="com.angcyo.behavior.linkage.LinkageTitleLineBehavior">
    </TitleLine>
</RCoordinatorLayout>
```

```kotlin
rootView.findViewById<View>(R.id.recycler_view)?.behavior()?.apply {
    if (this is IRefreshContentBehavior) {
        //注意此处
        this.refreshBehaviorConfig = ScaleHeaderRefreshEffectConfig().apply {
            targetViewIdInContent = R.id.image_view
        }
    }
}
```

这种方式实现的放大, 支持touch事件.


