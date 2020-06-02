# 使用方法

```xml
<RCoordinatorLayout>
    <!--头部布局-->
    <FrameLayout
        app:layout_behavior="com.angcyo.behavior.linkage.LinkageHeaderBehavior">
    </FrameLayout>
    <!--悬停布局-->
    <FrameLayout
        app:layout_behavior="com.angcyo.behavior.linkage.LinkageStickyBehavior">
    </FrameLayout>
    <!--底部布局-->
    <FrameLayout
        app:layout_behavior="com.angcyo.behavior.linkage.LinkageFooterBehavior">
    </FrameLayout>
    <!--标题栏布局-->
    <TitleBar
        app:layout_behavior="com.angcyo.behavior.linkage.LinkageGradientTitleBehavior">
    </TitleBar>
    <!--阴影线布局-->
    <TitleLine
        app:layout_behavior="com.angcyo.behavior.linkage.LinkageTitleLineBehavior">
    </TitleLine>
</RCoordinatorLayout>
```

```kotlin
rootView.findViewById<View>(R.id.header_wrap_layout)?.behavior()?.apply {
    if (this is IRefreshContentBehavior) {
        this.refreshBehaviorConfig = ScaleHeaderRefreshEffectConfig().apply {
            targetViewIdInContent = R.id.image_view
        }
    }
}
```

参考: https://github.com/angcyo/DslBehavior/wiki/%E8%83%8C%E6%99%AF%E6%94%BE%E5%A4%A7(%E5%B8%A6Touch)